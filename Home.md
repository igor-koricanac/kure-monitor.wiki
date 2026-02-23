# Kure Monitor

**Real-time Kubernetes monitoring with AI-powered diagnostics**

Kure Monitor is a comprehensive Kubernetes health monitoring system that detects pod failures in real-time and provides AI-generated solutions for quick troubleshooting. Built with a modern microservices architecture, it continuously watches your cluster and delivers actionable insights through an intuitive web dashboard.

![Dashboard Preview](https://raw.githubusercontent.com/Nan0C0de/kure-monitor/main/docs/images/dashboard-preview.png)

## Key Features

| Feature | Description |
|---------|-------------|
| **Pod Failure Detection** | Real-time monitoring across all namespaces |
| **AI-Powered Solutions** | Contextual troubleshooting with OpenAI, Anthropic, Groq, or Google Gemini |
| **AI Security Fixes** | LLM-generated remediation for security findings |
| **Cluster Metrics** | Live CPU, memory, and storage dashboards |
| **Security Scanning** | Detect misconfigurations with trusted registry support |
| **Export Findings** | Export to CSV, JSON, and PDF formats |
| **Prometheus Metrics** | Native `/metrics` endpoint with ServiceMonitor support |
| **Pod Lifecycle** | Track pods through investigating, resolved, and ignored states |
| **Authentication** | Optional API key auth for dashboard and API access |
| **Notifications** | Slack and Microsoft Teams integration |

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

## Requirements

- Kubernetes 1.20+
- Helm 3.0+
- (Optional) metrics-server for CPU/memory metrics

## Support

- **Issues**: [GitHub Issues](https://github.com/Nan0C0de/kure-monitor/issues)
- **Discussions**: [GitHub Discussions](https://github.com/Nan0C0de/kure-monitor/discussions)

## License

Apache License 2.0. See [LICENSE](https://github.com/Nan0C0de/kure-monitor/blob/main/LICENSE) for details.
