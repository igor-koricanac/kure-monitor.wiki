# Release Notes - 2.3.0

**Released:** 2026-04-14

Kure Monitor 2.3.0 contains **two breaking changes** (auth overhaul,
cluster metrics removal), one new LLM provider (GitHub Copilot /
GitHub Models), refreshed model catalogs, and two UI bug fixes. Read the
[Migration Guide](#migration-guide) in full before upgrading.

## Highlights

- **BREAKING:** Auth overhaul - user accounts replace the old single
  `AUTH_API_KEY` / `auth.apiKey` model. Agent / scanner now use a separate
  shared `SERVICE_TOKEN`.
- **BREAKING:** Cluster metrics removed - the Monitoring tab, metrics
  ingestion, and the `metrics-server` requirement are gone.
- **New LLM provider:** GitHub Copilot (GitHub Models), OpenAI-compatible,
  auth via a GitHub fine-grained PAT with the `Models` permission.
- **LLM model refresh:** Latest three models per provider (OpenAI,
  Anthropic, Gemini, Ollama).
- **Bug fixes:** Admin tab now renders for admin users; Log-Aware
  Troubleshoot section now renders above the AI-Generated Solution on
  CrashLoopBackOff / OOMKilled pods.

## What's Changed

### Changed

- **BREAKING: Auth overhaul.** `AUTH_API_KEY` / `auth.apiKey` removed.
  Dashboard now uses user accounts (`read` / `write` / `admin` roles);
  first install forces admin creation; further users are invite-based.
  Service-to-service traffic uses a new `SERVICE_TOKEN`. Helm auto-creates
  both secrets in a `<release>-bootstrap` Secret and preserves them across
  upgrades.
- **LLM provider model refresh.** Current default models:
  - OpenAI: `gpt-5-mini`
  - Anthropic: `claude-sonnet-4-5`
  - Gemini: `gemini-2.5-flash`
  - Ollama: `llama3.2`
  - Groq: unchanged

### Added

- **GitHub Copilot (GitHub Models) LLM provider.** OpenAI-compatible API
  at `https://models.github.ai/inference`, authenticated with a GitHub
  fine-grained Personal Access Token (`Models` permission). Aliases:
  `copilot`, `github`, `github_models`. Default model:
  `openai/gpt-5-mini`.

### Removed

- **BREAKING: Cluster metrics feature.** The Monitoring tab, cluster
  metrics ingestion, pod metrics history, and the `metrics-server`
  dependency have been removed. The agent no longer reports metrics.
  `agent.clusterMetrics` Helm values are silently ignored.

### Fixed

- Admin users can now see the Admin tab again (`AuthContext.js` now
  unwraps `{user: {...}}` from `/api/auth/me` correctly).
- On CrashLoopBackOff / OOMKilled pods the Log-Aware Troubleshoot section
  renders above the AI-Generated Solution (was below).

## Migration Guide

### From 2.2.x

1. **Remove stale auth overrides.** Drop any `--set auth.apiKey=...` flags
   or `auth.apiKey:` entries in your `values.yaml`. They are harmless but
   unused in 2.3+.

2. **Run the upgrade:**

   ```bash
   helm repo update
   helm upgrade kure-monitor kure-monitor/kure \
     --namespace kure-system \
     --version 2.3.0
   ```

3. **Create the initial admin** on first visit to the dashboard. You'll
   be prompted automatically (username + password). Then invite further
   users from the Admin panel > Users with `read`, `write`, or `admin`
   roles.

4. **(Optional) Configure GitHub Copilot** as your LLM provider from the
   Admin panel > AI Config, if you want to try the new provider.

The chart auto-generates `service-token` and `session-secret` in a Secret
named `<release>-bootstrap`. On subsequent `helm upgrade` calls, the
chart reads the existing values back via `lookup`, so tokens and active
user sessions are preserved.

### From raw k8s manifests

See [k8s/bootstrap-secret.yaml](https://github.com/Nan0C0de/kure-monitor/blob/main/k8s/bootstrap-secret.yaml).
Replace the placeholder values with real ones before applying:

```bash
kubectl create secret generic kure-bootstrap \
  --namespace kure-system \
  --from-literal=service-token="$(openssl rand -hex 32)" \
  --from-literal=session-secret="$(openssl rand -hex 32)" \
  --dry-run=client -o yaml | kubectl apply -f -
```

Then bump all image tags in `k8s/*.yaml` to `2.3.0` and re-apply.

### Users who relied on the Monitoring tab

The Monitoring tab surfaced cluster CPU / memory / storage metrics
supplied by `metrics-server`. It is gone. For cluster-level observability
in 2.3+, use a dedicated stack (Prometheus + Grafana, Datadog, etc.).
Kure Monitor continues to focus on failure diagnosis and security
scanning.

## Full Changelog

See the [CHANGELOG.md](https://github.com/Nan0C0de/kure-monitor/blob/main/CHANGELOG.md)
or the [docs/MIGRATING-2.2-TO-2.3.md](https://github.com/Nan0C0de/kure-monitor/blob/main/docs/MIGRATING-2.2-TO-2.3.md)
migration guide in the repo.
