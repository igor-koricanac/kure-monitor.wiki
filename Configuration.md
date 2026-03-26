# Configuration Guide

Complete reference for all Kure Monitor configuration options.

## Authentication

Kure Monitor supports optional API key authentication to protect the dashboard and API endpoints.

### Enabling Authentication

```bash
# Generate a secure key
openssl rand -base64 32

# Install or upgrade with auth
helm install kure-monitor kure-monitor/kure \
  --namespace kure-system \
  --create-namespace \
  --set auth.apiKey=YOUR_GENERATED_KEY
```

### Auth Helm Values

| Parameter | Description | Default |
|-----------|-------------|---------|
| `auth.apiKey` | API key for dashboard authentication | `""` (disabled) |

### How It Works

When `auth.apiKey` is set:
- A Kubernetes Secret (`kure-auth`) is created with the key
- The backend reads `AUTH_API_KEY` from the secret
- The frontend shows a login page requiring the API key
- All `/api/*` endpoints require `Authorization: Bearer <key>` header
- WebSocket connections require `?token=<key>` query parameter
- SSE log streaming uses `?token=<key>` for authentication

### Exempt Endpoints

These endpoints do **not** require authentication (used by internal services protected by NetworkPolicy):

| Endpoint | Purpose |
|----------|---------|
| `POST /api/pods/failed` | Agent reports pod failures |
| `POST /api/pods/dismiss-deleted` | Agent dismisses deleted pods |
| `POST /api/security/findings` | Scanner reports findings |
| `POST /api/security/scan/clear` | Scanner clears findings |
| `POST /api/security/rescan-status` | Scanner reports rescan status |
| `DELETE /api/security/findings/resource/*` | Scanner deletes resource findings |
| `POST /api/metrics/cluster` | Agent reports cluster metrics |
| `POST /api/metrics/security-scan-duration` | Scanner reports scan duration |
| `GET /api/auth/status` | Check if auth is enabled |
| `POST /api/auth/login` | Validate API key |

### Backward Compatibility

If `auth.apiKey` is empty (the default), authentication is completely disabled. All endpoints work without credentials, and no login page is shown. This preserves backward compatibility with existing installations.

---

## Helm Values

### Agent Configuration

The agent runs as a DaemonSet and monitors pods across the cluster.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `agent.enabled` | Enable pod monitoring agent | `true` |
| `agent.pendingGracePeriod` | Seconds before pending pods are flagged | `120` |
| `agent.clusterMetrics.enabled` | Enable cluster metrics collection | `true` |
| `agent.image.repository` | Agent image repository | `ghcr.io/nan0c0de/kure-monitor/agent` |
| `agent.image.tag` | Agent image tag | `2.2.0` |
| `agent.resources.requests.cpu` | CPU request | `100m` |
| `agent.resources.requests.memory` | Memory request | `128Mi` |
| `agent.resources.limits.cpu` | CPU limit | `500m` |
| `agent.resources.limits.memory` | Memory limit | `512Mi` |

### Security Scanner Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `securityScanner.enabled` | Enable security scanning | `true` |
| `securityScanner.image.tag` | Scanner image tag | `2.2.0` |
| `securityScanner.resources.requests.cpu` | CPU request | `100m` |
| `securityScanner.resources.requests.memory` | Memory request | `128Mi` |

### Backend Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `backend.replicaCount` | Number of replicas | `1` |
| `backend.image.tag` | Backend image tag | `2.2.0` |
| `backend.service.type` | Service type | `ClusterIP` |
| `backend.service.port` | Service port | `8000` |
| `backend.resources.requests.cpu` | CPU request | `200m` |
| `backend.resources.requests.memory` | Memory request | `256Mi` |
| `backend.resources.limits.cpu` | CPU limit | `1000m` |
| `backend.resources.limits.memory` | Memory limit | `1Gi` |

### Frontend Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `frontend.replicaCount` | Number of replicas | `1` |
| `frontend.image.tag` | Frontend image tag | `2.2.0` |
| `frontend.service.type` | Service type | `ClusterIP` |
| `frontend.service.port` | Service port | `8080` |
| `frontend.service.nodePort` | NodePort (if type=NodePort) | `""` |

### PostgreSQL Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `postgresql.external` | Use external PostgreSQL | `false` |
| `postgresql.host` | PostgreSQL host (external only) | `""` |
| `postgresql.port` | PostgreSQL port | `5432` |
| `postgresql.database` | Database name | `kure` |
| `postgresql.username` | Database username | `kure` |
| `postgresql.password` | Database password | `kure-password-change-me` |
| `postgresql.persistence.enabled` | Enable persistent storage | `true` |
| `postgresql.persistence.size` | Storage size | `10Gi` |
| `postgresql.persistence.storageClass` | Storage class | `""` |

### Ingress Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `ingress.enabled` | Enable ingress | `false` |
| `ingress.className` | Ingress class | `""` |
| `ingress.annotations` | Ingress annotations | `{}` |
| `ingress.hosts[0].host` | Hostname | `kure.local` |
| `ingress.tls` | TLS configuration | `[]` |

### Security Context

| Parameter | Description | Default |
|-----------|-------------|---------|
| `securityContext.runAsNonRoot` | Run as non-root user | `true` |
| `securityContext.runAsUser` | User ID | `1001` |
| `securityContext.runAsGroup` | Group ID | `1001` |
| `securityContext.allowPrivilegeEscalation` | Allow privilege escalation | `false` |
| `securityContext.readOnlyRootFilesystem` | Read-only root filesystem | `true` |

### Prometheus Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `prometheus.enabled` | Enable Prometheus network policy | `false` |
| `prometheus.namespace` | Namespace where Prometheus is deployed | `monitoring` |
| `prometheus.serviceMonitor.enabled` | Create ServiceMonitor resource | `false` |

**Enable Prometheus integration:**

```yaml
prometheus:
  enabled: true
  namespace: monitoring
  serviceMonitor:
    enabled: true  # Requires Prometheus Operator
```

## LLM Configuration

LLM providers are configured via the Admin panel after installation.

### Supported Providers

| Provider | Models | Pricing |
|----------|--------|---------|
| **OpenAI** | GPT-4.1, GPT-4.1 Mini, GPT-4o | [OpenAI Pricing](https://openai.com/pricing) |
| **Anthropic** | Claude Opus 4.5, Claude Sonnet 4, Claude Haiku 4.5 | [Anthropic Pricing](https://www.anthropic.com/pricing) |
| **Groq** | Llama 4 Maverick, Llama 4 Scout, Llama 3.3 70B | [Groq Pricing](https://groq.com/pricing/) |
| **Google Gemini** | Gemini 2.5 Pro, Gemini 2.0 Flash, Gemini 2.0 Flash Lite | [Google AI Pricing](https://ai.google.dev/pricing) |

### Recommended Models

| Use Case | Provider | Model |
|----------|----------|-------|
| Best quality | Anthropic | Claude Opus 4.5 |
| Best value | OpenAI | GPT-4.1 Mini |
| Fastest | Groq | Llama 4 Scout |
| Free tier | Groq | Llama 4 Scout |
| Google ecosystem | Google | Gemini 2.0 Flash |

## Admin Panel Configuration

### Namespace Exclusions

Exclude namespaces from security scanning:

1. Go to **Admin Panel** → **Suppressions**
2. Enter namespace name
3. Click **Add**

Common exclusions:
- `kube-system`
- `kube-public`
- `kure-system`

### Pod Exclusions

Exclude specific pods from failure monitoring:

1. Go to **Admin Panel** → **Suppressions**
2. Enter pattern (supports wildcards)
3. Click **Add**

Example patterns:
- `test-*` - All pods starting with "test-"
- `*-job-*` - All job pods

### Trusted Container Registries

Mark container registries as trusted:

1. Go to **Admin Panel** → **Suppressions**
2. Under **Trusted Container Registries**
3. Add registries (e.g., `my-registry.example.com`)
4. Default trusted: `docker.io`, `gcr.io`, `ghcr.io`, `quay.io`, `registry.k8s.io`, `mcr.microsoft.com`, `public.ecr.aws`

### Security Rule Exclusions

Exclude security rules globally or per-namespace:

**Global:**
- Go to **Admin Panel** → **Suppressions**
- Select rules under **Global Rule Exclusions**
- Multi-select with Ctrl/Cmd

**Per-Namespace:**
- Enter namespace, select rules to exclude
- Click **Add**

### Mirror Pod TTL

Configure the default time-to-live for mirror (test fix) pods:

1. Go to **Admin Panel** > **Settings**
2. Adjust **Mirror Pod TTL** (default: 180 seconds / 3 minutes)
3. Valid range: 30 - 3600 seconds (60 minutes)

Mirror pods are automatically deleted after the TTL expires. Users can also manually delete them early.

### History Retention

Configure automatic cleanup:

1. Go to **Admin Panel** → **Settings**
2. Enable **Resolved History Retention**
3. Set duration (hours/days)
4. Enable **Ignored History Retention**
5. Set duration

### Notification Settings

#### Slack Integration

1. Create a [Slack Webhook](https://api.slack.com/messaging/webhooks)
2. Go to **Admin Panel** → **Notification Settings**
3. Enter webhook URL
4. Click **Test** to verify
5. Click **Save**

## External PostgreSQL

To use an external PostgreSQL database:

```bash
helm install kure-monitor kure-monitor/kure \
  --namespace kure-system \
  --create-namespace \
  --set postgresql.external=true \
  --set postgresql.host=your-postgres-host.example.com \
  --set postgresql.port=5432 \
  --set postgresql.database=kure \
  --set postgresql.username=kure \
  --set postgresql.password=your-password
```

## Custom Values File

Create a `values.yaml` for your environment:

```yaml
# values.yaml
agent:
  enabled: true
  clusterMetrics:
    enabled: true

securityScanner:
  enabled: true

backend:
  replicaCount: 2
  resources:
    requests:
      cpu: 500m
      memory: 512Mi

frontend:
  service:
    type: LoadBalancer

postgresql:
  password: "your-secure-password"
  persistence:
    size: 50Gi
    storageClass: fast-ssd

ingress:
  enabled: true
  className: nginx
  hosts:
    - host: kure.example.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: kure-tls
      hosts:
        - kure.example.com
```

Install with custom values:

```bash
helm install kure-monitor kure-monitor/kure \
  --namespace kure-system \
  --create-namespace \
  -f values.yaml
```

## Environment Variables

### Backend Environment Variables

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | PostgreSQL connection string (auto-generated) |
| `AUTH_API_KEY` | API key for authentication (set via Helm `auth.apiKey`) |
| `PYTHONUNBUFFERED` | Python output buffering (set to "1") |

### Agent Environment Variables

| Variable | Description |
|----------|-------------|
| `KURE_CHECK_INTERVAL` | Pod check interval in seconds |
| `KURE_LOG_LEVEL` | Logging level (INFO, DEBUG, WARNING) |

## Next Steps

- [[Features]] - Explore all features
- [[Architecture]] - Understand the system design
- [[Troubleshooting]] - Common issues and solutions
