# API Reference

Complete REST API documentation for Kure Monitor backend.

**Base URL:** `http://<backend-host>:8000/api`

## Authentication

Kure Monitor 2.3+ has two distinct auth mechanisms:

- **User sessions** (cookie-based) for dashboard / browser traffic.
- **Service token** (`X-Service-Token` header) for agent and scanner traffic.

The legacy `AUTH_API_KEY` / `auth.apiKey` single-key model was removed in
2.3.0.

### User sessions (dashboard)

Log in with `POST /api/auth/login` (username + password). On success the
backend sets an HttpOnly cookie named `kure_session`, signed with
`SESSION_SECRET`. All subsequent `/api/*` calls from the browser use that
cookie automatically.

Rate limit: 5 login attempts per 30 seconds.

### Service token (agent / scanner)

Ingest endpoints consumed by the agent and security scanner authenticate
with the `X-Service-Token` HTTP header:

```
X-Service-Token: <SERVICE_TOKEN value>
```

WebSocket connections from services use a query parameter:
```
ws://localhost:8000/api/ws?token=YOUR_SERVICE_TOKEN
```

SSE log streaming also uses a query parameter:
```
GET /api/pods/{namespace}/{pod_name}/logs/stream?token=YOUR_API_KEY
```

### Exempt Endpoints

The following endpoints do **not** require authentication (used by internal agent/scanner services, protected by NetworkPolicy):

- `POST /api/pods/failed`
- `POST /api/pods/dismiss-deleted`
- `POST /api/security/findings`
- `POST /api/security/scan/clear`
- `POST /api/security/rescan-status`
- `DELETE /api/security/findings/resource/{resource_type}/{namespace}/{resource_name}`
- `POST /api/metrics/cluster`
- `POST /api/metrics/security-scan-duration`
- `GET /api/auth/status`
- `POST /api/auth/login`

### Auth Endpoints

#### Get Auth Status

```
GET /api/auth/status
```

Check if authentication is enabled.

**Response:** `200 OK`
```json
{
  "enabled": true
}
```

#### Login (Validate Key)

```
POST /api/auth/login
```

Validate an API key.

**Request Body:**
```json
{
  "api_key": "YOUR_API_KEY"
}
```

**Response:** `200 OK`
```json
{
  "valid": true
}
```

### Always-public endpoints

The following endpoints never require credentials:

- `GET /health`, `GET /metrics` - infrastructure probes.
- `GET /api/auth/status` - returns whether initial admin setup is required.
- `POST /api/auth/login` - log in with username + password.
- `POST /api/auth/signup` - create the initial admin (only usable when no
  users exist).

### Error Response

When required credentials are missing or invalid:

**401 Unauthorized:**
```json
{
  "detail": "Not authenticated"
}
```

## Endpoints Overview

| Category | Endpoint | Description |
|----------|----------|-------------|
| Config | `GET /config` | Get application status |
| Pods | `POST /pods/failed` | Report pod failure |
| Pods | `GET /pods/failed` | List failed pods |
| Pods | `GET /pods/history` | List resolved pods |
| Pods | `GET /pods/ignored` | List ignored pods |
| Pods | `PUT /pods/{id}/status` | Update pod status |
| Pods | `DELETE /pods/failed/{id}` | Dismiss failure |
| Pods | `POST /pods/failed/{id}/retry-solution` | Regenerate AI solution |
| Pods | `GET /pods/{ns}/{name}/logs` | Get pod logs |
| Security | `POST /security/findings` | Report security issue |
| Security | `GET /security/findings` | List security issues |
| Security | `POST /security/findings/{id}/fix` | Generate AI fix |
| Security | `GET /security/trusted-registries` | List trusted registries |
| Security | `POST /security/trusted-registries` | Add trusted registry |
| Security | `DELETE /security/trusted-registries/{registry}` | Remove trusted registry |
| Metrics | `GET /metrics` | Prometheus metrics |
| Mirror | `POST /mirror/preview/{id}` | Generate AI-fixed manifest preview |
| Mirror | `POST /mirror/deploy/{id}` | Deploy mirror pod with fix |
| Mirror | `GET /mirror/status/{id}` | Get mirror pod status |
| Mirror | `DELETE /mirror/{id}` | Delete mirror pod |
| Mirror | `GET /mirror/active` | List active mirror pods |
| Diagram | `GET /diagram/namespaces` | List namespaces (for the Diagram tab dropdown) |
| Diagram | `GET /diagram/namespace/{ns}` | Per-namespace topology graph |
| Diagram | `GET /diagram/workload/{ns}/{kind}/{name}` | Per-workload topology graph |
| Diagram | `GET /diagram/manifest/{ns}/{kind}/{name}` | Live manifest for a graph node (rejects `kind=Secret` with 403 by design) |
| Admin | `GET/POST /admin/llm/*` | LLM configuration |
| Admin | `GET/POST /admin/excluded-*` | Suppression management |
| Admin | `GET/POST /admin/notifications` | Notification settings |
| Admin | `GET/POST /admin/settings/*` | App settings (retention, mirror TTL) |

---

## Configuration

### Get Application Status

```
GET /api/config
```

Returns current application configuration status.

**Response:**
```json
{
  "ai_enabled": true,
  "ai_provider": "openai"
}
```

---

## Pod Monitoring

### Report Failed Pod

```
POST /api/pods/failed
```

Report a pod failure from the agent. Generates AI solution and stores in database.

**Request Body:**
```json
{
  "pod_name": "my-app-7d9f8b6c4-abc12",
  "namespace": "default",
  "node_name": "worker-1",
  "failure_reason": "CrashLoopBackOff",
  "failure_message": "Back-off restarting failed container",
  "creation_timestamp": "2024-01-15T10:30:00Z",
  "events": [
    {
      "type": "Warning",
      "reason": "BackOff",
      "message": "Back-off restarting failed container",
      "timestamp": "2024-01-15T10:30:00Z"
    }
  ],
  "container_statuses": [
    {
      "name": "app",
      "state": "waiting",
      "reason": "CrashLoopBackOff",
      "message": "Back-off 5m0s restarting...",
      "restart_count": 5,
      "image": "my-app:v1.0.0"
    }
  ],
  "manifest": "apiVersion: v1\nkind: Pod\n...",
  "logs": "Error: Database connection failed..."
}
```

**Response:** `200 OK`
```json
{
  "id": 1,
  "pod_name": "my-app-7d9f8b6c4-abc12",
  "namespace": "default",
  "node_name": "worker-1",
  "failure_reason": "CrashLoopBackOff",
  "failure_message": "Back-off restarting failed container",
  "solution": "## Root Cause\nThe application is unable to connect to the database...\n\n## Steps to Fix\n1. Check database connectivity...",
  "events": [...],
  "container_statuses": [...],
  "timestamp": "2024-01-15T10:30:00Z"
}
```

### List Failed Pods

```
GET /api/pods/failed
```

Get all active (non-dismissed) failed pods.

**Response:** `200 OK`
```json
[
  {
    "id": 1,
    "pod_name": "my-app-7d9f8b6c4-abc12",
    "namespace": "default",
    "node_name": "worker-1",
    "failure_reason": "CrashLoopBackOff",
    "failure_message": "Back-off restarting failed container",
    "solution": "...",
    "events": [...],
    "container_statuses": [...],
    "timestamp": "2024-01-15T10:30:00Z"
  }
]
```

### Get Ignored/Dismissed Pods

```
GET /api/pods/ignored
```

Get all dismissed pod failures.

**Response:** Same format as `/api/pods/failed`

### Dismiss Pod Failure

```
DELETE /api/pods/failed/{pod_id}
```

Mark a pod failure as resolved/dismissed.

**Parameters:**
- `pod_id` (path): Integer ID of the pod failure

**Response:** `200 OK`
```json
{
  "message": "Pod failure dismissed"
}
```

### Restore Dismissed Pod

```
PUT /api/pods/ignored/{pod_id}/restore
```

Restore a previously dismissed pod failure.

**Response:** `200 OK`
```json
{
  "message": "Pod failure restored"
}
```

### Get Pod History

```
GET /api/pods/history
```

Get all resolved pod failures.

**Response:** `200 OK`
```json
[
  {
    "id": 1,
    "pod_name": "my-app-7d9f8b6c4-abc12",
    "namespace": "default",
    "status": "resolved",
    "resolved_at": "2024-01-15T11:30:00Z",
    ...
  }
]
```

### Update Pod Status

```
PUT /api/pods/{pod_id}/status
```

Update pod status (investigating, resolved, ignored).

**Request Body:**
```json
{
  "status": "investigating"
}
```

**Valid statuses:** `new`, `investigating`, `resolved`, `ignored`

**Response:** `200 OK`
```json
{
  "message": "Pod status updated to investigating"
}
```

### Retry AI Solution

```
POST /api/pods/failed/{pod_id}/retry-solution
```

Regenerate the AI solution for a pod failure.

**Response:** `200 OK`

Returns the updated `PodFailureResponse` with new solution.

### Dismiss Deleted Pod

```
POST /api/pods/dismiss-deleted
```

Auto-dismiss pods that have been deleted from the cluster.

**Request Body:**
```json
{
  "namespace": "default",
  "pod_name": "my-app-7d9f8b6c4-abc12"
}
```

**Response:** `200 OK`
```json
{
  "message": "Deleted pod dismissed"
}
```

### Get Pod Logs

```
GET /api/pods/{namespace}/{pod_name}/logs
```

Fetch logs from a running or failed pod.

**Parameters:**
- `namespace` (path): Pod namespace
- `pod_name` (path): Pod name
- `container` (query, optional): Container name
- `tail_lines` (query, default: 100): Number of lines (1-5000)
- `previous` (query, default: false): Get logs from previous container instance

**Response:** `200 OK`
```json
{
  "pod_name": "my-app-7d9f8b6c4-abc12",
  "namespace": "default",
  "container": "app",
  "containers": ["app", "sidecar"],
  "logs": "2024-01-15 10:30:00 INFO Starting application...\n...",
  "tail_lines": 100,
  "previous": false
}
```

### Stream Pod Logs (SSE)

```
GET /api/pods/{namespace}/{pod_name}/logs/stream
```

Stream live logs using Server-Sent Events.

**Parameters:**
- `namespace` (path): Pod namespace
- `pod_name` (path): Pod name
- `container` (query, optional): Container name
- `tail_lines` (query, default: 100): Initial lines (1-1000)

**Response:** `200 OK` (text/event-stream)
```
data: 2024-01-15 10:30:00 INFO Starting application...

data: 2024-01-15 10:30:01 INFO Connected to database

: heartbeat

data: 2024-01-15 10:30:02 ERROR Connection lost
```

---

## Security Scanning

### Report Security Finding

```
POST /api/security/findings
```

Report a security issue from the scanner.

**Request Body:**
```json
{
  "resource_type": "Pod",
  "resource_name": "my-app-7d9f8b6c4-abc12",
  "namespace": "default",
  "check_name": "privileged_container",
  "severity": "critical",
  "message": "Container 'app' is running in privileged mode",
  "remediation": "Remove 'privileged: true' from securityContext",
  "details": {
    "container": "app",
    "field": "securityContext.privileged"
  }
}
```

**Response:** `200 OK`
```json
{
  "id": 1,
  "resource_type": "Pod",
  "resource_name": "my-app-7d9f8b6c4-abc12",
  "namespace": "default",
  "check_name": "privileged_container",
  "severity": "critical",
  "message": "Container 'app' is running in privileged mode",
  "remediation": "Remove 'privileged: true' from securityContext",
  "details": {...}
}
```

### List Security Findings

```
GET /api/security/findings
```

Get all active security findings.

**Response:** `200 OK`
```json
[
  {
    "id": 1,
    "resource_type": "Pod",
    "resource_name": "my-app-7d9f8b6c4-abc12",
    "namespace": "default",
    "check_name": "privileged_container",
    "severity": "critical",
    "message": "...",
    "remediation": "...",
    "details": {...}
  }
]
```

### Dismiss Security Finding

```
DELETE /api/security/findings/{finding_id}
```

Dismiss a security finding.

**Response:** `200 OK`
```json
{
  "message": "Security finding dismissed"
}
```

### Restore Security Finding

```
PUT /api/security/findings/{finding_id}/restore
```

Restore a dismissed security finding.

**Response:** `200 OK`
```json
{
  "message": "Security finding restored"
}
```

### Clear All Security Findings

```
POST /api/security/scan/clear
```

Clear all security findings (for fresh scans).

**Response:** `200 OK`
```json
{
  "message": "Security findings cleared"
}
```

### Delete Findings by Resource

```
DELETE /api/security/findings/resource/{resource_type}/{namespace}/{resource_name}
```

Delete all findings for a specific resource (when deleted from cluster).

**Response:** `200 OK`
```json
{
  "message": "Deleted 3 findings for resource",
  "count": 3
}
```

### Generate AI Security Fix

```
POST /api/security/findings/{finding_id}/fix
```

Generate an AI-powered remediation for a security finding.

**Response:** `200 OK`
```json
{
  "fix": "## Security Issue\nPrivileged container detected...\n\n## Remediation Steps\n1. Remove privileged: true from securityContext...\n\n## Example Fix\n```yaml\nsecurityContext:\n  privileged: false\n```"
}
```

### Get Trusted Registries

```
GET /api/security/trusted-registries
```

Get list of trusted container registries.

**Response:** `200 OK`
```json
[
  "docker.io",
  "gcr.io",
  "ghcr.io",
  "quay.io",
  "my-registry.example.com"
]
```

### Add Trusted Registry

```
POST /api/security/trusted-registries
```

Add a trusted container registry.

**Request Body:**
```json
{
  "registry": "my-registry.example.com"
}
```

**Response:** `200 OK`
```json
{
  "message": "Registry 'my-registry.example.com' added to trusted list"
}
```

### Remove Trusted Registry

```
DELETE /api/security/trusted-registries/{registry}
```

Remove a registry from trusted list.

**Response:** `200 OK`
```json
{
  "message": "Registry 'my-registry.example.com' removed from trusted list"
}
```

---

## Metrics

### Prometheus Metrics

```
GET /metrics
```

Get Prometheus-formatted metrics.

**Response:** `200 OK` (text/plain)
```
# HELP kure_pod_failures_total Total number of pod failures detected
# TYPE kure_pod_failures_total counter
kure_pod_failures_total 42

# HELP kure_security_findings_total Total number of security findings
# TYPE kure_security_findings_total counter
kure_security_findings_total 15

# HELP kure_websocket_connections Active WebSocket connections
# TYPE kure_websocket_connections gauge
kure_websocket_connections 3
```

---

## Mirror Pod Testing

### Preview Mirror Fix

```
POST /api/mirror/preview/{pod_id}
```

Generate an AI-fixed manifest for a failing pod without deploying it. Requires admin role.

**Parameters:**
- `pod_id` (path): Integer ID of the pod failure

**Response:** `200 OK`
```json
{
  "fixed_manifest": "apiVersion: v1\nkind: Pod\n...",
  "explanation": "## Changes Made\n1. Added resource limits...",
  "is_fallback": false
}
```

### Deploy Mirror Pod

```
POST /api/mirror/deploy/{pod_id}
```

Deploy a mirror pod from a failing pod with an AI-generated fix applied. Requires admin role.

**Request Body (optional):**
```json
{
  "ttl_seconds": 180,
  "manifest": "apiVersion: v1\nkind: Pod\n..."
}
```

If `manifest` is provided, it is used instead of generating a new one. If `ttl_seconds` is omitted, the admin-configured default TTL is used.

**Response:** `200 OK`
```json
{
  "mirror_id": "abc123",
  "mirror_pod_name": "my-app-mirror-abc123",
  "namespace": "default",
  "status": "Pending",
  "ttl_seconds": 180,
  "created_at": "2026-03-26T10:30:00Z",
  "fixed_manifest": "...",
  "explanation": "..."
}
```

### Get Mirror Pod Status

```
GET /api/mirror/status/{mirror_id}
```

Get the current status of a mirror pod.

**Response:** `200 OK`
```json
{
  "mirror_id": "abc123",
  "mirror_pod_name": "my-app-mirror-abc123",
  "namespace": "default",
  "phase": "Running",
  "ttl_seconds": 180,
  "created_at": "2026-03-26T10:30:00Z",
  "expires_at": "2026-03-26T10:33:00Z",
  "conditions": [...],
  "container_statuses": [...]
}
```

### Delete Mirror Pod

```
DELETE /api/mirror/{mirror_id}
```

Manually delete a mirror pod before TTL expires. Requires admin role.

**Response:** `200 OK`
```json
{
  "message": "Mirror pod deleted"
}
```

### List Active Mirror Pods

```
GET /api/mirror/active
```

List all currently active mirror pods.

**Response:** `200 OK`
```json
[
  {
    "mirror_id": "abc123",
    "mirror_pod_name": "my-app-mirror-abc123",
    "namespace": "default",
    "source_pod_name": "my-app-7d9f8b6c4-abc12",
    "pod_failure_id": 1,
    "phase": "Running",
    "ttl_seconds": 180,
    "created_at": "2026-03-26T10:30:00Z",
    "expires_at": "2026-03-26T10:33:00Z"
  }
]
```

### Get Mirror TTL Setting

```
GET /api/admin/settings/mirror-ttl
```

Get the default mirror pod TTL setting.

**Response:** `200 OK`
```json
{
  "seconds": 180
}
```

### Set Mirror TTL Setting

```
PUT /api/admin/settings/mirror-ttl
```

Set the default mirror pod TTL. Requires admin role.

**Request Body:**
```json
{
  "seconds": 300
}
```

Valid range: 30 - 3600 seconds.

**Response:** `200 OK`
```json
{
  "seconds": 300
}
```

---

## Diagram

> Introduced in **2.3.2**. All endpoints are gated by `require_read`.

### List namespaces

```
GET /api/diagram/namespaces
```

Returns the list of namespaces available to the topology service.

**Response:** `200 OK`
```json
{
  "namespaces": ["default", "kube-system", "kure-system"]
}
```

### Per-namespace graph

```
GET /api/diagram/namespace/{namespace}
```

Returns the topology graph for a namespace -- every workload in that
namespace plus their fan-out (Services, Endpoints / EndpointSlices,
Ingresses, HPAs, NetworkPolicies, ConfigMaps, Secrets, PVCs,
ServiceAccounts).

**Response:** `200 OK`
```json
{
  "nodes": [
    { "id": "...", "kind": "Deployment", "name": "...", "namespace": "..." }
  ],
  "edges": [
    { "id": "...", "source": "...", "target": "...", "kind": "owns" }
  ],
  "groups": [
    { "id": "...", "label": "my-app", "members": ["..."] }
  ]
}
```

### Per-workload graph

```
GET /api/diagram/workload/{namespace}/{kind}/{name}
```

Returns the topology graph scoped to a single workload plus its
ancestors and descendants.

**Valid `kind` values:** `Deployment`, `StatefulSet`, `DaemonSet`,
`Job`, `CronJob`.

**Response:** same shape as the per-namespace graph.

### Get node manifest

```
GET /api/diagram/manifest/{namespace}/{kind}/{name}
```

Fetches the live manifest for a graph node.

**Response:** `200 OK`
```json
{
  "manifest": "apiVersion: v1\nkind: ConfigMap\n..."
}
```

**Response:** `403 Forbidden` for `kind=Secret`. This is **by design**:
the backend ServiceAccount intentionally has no read access to Secrets.
The frontend renders a "no read access by design" info banner instead
of fetching.

```json
{
  "detail": "Secret manifests are not readable by design."
}
```

---

## Admin - LLM Configuration

### Get LLM Status

```
GET /api/admin/llm/status
```

Get current LLM configuration status.

**Response:** `200 OK`
```json
{
  "configured": true,
  "provider": "openai",
  "model": "gpt-5-mini",
  "source": "database"
}
```

Or if not configured:
```json
{
  "configured": false,
  "provider": null,
  "model": null,
  "source": null
}
```

### Save LLM Configuration

```
POST /api/admin/llm/config
```

Save LLM provider configuration.

**Request Body:**
```json
{
  "provider": "openai",
  "api_key": "sk-...",
  "model": "gpt-5-mini"
}
```

**Supported Providers:**
- `ollama` - Ollama (local inference, default `llama3.2`)
- `openai` - OpenAI (default `gpt-5-mini`; also `gpt-5`, `gpt-4.1`, `gpt-4o`)
- `anthropic` or `claude` - Anthropic (default `claude-sonnet-4-5`; also `claude-opus-4-5`, `claude-haiku-4-5`)
- `groq` or `groq_cloud` - Groq (default `meta-llama/llama-4-scout-17b-16e-instruct`; also `meta-llama/llama-4-maverick-17b-128e-instruct`, `llama-3.3-70b-versatile`)
- `gemini` or `google` - Google Gemini (default `gemini-2.5-flash`; also `gemini-2.5-pro`, `gemini-2.0-flash-lite`)
- `copilot`, `github`, or `github_models` - GitHub Copilot / GitHub Models (default `openai/gpt-5-mini`; also `openai/gpt-5`, `anthropic/claude-sonnet-4`). Auth via GitHub PAT (fine-grained, `Models` permission). Base URL defaults to `https://models.github.ai/inference`; OpenAI-compatible API.

**Response:** `200 OK`
```json
{
  "id": 1,
  "provider": "openai",
  "model": "gpt-5-mini",
  "configured": true,
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T10:30:00Z"
}
```

### Test LLM Configuration

```
POST /api/admin/llm/test
```

Test LLM connection without saving.

**Request Body:**
```json
{
  "provider": "openai",
  "api_key": "sk-...",
  "model": "gpt-5-mini"
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "message": "LLM connection successful"
}
```

Or on failure:
```json
{
  "success": false,
  "message": "Invalid API key"
}
```

### Delete LLM Configuration

```
DELETE /api/admin/llm/config
```

Remove LLM configuration (reverts to rule-based solutions).

**Response:** `200 OK`
```json
{
  "message": "LLM configuration deleted"
}
```

---

## Admin - Exclusions

### Get Excluded Namespaces

```
GET /api/admin/excluded-namespaces
```

Get namespaces excluded from security scanning.

**Response:** `200 OK`
```json
[
  {
    "id": 1,
    "namespace": "kube-system",
    "created_at": "2024-01-15T10:30:00Z"
  }
]
```

### Add Excluded Namespace

```
POST /api/admin/excluded-namespaces
```

Exclude a namespace from security scanning.

**Request Body:**
```json
{
  "namespace": "kube-system"
}
```

**Response:** `200 OK`
```json
{
  "id": 1,
  "namespace": "kube-system",
  "created_at": "2024-01-15T10:30:00Z"
}
```

### Remove Excluded Namespace

```
DELETE /api/admin/excluded-namespaces/{namespace}
```

Remove a namespace from exclusion list.

**Response:** `200 OK`
```json
{
  "message": "Namespace 'kube-system' removed from exclusion list"
}
```

### Get Excluded Pods

```
GET /api/admin/excluded-pods
```

Get pod patterns excluded from failure monitoring.

**Response:** `200 OK`
```json
[
  {
    "id": 1,
    "pod_name": "test-*",
    "created_at": "2024-01-15T10:30:00Z"
  }
]
```

### Add Excluded Pod

```
POST /api/admin/excluded-pods
```

Add a pod pattern to exclusion list.

**Request Body:**
```json
{
  "pod_name": "test-*"
}
```

**Response:** `200 OK`
```json
{
  "id": 1,
  "pod_name": "test-*",
  "created_at": "2024-01-15T10:30:00Z"
}
```

### Remove Excluded Pod

```
DELETE /api/admin/excluded-pods/{pod_name}
```

Remove a pod pattern from exclusion list.

**Response:** `200 OK`
```json
{
  "message": "Pod 'test-*' removed from exclusion list"
}
```

---

## Admin - Notifications

### Get Notification Settings

```
GET /api/admin/notifications
```

Get all notification provider settings.

**Response:** `200 OK`
```json
[
  {
    "id": 1,
    "provider": "slack",
    "enabled": true,
    "config": {
      "webhook_url": "https://hooks.slack.com/..."
    },
    "created_at": "2024-01-15T10:30:00Z"
  }
]
```

### Create Notification Setting

```
POST /api/admin/notifications
```

Create or update notification provider.

**Request Body:**
```json
{
  "provider": "slack",
  "enabled": true,
  "config": {
    "webhook_url": "https://hooks.slack.com/services/..."
  }
}
```

**Response:** `200 OK`
```json
{
  "id": 1,
  "provider": "slack",
  "enabled": true,
  "config": {...},
  "created_at": "2024-01-15T10:30:00Z"
}
```

### Update Notification Setting

```
PUT /api/admin/notifications/{provider}
```

Update an existing notification setting.

**Response:** `200 OK`

### Delete Notification Setting

```
DELETE /api/admin/notifications/{provider}
```

Delete a notification provider.

**Response:** `200 OK`
```json
{
  "message": "Notification setting for 'slack' deleted"
}
```

### Test Notification

```
POST /api/admin/notifications/{provider}/test
```

Send a test notification.

**Response:** `200 OK`
```json
{
  "message": "Test notification sent successfully via slack"
}
```

---

## Admin - Settings

### Get App Setting

```
GET /api/admin/settings/{key}
```

Get an application setting.

**Parameters:**
- `key` (path): Setting key (e.g., `history_retention_minutes`, `ignored_retention_minutes`)

**Response:** `200 OK`
```json
{
  "key": "history_retention_minutes",
  "value": "10080"
}
```

### Set App Setting

```
POST /api/admin/settings/{key}
```

Set an application setting.

**Request Body:**
```json
{
  "value": "10080"
}
```

**Common settings:**
- `history_retention_minutes` - Auto-delete resolved pods after X minutes (0 = disabled)
- `ignored_retention_minutes` - Auto-delete ignored pods after X minutes (0 = disabled)

**Response:** `200 OK`
```json
{
  "key": "history_retention_minutes",
  "value": "10080"
}
```

---

## WebSocket API

### Connect

```
WS /api/ws
```

Connect to receive real-time updates.

### Message Types

**Pod Failure:**
```json
{
  "type": "pod_failure",
  "data": {
    "id": 1,
    "pod_name": "...",
    "namespace": "...",
    "failure_reason": "...",
    "solution": "..."
  }
}
```

**Pod Deleted:**
```json
{
  "type": "pod_deleted",
  "data": {
    "namespace": "default",
    "pod_name": "my-app-7d9f8b6c4-abc12"
  }
}
```

**Solution Updated:**
```json
{
  "type": "solution_updated",
  "data": {
    "id": 1,
    "solution": "..."
  }
}
```

**Security Finding:**
```json
{
  "type": "security_finding",
  "data": {
    "id": 1,
    "resource_name": "...",
    "severity": "critical",
    "message": "..."
  }
}
```

**Namespace Exclusion Change:**
```json
{
  "type": "namespace_exclusion",
  "data": {
    "namespace": "kube-system",
    "action": "excluded"
  }
}
```

**Trusted Registry Change:**
```json
{
  "type": "trusted_registry_change",
  "data": {
    "registry": "my-registry.example.com",
    "action": "added"
  }
}
```

**Pod Status Change:**
```json
{
  "type": "pod_status_change",
  "data": {
    "id": 1,
    "pod_name": "my-app-xxx",
    "status": "investigating"
  }
}
```

**Security Rescan Status:**
```json
{
  "type": "security_rescan_status",
  "data": {
    "status": "started",
    "reason": "trusted_registry_change"
  }
}
```

---

## Error Responses

All endpoints may return these error responses:

**400 Bad Request:**
```json
{
  "detail": "Pod name and namespace are required"
}
```

**404 Not Found:**
```json
{
  "detail": "Pod failure not found"
}
```

**500 Internal Server Error:**
```json
{
  "detail": "Internal server error while processing pod failure: ..."
}
```

**503 Service Unavailable:**
```json
{
  "detail": "Kubernetes client not available"
}
```

---

## OpenAPI Documentation

Interactive API documentation is available at:
- **Swagger UI:** `http://<backend-host>:8000/docs`
- **ReDoc:** `http://<backend-host>:8000/redoc`

## Next Steps

- [[Architecture]] - System design
- [[Configuration]] - Configuration options
- [[Troubleshooting]] - Common issues
