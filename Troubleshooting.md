# Troubleshooting

Common issues and solutions for Kure Monitor.

## Installation Issues

### Pods Not Starting

**Symptom:** Kure Monitor pods stay in `Pending` or `CrashLoopBackOff` state.

**Check pod status:**
```bash
kubectl get pods -n kure-system
kubectl describe pod <pod-name> -n kure-system
```

**Common causes:**

| Issue | Solution |
|-------|----------|
| Insufficient resources | Reduce resource requests in values.yaml |
| Image pull errors | Check image registry access, verify image tags |
| PVC pending | Ensure StorageClass exists and has available capacity |
| RBAC issues | Verify ClusterRole and ClusterRoleBinding are created |

### PostgreSQL Connection Failed

**Symptom:** Backend pod fails with database connection errors.

**Check PostgreSQL:**
```bash
kubectl get pods -n kure-system -l app=postgresql
kubectl logs -n kure-system -l app=postgresql
```

**Solutions:**

1. **Check PostgreSQL is running:**
   ```bash
   kubectl get pods -n kure-system | grep postgres
   ```

2. **Check service exists:**
   ```bash
   kubectl get svc -n kure-system | grep postgres
   ```

3. **Verify credentials:**
   ```bash
   kubectl get secret -n kure-system kure-secrets -o yaml
   ```

4. **Check PVC status:**
   ```bash
   kubectl get pvc -n kure-system
   ```

### Image Pull Errors

**Symptom:** `ImagePullBackOff` or `ErrImagePull` status.

**Solutions:**

1. **Verify image exists:**
   ```bash
   docker pull ghcr.io/nan0c0de/kure-monitor/backend:1.4.1
   ```

2. **Check registry credentials (if private):**
   ```bash
   kubectl create secret docker-registry regcred \
     --docker-server=ghcr.io \
     --docker-username=<username> \
     --docker-password=<token> \
     -n kure-system
   ```

3. **Add imagePullSecrets to values.yaml:**
   ```yaml
   imagePullSecrets:
     - name: regcred
   ```

---

## Authentication Issues

### Dashboard Goes Straight to Main Page (No Login)

**Symptom:** No login page appears when accessing the dashboard.

**Cause:** Authentication is disabled (no `AUTH_API_KEY` configured).

**Solution:**
```bash
# Generate API key and enable auth
openssl rand -base64 32

helm upgrade kure-monitor kure-monitor/kure \
  --set auth.apiKey=YOUR_GENERATED_KEY \
  -n kure-system
```

### 401 Unauthorized on API Calls

**Symptom:** API calls return `401 Unauthorized` after enabling auth.

**Solutions:**

1. **Verify the API key is set correctly:**
   ```bash
   kubectl get secret -n kure-system -l app.kubernetes.io/instance=kure-monitor -o yaml
   ```

2. **Include the Authorization header:**
   ```bash
   curl -H "Authorization: Bearer YOUR_API_KEY" http://localhost:8000/api/pods/failed
   ```

3. **Check backend logs for auth errors:**
   ```bash
   kubectl logs -n kure-system -l app=kure-backend | grep -i auth
   ```

### Agent/Scanner Getting 401 Errors

**Symptom:** Agent or scanner pods show 401 errors in logs.

**Cause:** The ingest endpoints should be exempt from auth. If you see this, ensure you're running the latest backend image with path-based auth exemptions.

**Verify exempt endpoints are working:**
```bash
# This should work WITHOUT an auth header
curl -X POST http://localhost:8000/api/pods/failed -H "Content-Type: application/json" -d '{}'
# Should return 400 (bad request) not 401 (unauthorized)
```

### WebSocket Connection Rejected

**Symptom:** Dashboard shows "Connecting..." and WebSocket connections fail with 4001.

**Solutions:**
1. Ensure you're logged in (the frontend appends the token automatically)
2. Check browser console for WebSocket errors
3. Verify the token is stored in sessionStorage:
   - Open browser DevTools > Application > Session Storage
   - Check for `kure-auth-key`

---

## Dashboard Issues

### Cannot Access Dashboard

**Symptom:** Unable to connect to the web dashboard.

**Check service:**
```bash
kubectl get svc kure-monitor-frontend -n kure-system
```

**Solutions by service type:**

**NodePort:**
```bash
# Get node IP and port
kubectl get nodes -o wide
kubectl get svc kure-monitor-frontend -n kure-system -o jsonpath='{.spec.ports[0].nodePort}'

# Access via http://<node-ip>:<nodeport>
```

**Port Forward (development):**
```bash
kubectl port-forward svc/kure-monitor-frontend 8080:8080 -n kure-system
# Access via http://localhost:8080
```

**LoadBalancer:**
```bash
# Get external IP (may take a few minutes)
kubectl get svc kure-monitor-frontend -n kure-system -w
```

### Dashboard Shows "Connecting..."

**Symptom:** Dashboard stuck on connecting, WebSocket errors.

**Check backend connectivity:**
```bash
# Port forward backend
kubectl port-forward svc/kure-monitor-backend 8000:8000 -n kure-system

# Test API
curl http://localhost:8000/api/config
```

**Check frontend logs:**
```bash
kubectl logs -n kure-system -l app=kure-frontend
```

**Common causes:**
- Backend not ready
- CORS configuration issues
- Network policy blocking traffic

### No Pod Failures Showing

**Symptom:** Dashboard is empty even though there are failing pods.

**Check agent is running:**
```bash
kubectl get pods -n kure-system -l app=kure-agent
kubectl logs -n kure-system -l app=kure-agent
```

**Check agent can reach backend:**
```bash
kubectl exec -n kure-system -l app=kure-agent -- \
  curl -s http://kure-monitor-backend:8000/api/config
```

**Check for exclusions:**
- Go to Admin Panel > Suppressions
- Verify namespace isn't excluded

---

## AI/LLM Issues

### "AI Not Configured" Banner

**Symptom:** Dashboard shows banner prompting to configure AI.

**Solution:**
1. Go to **Admin Panel**
2. Click **AI Configuration**
3. Select provider (OpenAI, Anthropic, or Groq)
4. Enter API key
5. Select model
6. Click **Test Connection**
7. Click **Save Configuration**

### LLM Test Connection Failed

**Symptom:** Test connection returns error.

**Common causes:**

| Error | Solution |
|-------|----------|
| Invalid API key | Verify key is correct and active |
| Rate limited | Wait and retry, or use different key |
| Model not available | Select a different model |
| Network error | Check backend can reach LLM API |

**Check backend can reach external APIs:**
```bash
kubectl exec -n kure-system -l app=kure-backend -- \
  curl -s https://api.openai.com
```

### AI Solutions Not Generating

**Symptom:** Pod failures show "Solution unavailable" or generic text.

**Check LLM status:**
```bash
curl http://localhost:8000/api/admin/llm/status
```

**Check backend logs:**
```bash
kubectl logs -n kure-system -l app=kure-backend | grep -i llm
```

**Fallback behavior:**
- If LLM fails, system uses rule-based solutions
- Rule-based solutions are generic but functional

---

## Metrics Issues

### No Cluster Metrics

**Symptom:** Cluster Metrics tab shows "No metrics available".

**Check metrics-server is installed:**
```bash
kubectl get pods -n kube-system | grep metrics-server
kubectl top nodes
kubectl top pods -A
```

**Install metrics-server:**
```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

**For Minikube:**
```bash
minikube addons enable metrics-server
```

**For Kind (insecure TLS):**
```bash
kubectl patch deployment metrics-server -n kube-system --type='json' \
  -p='[{"op": "add", "path": "/spec/template/spec/containers/0/args/-", "value": "--kubelet-insecure-tls"}]'
```

### Metrics Not Updating

**Symptom:** Metrics are stale or not refreshing.

**Check agent metrics collection:**
```bash
kubectl logs -n kure-system -l app=kure-agent | grep -i metric
```

**Verify metrics endpoint:**
```bash
curl http://localhost:8000/api/metrics/cluster
```

---

## Security Scanner Issues

### No Security Findings

**Symptom:** Security tab is empty.

**Check scanner is running:**
```bash
kubectl get pods -n kure-system -l app=kure-security-scanner
kubectl logs -n kure-system -l app=kure-security-scanner
```

**Check excluded namespaces:**
- Go to Admin Panel > Suppressions
- Ensure target namespaces aren't excluded

### Too Many Security Findings

**Symptom:** Overwhelmed with findings from system namespaces.

**Solution:** Exclude system namespaces:
1. Go to **Admin Panel** > **Suppressions**
2. Add:
   - `kube-system`
   - `kube-public`
   - `kube-node-lease`
   - `kure-system` (optional)

---

## Mirror Pod Issues

### "Test Fix" Button Not Appearing

**Symptom:** The "Test Fix" button is missing from pod details.

**Causes:**
- You are logged in as a viewer (requires admin role)
- The pod failure has no AI solution yet

### Mirror Pod Fails to Deploy

**Symptom:** Error when deploying a mirror pod.

**Common causes:**

| Issue | Solution |
|-------|----------|
| RBAC permissions missing | Ensure backend ClusterRole includes `create` and `delete` verbs for pods |
| Namespace quota exceeded | Check resource quotas in the target namespace |
| Image pull errors | Mirror pod uses the same image as the original -- ensure it's accessible |

**Check backend RBAC:**
```bash
kubectl get clusterrole -l app.kubernetes.io/component=backend -o yaml | grep -A5 "resources.*pods"
```

**Check backend logs:**
```bash
kubectl logs -n kure-system -l app.kubernetes.io/component=backend | grep -i mirror
```

### Mirror Pod Stuck in Pending

**Symptom:** Mirror pod stays in Pending state.

**Solutions:**
1. Check node resources -- the mirror pod inherits resource requests from the original
2. Check if the original pod had node selectors or affinity rules that can't be satisfied
3. Review events: `kubectl describe pod <mirror-pod-name> -n <namespace>`

### Mirror Pod Not Auto-Deleting

**Symptom:** Mirror pods remain after TTL expires.

**Solutions:**
1. Check backend is running (cleanup runs as a background task in the backend)
2. Check backend logs for cleanup errors
3. Manually delete: `kubectl delete pod <mirror-pod-name> -n <namespace>`
4. Verify TTL setting in Admin Panel > Settings

---

## Performance Issues

### High Memory Usage

**Symptom:** Pods being OOMKilled or high memory consumption.

**Increase limits:**
```yaml
# values.yaml
backend:
  resources:
    limits:
      memory: 2Gi

agent:
  resources:
    limits:
      memory: 1Gi
```

### Slow Dashboard

**Symptom:** Dashboard is sluggish or unresponsive.

**Solutions:**
1. Reduce number of displayed items
2. Filter by namespace
3. Dismiss resolved failures
4. Check browser console for errors

### Agent Using Too Much CPU

**Symptom:** High CPU usage from agent pods.

**Adjust polling interval:**
```yaml
# values.yaml (if supported)
agent:
  checkInterval: 30  # Increase from default
```

---

## Network Issues

### Network Policies Blocking Traffic

**Symptom:** Components can't communicate.

**Check network policies:**
```bash
kubectl get networkpolicies -n kure-system
```

**Temporarily disable for debugging:**
```bash
kubectl delete networkpolicy -n kure-system --all
```

### DNS Resolution Failures

**Symptom:** Service discovery not working.

**Test DNS:**
```bash
kubectl exec -n kure-system -l app=kure-agent -- \
  nslookup kure-monitor-backend.kure-system.svc.cluster.local
```

---

## Upgrade Issues

### Database Migration Failed

**Symptom:** Backend fails after upgrade with schema errors.

**Check migration logs:**
```bash
kubectl logs -n kure-system -l app=kure-backend | grep -i migration
```

**Manual migration (if needed):**
```bash
kubectl exec -n kure-system -l app=postgresql -- \
  psql -U kure -d kure -c "SELECT version FROM schema_migrations;"
```

### Helm Upgrade Fails

**Symptom:** `helm upgrade` returns errors.

**Common solutions:**

1. **Check release status:**
   ```bash
   helm list -n kure-system
   helm history kure-monitor -n kure-system
   ```

2. **Rollback if needed:**
   ```bash
   helm rollback kure-monitor <revision> -n kure-system
   ```

3. **Force upgrade:**
   ```bash
   helm upgrade kure-monitor kure-monitor/kure -n kure-system --force
   ```

---

## Logging and Debugging

### Enable Debug Logging

**Backend:**
```bash
kubectl set env deployment/kure-monitor-backend -n kure-system LOG_LEVEL=DEBUG
```

**Agent:**
```bash
kubectl set env daemonset/kure-monitor-agent -n kure-system KURE_LOG_LEVEL=DEBUG
```

### View All Logs

```bash
# All components
kubectl logs -n kure-system -l app.kubernetes.io/instance=kure-monitor --all-containers

# Specific component
kubectl logs -n kure-system -l app=kure-backend -f
kubectl logs -n kure-system -l app=kure-agent -f
kubectl logs -n kure-system -l app=kure-frontend -f
kubectl logs -n kure-system -l app=kure-security-scanner -f
```

### Export Diagnostics

```bash
# Create diagnostics bundle
kubectl get all -n kure-system -o yaml > kure-diagnostics.yaml
kubectl logs -n kure-system -l app=kure-backend --all-containers >> kure-diagnostics.yaml
kubectl logs -n kure-system -l app=kure-agent --all-containers >> kure-diagnostics.yaml
kubectl describe pods -n kure-system >> kure-diagnostics.yaml
```

---

## Getting Help

If you're still experiencing issues, check the [[Troubleshooting]] guide or review the documentation.

## Next Steps

- [[Installation]] - Installation guide
- [[Configuration]] - Configuration options
- [[Features]] - Feature documentation
