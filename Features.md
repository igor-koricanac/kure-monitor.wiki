# Features

Comprehensive documentation of all Kure Monitor features.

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

## Cluster Metrics

### Overview Dashboard

Real-time cluster health metrics:

- **CPU Usage**: Current vs allocatable
- **Memory Usage**: Current vs allocatable
- **Storage Usage**: Used vs total
- **Pod Count**: Running pods vs total capacity

### Node Details

Click on any node to view:

- CPU and memory usage with progress bars
- Allocatable resources
- Node conditions (Ready, MemoryPressure, DiskPressure)
- Labels and annotations

### Pod Metrics

View individual pod metrics:

1. Go to **Cluster Metrics** tab
2. Find pod in the table
3. Click **Metrics** button
4. View CPU and memory charts with history

**Metrics include:**
- Current CPU usage (millicores)
- Current memory usage (Mi)
- Historical trend (last 15 readings)

### Namespace Filtering

Filter pods by namespace:

1. Use the namespace dropdown
2. Select specific namespace or "All Namespaces"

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
3. Choose provider (OpenAI, Anthropic, Groq, or Google Gemini)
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
- Pod details, logs viewer, and monitoring tab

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

### API Key Authentication

Kure Monitor supports optional API key authentication to protect the dashboard and API.

**Enable via Helm:**
```bash
openssl rand -base64 32  # Generate a key
helm install kure-monitor kure-monitor/kure \
  --set auth.apiKey=YOUR_KEY \
  --namespace kure-system --create-namespace
```

### Login Page

When auth is enabled:
1. Navigate to the dashboard URL
2. A login page appears
3. Enter the API key
4. Click **Sign In**

The key is stored in the browser's session storage and cleared when the tab is closed.

### Logout

Click the **Logout** button in the dashboard header (next to the theme toggle) to sign out and return to the login page.

### Backward Compatibility

If no API key is configured, authentication is disabled. The dashboard works exactly as before with no login required. This is the default behavior.

### Protected Resources

When auth is enabled:
- All dashboard API calls include the `Authorization: Bearer <key>` header
- WebSocket connections include `?token=<key>`
- SSE log streams include `?token=<key>`
- Internal agent/scanner traffic is exempt (protected by NetworkPolicy)

## Requirements

### metrics-server

Required for CPU/memory metrics:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

### RBAC Permissions

**Agent** requires these permissions:
- List/watch pods across all namespaces
- Get pod logs
- List/watch events
- Get nodes and node metrics

**Backend** requires these permissions (for mirror pod feature):
- Get/list/create/delete pods
- Get pod logs
- List events

## Next Steps

- [[Architecture]] - How it all works together
- [[API Reference]] - Backend API documentation
- [[Troubleshooting]] - Common issues
