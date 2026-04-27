# Features

Comprehensive documentation of all Kure Monitor features.

## Topology Diagram

> Introduced in **2.3.2**.

The **Diagram** tab renders an interactive Kubernetes topology graph,
computed deterministically from live cluster state by the backend.

### Modes

- **Per-namespace** -- shows every workload in a namespace plus their
  Services, Endpoints / EndpointSlices, Ingresses, HPAs, NetworkPolicies,
  and the ConfigMaps / Secrets / PVCs / ServiceAccounts they reference.
- **Per-workload** -- focuses on a single workload (Deployment,
  StatefulSet, DaemonSet, Job, or CronJob) plus its ancestors and
  descendants.

### Interactions

- **Click a node** -> opens a side panel with the live manifest fetched
  from the cluster.
  - For Secret nodes, the panel shows a "no read access by design" info
    banner instead of the manifest body. See the security note below.
- **Click an edge** -> focus that path. Ancestors and descendants of the
  edge stay highlighted; the rest dims. Click the same edge again or
  click the background to clear focus.
- **Group collapse / expand** -- nodes sharing the same
  `app.kubernetes.io/name` (or `app`) label can be folded.

### How the graph is built

Edges are derived from owner references, label selectors,
service -> endpoints, ingress backends, HPA targets, NetworkPolicy
selectors, and volume / `envFrom` references. EndpointSlices are
preferred; Endpoints is used as a fallback. The graph is cached
in-memory on the backend with a 15s TTL.

### Security: Secret values are never read

The backend ServiceAccount is **intentionally not granted access to
Secrets**. Secret nodes are derived purely from workload spec references
(`envFrom`, `env.valueFrom`, volume mounts). The
`/api/diagram/manifest/{ns}/{kind}/{name}` endpoint hard-rejects
`kind=Secret` with HTTP 403, and the UI renders a "no read access by
design" info banner instead of the manifest body.

### RBAC required

The Diagram feature requires an expanded backend ClusterRole. If you
upgraded from 2.3.0 in-place, **reapply RBAC** (`helm upgrade` for the
chart, or `kubectl apply -f k8s/rbac.yaml` for raw manifests). Without
this, the backend returns HTTP 403 when the tab is opened. See
[[Release-Notes-2.3.2]] for the full list of new permissions.

## Pod Monitoring

### Real-Time Failure Detection

Kure Monitor continuously watches all pods across your cluster and detects failures in real-time.

**Detected Failure Types:**

| Failure Reason | Description |
|----------------|-------------|
| `CrashLoopBackOff` | Container keeps crashing and restarting |
| `ImagePullBackOff` | Unable to pull container image |
| `ErrImagePull` | Error during image pull |
| `CreateContainerError` | Error creating container |
| `RunContainerError` | Error running container |
| `OOMKilled` | Container killed due to out of memory |
| `Pending` | Pod stuck in pending state |
| `FailedScheduling` | Cannot schedule pod to any node |
| `FailedMount` | Volume mount failure |

### AI-Powered Solutions

When a failure is detected, Kure Monitor generates contextual troubleshooting solutions using AI.

**How it works:**
1. Agent detects pod failure
2. Collects context: events, logs, manifest, container statuses
3. Sends to backend
4. LLM generates tailored solution
5. Solution displayed in dashboard

**Solution includes:**
- What's wrong (diagnosis)
- How to fix it (step-by-step)
- Prevention tips
- Useful kubectl commands

### Pod Details View

Click on any failed pod to see:

- **Pod Details**: Node, phase, creation time
- **Error Details**: Failure reason and message
- **Container Status**: State, image, restart count
- **Recent Events**: Kubernetes events
- **AI Solution**: Generated troubleshooting guide

### Pod Logs

View logs for any failing pod:

1. Expand the pod row
2. Click **Logs** button
3. Select container (if multiple)
4. Choose line count (50, 100, 500, 1000, 2000)
5. Toggle "Previous container" for crashed container logs

**Features:**
- Download logs as text file
- Refresh button
- Scroll to bottom
- Container selection

### View Manifest

Inspect the full pod manifest with syntax highlighting:

1. Click **View Manifest** button
2. Lines mentioned in AI solution are highlighted
3. Copy or download manifest

### Mirror Pod Testing

Test AI-generated fixes on a temporary copy of a failing pod before committing changes to Git.

**How it works:**

1. Expand a failing pod and click **Test Fix**
2. AI generates a fixed YAML manifest based on the failure analysis
3. Optionally click **Edit Manifest** to review and modify the fix
4. Click **Deploy** to create a temporary mirror pod with the fix applied
5. Monitor the mirror pod status with a live countdown timer
6. Mirror pod auto-deletes after the configured TTL (default: 3 minutes)

**Features:**
- AI-generated manifest fixes based on pod failure context (events, logs, manifest)
- Manifest editor to review and modify fixes before deploying
- Manifest cleanup strips Kubernetes runtime noise (auto-injected tolerations, service account tokens, scheduler fields)
- Configurable TTL (30 seconds to 60 minutes) via Admin panel
- Live status tracking with countdown timer
- Mirror pods are automatically excluded from monitoring and security scanning
- Manual delete option to clean up early

**Configuration:**
- Go to **Admin Panel** > **Settings**
- Adjust **Mirror Pod TTL** (default: 180 seconds / 3 minutes)
- Min: 30 seconds, Max: 3600 seconds (60 minutes)

**Requirements:**
- Backend service account needs pod create/delete permissions (included by default in Helm chart RBAC)

## Security Scanning

### Automated Security Checks

The security scanner continuously audits pods for misconfigurations.

**Checks performed:**

| Check | Severity | Description |
|-------|----------|-------------|
| Privileged containers | Critical | Container running with elevated privileges |
| Host network | Critical | Pod using host network namespace |
| Host PID | Critical | Pod using host PID namespace |
| Run as root | High | Container running as root user |
| Missing security context | High | No security context defined |
| Missing resource limits | Medium | No CPU/memory limits set |
| Writable root filesystem | Medium | Root filesystem is writable |
| ServiceAccount token mounted | Low | Default SA token auto-mounted |

### Security Dashboard

View all security issues:

1. Go to **Security** tab
2. Filter by severity (Critical, High, Medium, Low)
3. Filter by namespace
4. Click on issue for remediation steps

### Issue Details

Each security issue includes:

- Affected pod and namespace
- Severity level
- Description of the issue
- Step-by-step remediation guide
- Example YAML fix

### AI Security Fixes

Get AI-generated remediation for security findings:

1. Click on any security finding
2. Click **Generate AI Fix** button
3. LLM analyzes the finding and generates:
   - Detailed explanation of the security risk
   - Step-by-step remediation instructions
   - Example YAML patches
   - Best practices recommendations

### Trusted Container Registries

Mark container registries as trusted to filter untrusted registry findings:

1. Go to **Admin Panel** → **Suppressions**
2. Scroll to **Trusted Container Registries**
3. Add trusted registries (e.g., `gcr.io`, `ghcr.io`)
4. Security scanner automatically rescans when registries are added/removed

**Default trusted registries:**
- `docker.io`
- `gcr.io`
- `ghcr.io`
- `quay.io`
- `registry.k8s.io`
- `mcr.microsoft.com`
- `public.ecr.aws`

### Export Findings

Export security findings for reporting:

1. Go to **Security** tab
2. Click **Export** dropdown
3. Choose format:
   - **CSV** - Spreadsheet compatible
   - **JSON** - Machine readable
   - **PDF** - Formatted report

## Pod Lifecycle Management

### Pod States

Pods can be in different states:

| State | Description |
|-------|-------------|
| **Active** | Currently failing pods requiring attention |
| **Investigating** | Pods being actively worked on |
| **Resolved** | Fixed pods (moved to history) |
| **Ignored** | Pods intentionally ignored |

### Managing Pod States

1. **Mark as Investigating**: Click the eye icon to indicate you're working on it
2. **Mark as Resolved**: Click the checkmark when fixed
3. **Ignore**: Click the ignore icon to hide from active view
4. **Restore**: Restore ignored or resolved pods back to active

### History Retention

Configure automatic cleanup of old pods:

1. Go to **Admin Panel** → **Settings**
2. Set **Resolved History Retention** (e.g., 7 days)
3. Set **Ignored History Retention** (e.g., 30 days)
4. Pods older than retention period are automatically deleted

## Prometheus Integration

### Metrics Endpoint

Kure Monitor exposes Prometheus metrics at `/metrics`:

```bash
curl http://<backend>:8000/metrics
```

### Available Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `kure_pod_failures_total` | Counter | Total pod failures detected |
| `kure_security_findings_total` | Counter | Total security findings |
| `kure_ai_solutions_generated` | Counter | AI solutions generated |
| `kure_websocket_connections` | Gauge | Active WebSocket connections |

### ServiceMonitor (Prometheus Operator)

Enable ServiceMonitor for automatic scraping:

```yaml
# values.yaml
prometheus:
  enabled: true
  namespace: monitoring
  serviceMonitor:
    enabled: true
```

## Admin Panel

### LLM Configuration

Configure your AI provider:

1. Go to **Admin Panel**
2. Select **AI Configuration**
3. Choose provider (OpenAI, Anthropic, Groq, Google Gemini, GitHub Copilot, or Ollama)
4. Enter API key
5. Select model
6. Test connection
7. Save

### Namespace Exclusions

Exclude namespaces from security scanning:

```
kube-system
kube-public
monitoring
```

### Pod Exclusions

Exclude pods from failure monitoring using patterns:

```
test-*
*-job-*
debug-*
```

### Security Rule Exclusions

Exclude specific security rules globally or per-namespace:

**Global Exclusions:**
1. Go to **Admin Panel** → **Suppressions**
2. Under **Global Rule Exclusions**, select rules to exclude
3. Multi-select supported - hold Ctrl/Cmd to select multiple

**Per-Namespace Exclusions:**
1. Enter namespace name
2. Select rules to exclude for that namespace
3. Click **Add**

### Pending Grace Period

Configure how long to wait before reporting pending pods as failed:

1. Set via Helm values:
```yaml
agent:
  pendingGracePeriod: 120  # seconds (default: 2 minutes)
```

2. Pods stuck in Pending state are given this grace period before being flagged

### Mirror Pod TTL

Configure the default time-to-live for mirror pods:

1. Go to **Admin Panel** > **Settings**
2. Adjust **Mirror Pod TTL** (default: 180 seconds)
3. Valid range: 30 - 3600 seconds

Mirror pods are automatically deleted after the configured TTL expires.

### Notification Settings

#### Slack Webhooks

1. Create Slack app with incoming webhooks
2. Copy webhook URL
3. Paste in Admin Panel
4. Test and save

**Notification triggers:**
- New pod failure detected
- Critical security issue found

## Dashboard Features

### Dark Mode

Toggle dark mode by clicking the sun/moon icon in the header.

Dark theme is fully supported across all components including:
- Status badges and action buttons
- Admin panels and settings modals
- Security fix modal and manifest viewer
- Notification settings and suppression management
- Pod details and logs viewer

### Real-Time Updates

All data updates in real-time via WebSocket:
- No manual refresh needed
- Instant failure notifications
- Live metrics updates

### Pod Failure Dismissal

Dismiss resolved failures:
1. Click dismiss icon on pod row
2. Pod moves to dismissed section
3. Can be restored if needed

### Retry AI Solution

If AI solution is not helpful:
1. Click **Retry AI** button
2. New solution generated with fresh context

## Authentication

### User Accounts

Kure Monitor 2.3+ uses **user accounts** (no shared API keys). The Helm
chart wires everything up automatically - there are no `auth.*` values to
set at install time.

**Roles:**

| Role  | Permissions |
|-------|-------------|
| `read`  | View pod failures and security findings |
| `write` | Everything `read` can do, plus dismiss/resolve, trigger rescans, edit suppressions |
| `admin` | Everything `write` can do, plus user management, LLM config, notifications |

### Initial Setup

On first visit, the dashboard prompts the very first user to create the
**initial admin** (username + password). Subsequent users are invited from
the Admin panel > Users page.

### Login and Logout

Sessions are backed by an HttpOnly cookie (`kure_session`) signed with
`SESSION_SECRET`. Login is rate-limited (5 attempts per 30 seconds).

Click **Logout** in the dashboard header to end the session.

### Service-to-service Auth

Agent and security scanner use a separate shared `SERVICE_TOKEN` (the
`X-Service-Token` header, `?token=` on WebSocket connections). Both
`SERVICE_TOKEN` and `SESSION_SECRET` live in the `<release>-bootstrap`
Secret and are preserved across `helm upgrade`.

### Backward Compatibility

If no API key is configured, authentication is disabled. The dashboard works exactly as before with no login required. This is the default behavior.

### Protected Resources

When auth is enabled:
- All dashboard API calls include the `Authorization: Bearer <key>` header
- WebSocket connections include `?token=<key>`
- SSE log streams include `?token=<key>`
- Internal agent/scanner traffic is exempt (protected by NetworkPolicy)

## Requirements

### RBAC Permissions

**Agent** requires these permissions:
- List/watch pods across all namespaces
- Get pod logs
- List/watch events

**Backend** requires these permissions (for mirror pod feature):
- Get/list/create/delete pods
- Get pod logs
- List events

## Next Steps

- [[Architecture]] - How it all works together
- [[API Reference]] - Backend API documentation
- [[Troubleshooting]] - Common issues
