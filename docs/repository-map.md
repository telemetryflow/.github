# Repository Map & Project Statistics

[🏠 Documentation Home](README.md) › Repository Map

> Part of the **[TelemetryFlow Documentation Wiki](README.md)**.

---

## Repository Map

```
TelemetryFlow/
├── telemetryflow-platform/                 # Core platform (NestJS + Vue 3)
│   ├── backend/                            # NestJS API (DDD/CQRS)
│   │   └── src/modules/                    # 25+ business modules
│   ├── frontend/                           # Vue 3 dashboard
│   │   └── src/
│   │       ├── views/                      # 16 feature views
│   │       ├── registry/                   # Component registries (459 entries)
│   │       ├── composables/                # Vue composables
│   │       └── store/                      # Pinia stores
│   └── docker-compose.yml                  # Full-stack Docker setup
│
├── telemetryflow-agent/                    # Infrastructure agent (Go)
│   ├── cmd/                                # Entry points
│   ├── internal/
│   │   ├── collector/                      # Node, K8s, cAdvisor, DB, eBPF collectors
│   │   └── agent/                          # Agent lifecycle
│   ├── deploy/helm/                        # Helm charts
│   └── configs/                            # One-for-all config
│
├── telemetryflow-collector/                # OTLP collector (Go, OCB)
│   ├── components/                         # TFO custom OCB components
│   ├── cmd/                                # Collector entry point
│   └── configs/                            # Pipeline configs
│
├── telemetryflow-operator/                 # K8s Operator for TFO Platform
├── telemetryflow-core/                     # Shared libraries & types
├── telemetryflow-uptime/                   # Synthetic checks / availability
├── telemetryflow-kubernetes/               # Helm charts & K8s manifests
├── telemetryflow-deployment/               # Deployment automation (Docker/K8s/IaC)
├── telemetryflow-hermes/                   # AI agent & event message router
├── telemetryflow-itsm/                     # IT Service Management (ticketing, change, assets)
├── telemetryflow-cyberdefense/             # Threat detection & security analytics
├── telemetryflow-python-sdk/               # Python SDK
├── telemetryflow-go-sdk/                   # Go SDK
├── telemetryflow-viz/                      # Standalone viz dashboard
├── telemetryflow-go-mcp/                   # Go MCP server (Claude AI)
├── telemetryflow-python-mcp/               # Python MCP server (Claude AI)
├── telemetryflow-overview/                 # Documentation hub
└── telemetryflow-product/                  # Product summary (this repo)
```

## Project Statistics

| Metric                        | Count           |
| ----------------------------- | --------------- |
| Backend Modules               | 25+ (DDD/CQRS)  |
| Frontend Component Registry   | 459 entries     |
| API Endpoints                 | 120+            |
| Database Collectors           | 9 databases     |
| 3rd Party Integrations        | 39+             |
| eBPF Metrics                  | 28 kernel-level |
| ClickHouse Materialized Views | 24              |
| Queue Workers                 | 6 (BullMQ)      |
| Ecosystem Repositories        | 20+             |

---

⬅ Prev: **[Quick Start](quick-start.md)**

[🏠 Documentation Home](README.md) · [📑 All Pages](_Sidebar.md)
