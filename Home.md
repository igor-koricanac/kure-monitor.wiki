# Kure Monitor

**Real-time Kubernetes monitoring with AI-powered diagnostics**

Kure Monitor is a comprehensive Kubernetes health monitoring system that detects pod failures in real-time and provides AI-generated solutions for quick troubleshooting. Built with a modern microservices architecture, it continuously watches your cluster and delivers actionable insights through an intuitive web dashboard.

![Dashboard Preview](https://raw.githubusercontent.com/Nan0C0de/kure-monitor/main/docs/images/dashboard-preview.png)

## Key Features

| Feature | Description |
|---------|-------------|
| **Topology Diagram** | Interactive Kubernetes graph (per-namespace and per-workload), click nodes for manifests, click edges to focus paths |
| **Pod Failure Detection** | Real-time monitoring across all namespaces |
| **AI-Powered Solutions** | Contextual troubleshooting with OpenAI, Anthropic, Groq, Google Gemini, GitHub Copilot (GitHub Models), or Ollama |
| **Mirror Pod Testing** | Deploy temporary copies of failing pods with AI-generated fixes to test before committing |
| **AI Security Fixes** | LLM-generated remediation for security findings |
| **Security Scanning** | Detect misconfigurations with trusted registry support |
| **Export Findings** | Export to CSV, JSON, and PDF formats |
| **Prometheus Metrics** | Native `/metrics` endpoint with ServiceMonitor support |
| **Pod Lifecycle** | Track pods through investigating, resolved, and ignored states |
| **Authentication** | User accounts with read/write/admin roles, HttpOnly session cookies, and rate-limited login |
| **Notifications** | Slack and Microsoft Teams integration |
| **Dark Theme** | Full dark mode support across all components |

## Quick Start

```bash
# Add Helm repository
helm repo add kure-monitor https://nan0c0de.github.io/kure-monitor/
helm repo update

# Install
helm install kure-monitor kure-monitor/kure \
  --namespace kure-system \
  --create-namespace

# Access dashboard
kubectl port-forward svc/kure-monitor-frontend 8080:8080 -n kure-system
```

Open http://localhost:8080 and configure your LLM provider in the Admin panel.

## Documentation

- [[Installation]] - Complete installation guide
- [[Configuration]] - Configuration options and customization
- [[Features]] - Detailed feature documentation
- [[Architecture]] - System design and components
- [[API Reference]] - REST API documentation
- [[Troubleshooting]] - Common issues and solutions

## Release Notes

- [[Release-Notes-2.3.2]] - Diagram tab and expanded backend RBAC (operator action required)
- [[Release-Notes-2.3]] - What's new in 2.3.0 and migration guide from 2.2.x

## Requirements

- Kubernetes 1.20+
- Helm 3.0+

## License

Apache License 2.0. See [LICENSE](https://github.com/Nan0C0de/kure-monitor/blob/main/LICENSE) for details.
