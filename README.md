# AI LLMOps Platform on Kubernetes

A self-hosted LLM inference platform demonstrating GitOps,
AI gateway management, automated delivery, observability
and workload recovery on Kubernetes.

## Project Objective

Build a reproducible infrastructure platform for serving
and monitoring large language models locally without
depending on commercial LLM API providers.

## Architecture

```mermaid
flowchart LR
    Client[API Client] --> LiteLLM[LiteLLM Gateway]
    LiteLLM --> Ollama[Ollama Inference Engine]
    Ollama --> Model[Qwen3 0.6B]
    Ollama --- PVC[(Model Storage)]

    Prometheus -->|Authenticated metrics scrape| LiteLLM
    Prometheus --- MetricsPVC[(Metrics Storage)]
    Grafana -->|PromQL| Prometheus

    Developer --> GitHub
    GitHub --> CI[GitHub Actions]
    CI -->|Validated PR and merge| Main[Main Branch]
    ArgoCD -->|Watches| Main
    ArgoCD -->|Renders Helm and reconciles| Kubernetes
```

## Technology Stack

| Component | Technology |
|---|---|
| Container runtime | Docker |
| Kubernetes cluster | Kind |
| Model serving | Ollama |
| Language model | Qwen3:0.6b |
| AI gateway | LiteLLM |
| Kubernetes packaging | Helm |
| Continuous integration | GitHub Actions |
| Continuous delivery | Argo CD |
| Schema validation | Kubeconform |
| Security scanning | Trivy |
| Metrics collection | Prometheus |
| Visualization | Grafana |
| Storage | Kubernetes Persistent Volumes |

## Key Features

- Self-hosted, CPU-based LLM inference.
- OpenAI-compatible API gateway.
- API key authentication using Kubernetes Secrets.
- Automated model provisioning using a Kubernetes Job.
- Persistent model storage.
- Declarative Helm-based deployments.
- Pull request-based CI validation.
- Automated GitOps reconciliation using Argo CD.
- Authenticated Prometheus metrics collection.
- Grafana dashboard and data source provisioning as code.
- Kubernetes workload recovery and GitOps drift testing.

## Getting Started

### Prerequisites

- Docker
- Kind
- kubectl
- Helm
- Git
- OpenSSL
- Approximately 8 GB of memory allocated to Docker

### 1. Clone the Repository

```bash
git clone https://github.com/soumeet96/ai-llmops-platform.git
cd ai-llmops-platform
```

### 2. Create the Kubernetes Cluster

```bash
kind create cluster --name llmops
kubectl --context kind-llmops get nodes
```

### 3. Create Namespaces

```bash
kubectl --context kind-llmops create namespace llmops
kubectl --context kind-llmops create namespace argocd
```

### 4. Create Application Secrets

```bash
kubectl --context kind-llmops create secret generic litellm-secret \
  -n llmops \
  --from-literal=LITELLM_MASTER_KEY="sk-$(openssl rand -hex 24)"

kubectl --context kind-llmops create secret generic grafana-admin \
  -n llmops \
  --from-literal=admin-password="$(openssl rand -hex 16)"
```

Credentials are generated locally and must not be committed
to Git.

### 5. Install Argo CD

```bash
kubectl --context kind-llmops apply \
  --server-side --force-conflicts \
  -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.7/manifests/install.yaml
```

Wait for the Argo CD components to become ready.

### 6. Validate the Helm Chart

```bash
helm lint charts/llmops

helm template llmops charts/llmops \
  --namespace llmops > /tmp/llmops-rendered.yaml

kubectl --context kind-llmops apply \
  --dry-run=server \
  -f /tmp/llmops-rendered.yaml
```

### 7. Deploy the GitOps Application

```bash
kubectl --context kind-llmops apply \
  -f argocd/application.yaml
```

Argo CD renders the Helm chart and reconciles the resources
against the main branch.

The model bootstrap Job automatically provisions the
configured model after the application becomes healthy.

```bash
kubectl --context kind-llmops get applications -n argocd
kubectl --context kind-llmops get pods,svc,pvc,jobs -n llmops
```

## Testing LLM Inference

Forward the LiteLLM Service:

```bash
kubectl --context kind-llmops port-forward \
  svc/litellm 4000:4000 -n llmops
```

In another terminal, retrieve the API key.

```bash
export LITELLM_MASTER_KEY="$(kubectl \
  --context kind-llmops \
  get secret litellm-secret -n llmops \
  -o jsonpath='{.data.LITELLM_MASTER_KEY}' | base64 -d)"
```

Send an inference request:

```bash
curl -fsS --max-time 180 \
  http://localhost:4000/v1/chat/completions \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen-local",
    "messages": [
      {
        "role": "user",
        "content": "Explain GitOps in 30 words."
      }
    ],
    "reasoning_effort": "none",
    "max_tokens": 128,
    "stream": false
  }'
```

![Successful inference](docs/images/inference.png)

## CI/CD Pipeline

GitHub Actions performs the following checks:

1. Helm lint.
2. Helm template rendering.
3. Kubernetes schema validation with Kubeconform.
4. Infrastructure misconfiguration scanning using Trivy.
5. CI artifact generation.

Argo CD reconciles the deployed application with the
main branch after changes are merged.

![CI pipeline](docs/images/ci.png)

![Argo CD](docs/images/argocd.png)

## Observability

Prometheus collects authenticated metrics from LiteLLM
at 15-second intervals.

The Grafana dashboard includes:

- Metrics target availability.
- Total proxy requests.
- In-flight requests.
- Request rate.
- P95 request latency.
- Request error rate.
- Total token consumption.
- Token throughput.

Access Prometheus:

```bash
kubectl --context kind-llmops port-forward \
  svc/prometheus 9090:9090 -n llmops
```

![Prometheus targets](docs/images/prometheus.png)

Access Grafana:

```bash
kubectl --context kind-llmops port-forward \
  svc/grafana 3000:3000 -n llmops
```

Login with username `admin` and the password stored in
the `grafana-admin` Kubernetes Secret.

![Grafana dashboard](docs/images/grafana.png)

## Reliability Testing

| Scenario | Result |
|---|---|
| LiteLLM pod deletion | Kubernetes recreated the pod |
| Ollama pod deletion | Kubernetes recreated the pod |
| Model persistence | Existing model retained on PVC |
| Manual Grafana replica drift | Argo CD restored desired state |
| Post-recovery inference | Successful API response |

## Security

- Kubernetes Secrets for application credentials.
- Authenticated AI gateway and metrics endpoint.
- Internal ClusterIP Services.
- Resource requests and limits.
- Kubernetes health probes.
- Container security contexts.
- Infrastructure configuration scanning in CI.

## Limitations

This is a local, single-node proof of concept, not a
production-ready, highly available LLM platform.

Current limitations include:

- CPU-only inference with a small language model.
- Single application replicas.
- Local persistent storage.
- Shared master key for metrics authentication.
- No public ingress or encrypted service-to-service traffic.
- No configured alert notification integration.

## Future Improvements

- AWS EKS or multi-node Kubernetes deployment.
- GPU-backed inference and autoscaling.
- Dedicated metrics credentials and NetworkPolicies.
- LLM tracing and evaluation.
- Model routing and fallback strategies.
- Automated alerting and SLO monitoring.

## Author

Soumeet Acharya

DevOps and Platform Engineer