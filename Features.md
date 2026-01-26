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

## Admin Panel

### LLM Configuration

Configure your AI provider:

1. Go to **Admin Panel**
2. Select **AI Configuration**
3. Choose provider (OpenAI, Anthropic, Groq)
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

Toggle dark mode:
- Click the sun/moon icon in the header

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

## Requirements

### metrics-server

Required for CPU/memory metrics:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

### RBAC Permissions

The agent requires these permissions:
- List/watch pods across all namespaces
- Get pod logs
- List/watch events
- Get nodes and node metrics

## Next Steps

- [[Architecture]] - How it all works together
- [[API Reference]] - Backend API documentation
- [[Troubleshooting]] - Common issues
