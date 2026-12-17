<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-light.svg">
    <img src="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-light.svg" alt="TelemetryFlow Logo" width="70%">
  </picture>

  <h3>TelemetryFlow — Documentation Wiki</h3>

[![TFO-Platform](https://img.shields.io/badge/TFO--Platform-v2.6.0-orange.svg)](#)
[![TFO-Agent](https://img.shields.io/badge/TFO--Agent-v1.3.8-00ADD8.svg)](#)
[![TFO-Agent Flare](https://img.shields.io/badge/TFO--Agent%20Flare-v1.3.8-00ACC1.svg)](#)
[![TFO-Collector](https://img.shields.io/badge/TFO--Collector-v1.4.0-1565C0.svg)](#)
[![OTel Collector](https://img.shields.io/badge/OTel%20Collector-0.165-425CC7?logo=opentelemetry)](https://opentelemetry.io/)

</div>

---

Welcome to the **TelemetryFlow** documentation wiki. This is the technical reference
for the platform ecosystem — architecture, telemetry signals, monitoring, enterprise
features, AI intelligence, the technology stack, and deployment.

> Looking for the ecosystem overview, product icons and repository links? See the
> **[organization profile](https://github.com/telemetryflow)** / the repo
> **[README](../README.md)**.

## Documentation Map

```mermaid
flowchart LR
    HOME["📖 Docs Home"] --> OV["Overview"]
    HOME --> ARCH["Architecture"]
    HOME --> CAP["Platform Capabilities"]
    HOME --> SIG["Telemetry Signals"]
    HOME --> INFRA["Infrastructure Monitoring"]
    HOME --> DBM["Database Monitoring"]
    HOME --> ENT["Enterprise Features"]
    HOME --> AI["AI Intelligence"]
    HOME --> TECH["Technology Stack"]
    HOME --> DATA["Data Architecture"]
    HOME --> REG["Component Registry"]
    HOME --> DEP["Deployment"]
    HOME --> HER["Hermes"]
    HOME --> QS["Quick Start"]
    HOME --> MAP["Repository Map"]

    style HOME fill:#fff3e0,stroke:#e65100,color:#000
```

## Pages

| # | Page | What's inside |
|---|------|----------------|
| 1 | **[Overview](overview.md)** | What TelemetryFlow is, the problems it solves, why choose it |
| 2 | **[High-Level Architecture](architecture.md)** | End-to-end flow: sources → SDKs → collection → ingestion → storage → presentation |
| 3 | **[Platform Capabilities](platform-capabilities.md)** | Backend DDD/CQRS modules, the 25+ module map, layer structure |
| 4 | **[Telemetry Signals](telemetry-signals.md)** | Unified OTLP ingestion; metrics, logs, traces, correlations & exemplars |
| 5 | **[Infrastructure Monitoring](infrastructure-monitoring.md)** | TFO Agent v1.3.8 (+ Flare), TFO Collector v1.4.0, K8s, VM, uptime, eBPF, integrations |
| 6 | **[Database Monitoring](database-monitoring.md)** | 9 database collectors and Query Analytics (QAN) |
| 7 | **[Enterprise Features](enterprise-features.md)** | Multi-tenancy, 5-tier RBAC, alerting, dashboards, reporting, retention |
| 8 | **[AI Intelligence](ai-intelligence.md)** | MCP servers, LLM module, the TFQL query engine |
| 9 | **[Technology Stack](technology-stack.md)** | Frontend, backend, databases, agent/collector, infra |
| 10 | **[Data Architecture](data-architecture.md)** | Dual-database design, ClickHouse rollups, queues, cache strategy |
| 11 | **[Component Registry System](component-registry.md)** | 459 frontend registry entries, composables, chart types |
| 12 | **[Deployment](deployment.md)** | Docker Compose profiles, infrastructure services, Kubernetes |
| 13 | **[TelemetryFlow Hermes](hermes.md)** | Event & alert message router (fan-out to channels) |
| 14 | **[Quick Start](quick-start.md)** | Prerequisites, local dev, access points, SDK instrumentation |
| 15 | **[Repository Map](repository-map.md)** | Monorepo layout and project statistics |

## Component Versions

| Component | Version |
| --------- | ------- |
| TFO-Platform | **v2.6.0** |
| TFO-Agent + TFO-Agent Flare | **v1.3.8** (OTEL SDK v1.48.0) |
| TFO-Collector | **v1.4.0** (OTel Collector 0.165 · core v1.71.0 · contrib v0.165.1) |

---

<div align="center">

**Built with ❤️ by [Telemetri Data Indonesia](https://github.com/telemetryflow)** ·
[telemetryflow.id](https://telemetryflow.id) · Apache-2.0

</div>
