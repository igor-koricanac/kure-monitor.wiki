# Installation Guide

This guide covers all methods to install Kure Monitor on your Kubernetes cluster.

## Prerequisites

- Kubernetes cluster (1.20+)
- `kubectl` configured to access your cluster
- Helm 3.x (for Helm installation)
- Cluster admin permissions

## Method 1: Helm (Recommended)

### Add the Repository

```bash
helm repo add kure-monitor https://nan0c0de.github.io/kure-monitor/
helm repo update
```

### Basic Installation

```bash
helm install kure-monitor kure-monitor/kure \
  --namespace kure-system \
  --create-namespace
```

### Installation with Custom Values

```bash
helm install kure-monitor kure-monitor/kure \
  --namespace kure-system \
  --create-namespace \
  --set postgresql.password=your-secure-password \
  --set frontend.service.type=LoadBalancer
```

### Installation from Local Chart

```bash
git clone https://github.com/Nan0C0de/kure-monitor.git
cd kure-monitor
helm install kure-monitor ./helm \
  --namespace kure-system \
  --create-namespace
```

## Method 2: kubectl Manifests

For environments without Helm:

```bash
git clone https://github.com/Nan0C0de/kure-monitor.git
cd kure-monitor

# Create namespace
kubectl apply -f k8s/namespace.yaml

# Create secrets (edit with your values first)
kubectl apply -f k8s/secrets.yaml

# Deploy all components
kubectl apply -f k8s/
```

## Post-Installation

### 1. Verify Installation

```bash
# Check all pods are running
kubectl get pods -n kure-system

# Expected output:
# NAME                                             READY   STATUS    RESTARTS   AGE
# kure-monitor-agent-xxxxx                         1/1     Running   0          1m
# kure-monitor-backend-xxxxx                       1/1     Running   0          1m
# kure-monitor-frontend-xxxxx                      1/1     Running   0          1m
# kure-monitor-security-scanner-xxxxx              1/1     Running   0          1m
# postgresql-xxxxx                                 1/1     Running   0          1m
```

### 2. Access the Dashboard

**Option A: Port Forward (Development)**
```bash
kubectl port-forward svc/kure-monitor-frontend 8080:8080 -n kure-system
# Open http://localhost:8080
```

**Option B: NodePort (Default)**
```bash
kubectl get svc kure-monitor-frontend -n kure-system
# Access via http://<node-ip>:30080
```

**Option C: LoadBalancer**
```bash
helm upgrade kure-monitor kure-monitor/kure \
  --set frontend.service.type=LoadBalancer \
  -n kure-system
```

**Option D: Ingress**
```bash
helm upgrade kure-monitor kure-monitor/kure \
  --set ingress.enabled=true \
  --set ingress.hosts[0].host=kure.example.com \
  -n kure-system
```

### 3. Enable Authentication (Recommended)

If the dashboard will be exposed outside the cluster (via Ingress, LoadBalancer, or port-forward), enable authentication:

```bash
# Generate a secure API key
openssl rand -base64 32

# Enable auth during install or upgrade
helm upgrade kure-monitor kure-monitor/kure \
  --set auth.apiKey=YOUR_GENERATED_KEY \
  -n kure-system
```

When enabled, the dashboard shows a login page. Enter the API key to access the dashboard. If `auth.apiKey` is not set, the dashboard is open (no login required).

See [[Configuration]] for more details on authentication options.

### 4. Configure LLM Provider

1. Open the dashboard
2. Navigate to **Admin Panel**
3. Under **AI Configuration**, select your provider:
   - OpenAI
   - Anthropic (Claude)
   - Groq
   - Google Gemini
4. Enter your API key
5. Select a model
6. Click **Test Connection**
7. Click **Save Configuration**

### 5. Install Metrics Server (Optional)

For CPU/memory metrics in the Cluster Metrics tab:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

## Upgrading

```bash
helm repo update
helm upgrade kure-monitor kure-monitor/kure -n kure-system
```

## Uninstalling

```bash
# Helm
helm uninstall kure-monitor -n kure-system

# Delete namespace (removes all data)
kubectl delete namespace kure-system
```

## Cloud-Specific Instructions

### Amazon EKS

```bash
# Ensure AWS Load Balancer Controller is installed for LoadBalancer services
helm install kure-monitor kure-monitor/kure \
  --namespace kure-system \
  --create-namespace \
  --set frontend.service.type=LoadBalancer \
  --set frontend.service.annotations."service\.beta\.kubernetes\.io/aws-load-balancer-type"=nlb
```

### Google GKE

```bash
helm install kure-monitor kure-monitor/kure \
  --namespace kure-system \
  --create-namespace \
  --set frontend.service.type=LoadBalancer
```

### Azure AKS

```bash
helm install kure-monitor kure-monitor/kure \
  --namespace kure-system \
  --create-namespace \
  --set frontend.service.type=LoadBalancer
```

### Minikube

```bash
helm install kure-monitor kure-monitor/kure \
  --namespace kure-system \
  --create-namespace

# Access via minikube service
minikube service kure-monitor-frontend -n kure-system
```

### Kind (Kubernetes in Docker)

```bash
helm install kure-monitor kure-monitor/kure \
  --namespace kure-system \
  --create-namespace

# Port forward to access
kubectl port-forward svc/kure-monitor-frontend 8080:8080 -n kure-system
```

## Next Steps

- [[Configuration]] - Customize your installation
- [[Features]] - Explore all features
- [[Troubleshooting]] - Common issues and solutions
