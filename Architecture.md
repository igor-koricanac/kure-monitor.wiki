# Architecture

Detailed documentation of the Kure Monitor system design and components.

## System Overview

```
                                    ┌─────────────────────────┐
                                    │     LLM Providers       │
                                    │  OpenAI / Anthropic /   │
                                    │        Groq             │
                                    └───────────▲─────────────┘
                                                │
┌─────────────────┐                             │
│  Kure Agent     │    ┌──────────────────────────────────────┐
│  (DaemonSet)    │───>│          Kure Backend                │
│                 │    │          (FastAPI)                   │
│  - Pod Monitor  │    │                                      │
│  - Metrics      │    │  - REST API                          │
└─────────────────┘    │  - WebSocket Server                  │
        │              │  - Solution Engine                   │
        │              │  - LLM Integration                   │
        │              └──────────────────────────────────────┘
        │                      │                    │
        │                      │                    │
        v                      v                    v
┌─────────────────┐    ┌──────────────┐    ┌──────────────────┐
│  Kubernetes     │    │  PostgreSQL  │    │  Kure Frontend   │
│  API Server     │    │  Database    │    │  (React)         │
└─────────────────┘    └──────────────┘    └──────────────────┘
        ^                                          │
        │                                          │
┌─────────────────┐                                │
│ Security Scanner│                                │
│ (Deployment)    │────────────────────────────────┘
└─────────────────┘         WebSocket Updates
```

## Components

### 1. Kure Agent

**Type:** DaemonSet (runs on every node)

**Purpose:** Monitors Kubernetes pods for failures and collects cluster metrics.

**Key Responsibilities:**
- Watch pod events across all namespaces
- Detect failure states (CrashLoopBackOff, ImagePullBackOff, etc.)
- Collect pod logs and events for context
- Report failures to the backend
- Collect cluster-wide CPU/memory metrics

**Technology:**
- Python 3.11
- Kubernetes Python client
- asyncio for concurrent operations
- aiohttp for HTTP communication

**Data Collected:**
```json
{
  "name": "failing-pod",
  "namespace": "default",
  "reason": "CrashLoopBackOff",
  "message": "Back-off restarting failed container",
  "events": [...],
  "logs": "Error: Cannot connect to database...",
  "manifest": {...},
  "container_statuses": [...]
}
```

### 2. Kure Backend

**Type:** Deployment

**Purpose:** Central API server that processes failures and generates solutions.

**Key Responsibilities:**
- Receive failure reports from agents
- Generate AI-powered solutions using LLM providers
- Store failures and configurations in PostgreSQL
- Broadcast updates to frontend via WebSocket
- Manage admin configurations (LLM, suppressions, notifications)
- Deploy and manage mirror pods for testing AI-generated fixes

**Technology:**
- Python 3.11
- FastAPI framework
- Pydantic for data validation
- asyncpg for PostgreSQL
- WebSockets for real-time updates

**API Structure:**
```
/api
├── /auth
│   ├── GET /status          # Check if auth is enabled
│   └── POST /login          # Validate API key
├── /pods
│   ├── GET /failed          # List all failed pods
│   ├── POST /failed         # Report new failure (no auth)
│   └── DELETE /failed/{id}  # Dismiss failure
├── /mirror
│   ├── POST /preview/{id}   # Generate AI-fixed manifest preview
│   ├── POST /deploy/{id}    # Deploy mirror pod with fix
│   ├── GET /status/{id}     # Get mirror pod status
│   ├── DELETE /{id}         # Delete mirror pod
│   └── GET /active          # List active mirror pods
├── /metrics
│   ├── GET /cluster         # Cluster metrics
│   └── GET /pods/{name}     # Pod metrics
├── /security
│   └── GET /issues          # Security issues
├── /admin
│   ├── GET/POST /llm        # LLM configuration
│   ├── GET/POST /exclusions # Pod/namespace suppressions
│   ├── POST /notifications  # Notification settings
│   └── GET/PUT /settings/mirror-ttl  # Mirror pod TTL
└── /ws                      # WebSocket endpoint
```

### 3. Kure Frontend

**Type:** Deployment

**Purpose:** Web dashboard for monitoring and administration.

**Key Responsibilities:**
- Display failed pods in real-time
- Show AI-generated solutions
- Provide pod logs viewer
- Display cluster metrics
- Admin panel for configuration
- Security issues dashboard

**Technology:**
- React 18
- Tailwind CSS
- Lucide React icons
- WebSocket for real-time updates

**Pages:**
| Route | Description |
|-------|-------------|
| `/login` | Login page (when auth enabled) |
| `/` | Pod Monitoring dashboard |
| `/metrics` | Cluster Metrics view |
| `/security` | Security Issues |
| `/admin` | Admin Panel |

### 4. Security Scanner

**Type:** Deployment

**Purpose:** Audits pods for security misconfigurations.

**Key Responsibilities:**
- Scan all pods for security issues
- Check against predefined security rules
- Report findings to backend
- Periodic rescanning

**Security Checks:**
| Check | Severity | Description |
|-------|----------|-------------|
| Privileged containers | Critical | Container has privileged flag |
| Host network | Critical | Uses host network namespace |
| Host PID | Critical | Uses host PID namespace |
| Run as root | High | Container runs as UID 0 |
| No security context | High | Missing securityContext |
| No resource limits | Medium | Missing CPU/memory limits |
| Writable root FS | Medium | Root filesystem is writable |

### 5. PostgreSQL Database

**Type:** StatefulSet

**Purpose:** Persistent storage for all application data.

**Tables:**
| Table | Description |
|-------|-------------|
| `failed_pods` | Pod failure records with solutions |
| `security_issues` | Security scan results |
| `admin_config` | LLM and notification settings |
| `pod_exclusions` | Excluded pod patterns |
| `namespace_exclusions` | Excluded namespaces |
| `cluster_metrics` | Historical cluster metrics |

## Data Flow

### Pod Failure Detection Flow

```
1. Pod enters failure state (CrashLoopBackOff, etc.)
          │
          v
2. Agent detects via Kubernetes watch API
          │
          v
3. Agent collects context:
   - Pod events
   - Container logs (last 100 lines)
   - Pod manifest
   - Container statuses
          │
          v
4. Agent sends POST /api/pods/failed to Backend
          │
          v
5. Backend checks exclusion rules
          │
          v
6. Backend generates solution:
   - If LLM configured: Send to AI provider
   - If no LLM: Use rule-based solutions
          │
          v
7. Backend stores in PostgreSQL
          │
          v
8. Backend broadcasts via WebSocket
          │
          v
9. Frontend receives and displays
```

### Security Scanning Flow

```
1. Scanner lists all pods in cluster
          │
          v
2. For each pod, run security checks:
   - Check securityContext
   - Check hostNetwork, hostPID
   - Check resource limits
   - Check serviceAccount
          │
          v
3. Send findings to Backend
          │
          v
4. Backend stores in PostgreSQL
          │
          v
5. Frontend displays in Security tab
```

### Mirror Pod Testing Flow

```
1. User clicks "Test Fix" on a failing pod
          │
          v
2. Frontend calls POST /api/mirror/preview/{pod_id}
          │
          v
3. Backend generates AI-fixed manifest:
   - Fetches pod failure context (events, logs, manifest)
   - Strips Kubernetes runtime fields (tolerations, SA tokens, etc.)
   - Sends to LLM for fix generation
   - Returns fixed manifest + explanation
          │
          v
4. User reviews/edits manifest (optional)
          │
          v
5. User clicks Deploy → POST /api/mirror/deploy/{pod_id}
          │
          v
6. Backend creates mirror pod via Kubernetes API:
   - Renames pod with "-mirror-{hash}" suffix
   - Adds mirror labels (excluded from monitoring/scanning)
   - Tracks TTL for auto-cleanup
          │
          v
7. Frontend polls GET /api/mirror/status/{mirror_id}
          │
          v
8. Mirror pod auto-deletes after TTL expires
```

## Communication Protocols

### REST API

Used for:
- CRUD operations on failures
- Configuration management
- One-time data retrieval

### WebSocket

Used for:
- Real-time failure notifications
- Live metric updates
- Dashboard synchronization

**Message Format:**
```json
{
  "type": "pod_failure",
  "data": {
    "id": "uuid",
    "name": "pod-name",
    "namespace": "default",
    "reason": "CrashLoopBackOff",
    "solution": "..."
  }
}
```

### Internal Communication

| From | To | Protocol | Purpose |
|------|----|----------|---------|
| Agent | Backend | HTTP/REST | Report failures |
| Agent | K8s API | HTTPS | Watch pods |
| Scanner | Backend | HTTP/REST | Report issues |
| Scanner | K8s API | HTTPS | List pods |
| Backend | PostgreSQL | TCP | Data storage |
| Backend | LLM | HTTPS | Generate solutions |
| Frontend | Backend | HTTP/WS | UI data |

## Deployment Architecture

### Kubernetes Resources

```yaml
Namespace: kure-system
├── DaemonSet: kure-agent
│   └── Pod (one per node)
├── Deployment: kure-backend
│   └── Pod (replicas: 1-3)
├── Deployment: kure-frontend
│   └── Pod (replicas: 1-3)
├── Deployment: kure-security-scanner
│   └── Pod (replicas: 1)
├── StatefulSet: postgresql
│   └── Pod (replicas: 1)
├── Service: kure-backend (ClusterIP)
├── Service: kure-frontend (NodePort/LoadBalancer)
├── Service: postgresql (ClusterIP)
├── ConfigMap: kure-config
├── Secret: kure-secrets
├── ServiceAccount: kure-agent
├── ClusterRole: kure-agent
├── ClusterRoleBinding: kure-agent
└── NetworkPolicy: kure-network-policy
```

### RBAC Permissions

**Agent ServiceAccount:**
```yaml
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log", "events", "nodes"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["metrics.k8s.io"]
    resources: ["pods", "nodes"]
    verbs: ["get", "list"]
```

**Backend ServiceAccount:**
```yaml
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "create", "delete"]
  - apiGroups: [""]
    resources: ["pods/log"]
    verbs: ["get"]
  - apiGroups: [""]
    resources: ["events"]
    verbs: ["list"]
```

**Security Scanner ServiceAccount:**
```yaml
rules:
  - apiGroups: [""]
    resources: ["pods", "namespaces"]
    verbs: ["get", "list", "watch"]
```

## High Availability

### Recommendations

| Component | HA Strategy |
|-----------|-------------|
| Backend | Multiple replicas (2-3) |
| Frontend | Multiple replicas (2-3) |
| PostgreSQL | External managed DB (RDS, Cloud SQL) |
| Agent | DaemonSet (inherently HA) |
| Scanner | Single replica (stateless) |

### Load Balancing

- **Frontend:** Kubernetes Service with LoadBalancer or Ingress
- **Backend:** ClusterIP with internal load balancing
- **Database:** Connection pooling via asyncpg

## Security Considerations

### Authentication

Kure Monitor supports optional API key authentication (`auth.apiKey` in Helm values):

- When enabled, all `/api/*` endpoints require `Authorization: Bearer <key>`
- WebSocket and SSE connections authenticate via `?token=<key>` query parameter
- Internal agent/scanner traffic is exempt (protected by NetworkPolicy instead)
- Auth status and login endpoints are always public
- The API key is stored as a Kubernetes Secret and injected via environment variable

When auth is disabled (default), all endpoints are open. This is suitable for development or when access is controlled at the network level (e.g., VPN-only clusters).

### Network Isolation

```yaml
NetworkPolicy:
  - Allow Agent → Backend
  - Allow Scanner → Backend
  - Allow Frontend → Backend
  - Allow Backend → PostgreSQL
  - Allow Backend → External (LLM APIs)
  - Deny all other traffic
```

### Container Security

All containers run with:
- Non-root user (UID 1001)
- Read-only root filesystem
- No privilege escalation
- Dropped capabilities

### Secrets Management

- Auth API key stored in Kubernetes Secret (`kure-auth`)
- LLM API keys stored in database (encrypted at rest)
- PostgreSQL password in Kubernetes Secret

## Next Steps

- [[API Reference]] - Detailed API documentation
- [[Configuration]] - Configuration options
- [[Troubleshooting]] - Common issues
