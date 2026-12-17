<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-light.svg">
    <img src="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-light.svg" alt="TelemetryFlow Logo" width="80%">
  </picture>

  <h3>AI-Powered Observability & Incident Response Management (IRM) Platform</h3>

  <p><strong>Enterprise-Grade Observability for Modern Cloud Infrastructure</strong></p>

  <p>
    <strong>100% OpenTelemetry Compliant</strong> &bull;
    Built with <strong>DDD/CQRS</strong> &bull;
    Production-Ready &bull;
    Apache 2.0 Licensed
  </p>

[![TFO-Platform](https://img.shields.io/badge/TFO--Platform-v2.6.0-orange.svg)](#)
[![TFO-Agent](https://img.shields.io/badge/TFO--Agent-v1.3.8-00ADD8.svg)](#)
[![TFO-Agent Flare](https://img.shields.io/badge/TFO--Agent%20Flare-v1.3.8-00ACC1.svg)](#)
[![TFO-Collector](https://img.shields.io/badge/TFO--Collector-v1.4.0-1565C0.svg)](#)
[![OTel Collector](https://img.shields.io/badge/OTel%20Collector-0.165-425CC7?logo=opentelemetry)](https://opentelemetry.io/)
[![License](https://img.shields.io/badge/license-Apache--2.0-green.svg)](#)
[![NestJS](https://img.shields.io/badge/NestJS-11.x-E0234E?logo=nestjs)](https://nestjs.com/)
[![Vue](https://img.shields.io/badge/Vue-3.x-4FC08D?logo=vue.js)](https://vuejs.org/)
[![Go](https://img.shields.io/badge/Go-1.26+-00ADD8?logo=go)](https://golang.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript)](https://www.typescriptlang.org/)
[![ClickHouse](https://img.shields.io/badge/ClickHouse-23+-FFCC00?logo=clickhouse)](https://clickhouse.com/)
[![OpenTelemetry](https://img.shields.io/badge/OTLP-100%25%20Compliant-success?logo=opentelemetry)](https://opentelemetry.io/)
[![DDD](https://img.shields.io/badge/Architecture-DDD%2FCQRS-blueviolet)](#)

</div>

---

## What is TelemetryFlow?

**TelemetryFlow** is an **enterprise-grade, open-source observability and incident response platform** that provides unified telemetry collection, storage, analysis, and visualization. It is **100% OpenTelemetry Protocol (OTLP) compliant** and built with a **Domain-Driven Design (DDD/CQRS)** architecture for production-scale deployments.

> 📖 **Full technical documentation** lives in the **[TelemetryFlow Documentation Wiki](https://github.com/telemetryflow/.github/blob/main/docs/README.md)** — start with the **[Overview](https://github.com/telemetryflow/.github/blob/main/docs/overview.md)**. The sections below are a high-level tour of the ecosystem.

## TelemetryFlow Ecosystem

TelemetryFlow is a modular ecosystem of specialized repositories, each purpose-built for a specific observability function — from data collection and storage to visualization, AI integration, deployment automation, incident response, and security defense.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-ecosystem-mindmap-dark.svg">
    <img src="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-ecosystem-mindmap-light.svg" alt="TelemetryFlow Ecosystem Mindmap" width="90%">
  </picture>
</div>

```mermaid
mindmap
  root((TelemetryFlow<br/>Ecosystem))
    Platform Core
      TelemetryFlow Platform
      TelemetryFlow Core
      TelemetryFlow Viz
    Collection
      TelemetryFlow Agent
      TelemetryFlow Collector
    SDKs
      Go SDK
      Python SDK
      Other SDK
    AI Layer
      Go MCP
      Python MCP
    Infrastructure
      TelemetryFlow Deployment
      TelemetryFlow Kubernetes
      TelemetryFlow Operator
      Ansible
      Terraform
    Incident & Security
      TelemetryFlow IRM
      TelemetryFlow CyberDefense
    Availability
      TelemetryFlow Uptime
      TelemetryFlow Status Page
    ITSM
      TelemetryFlow ITSM
    AI Automation
      TelemetryFlow Hermes
```

### Ecosystem Map

```mermaid
graph TB
    subgraph SDKs["Language SDKs"]
        PYSDK["Python SDK<br/>telemetryflow-python-sdk"]
        GOSDK["Go SDK<br/>telemetryflow-go-sdk"]
    end

    subgraph Collection["Data Collection"]
        AGENT["TFO Agent<br/>telemetryflow-agent<br/>Replaces: Prometheus, KSM,<br/>node-exporter, FluentBit"]
        COLLECTOR["TFO Collector<br/>telemetryflow-collector<br/>OCB Native, v1/v2 endpoints"]
    end

    subgraph Platform["Platform Core"]
        MONO["Platform Monolith<br/>telemetryflow-platform<br/>NestJS + Vue 3"]
        VIZ["TFO-Viz<br/>telemetryflow-viz<br/>Standalone Dashboard"]
    end

    subgraph AI["AI Layer"]
        GOMCP["Go MCP Server<br/>telemetryflow-go-mcp"]
        PYMCP["Python MCP Server<br/>telemetryflow-python-mcp"]
    end

    subgraph Ops["Operations & Infra"]
        DEPLOY["Deployment<br/>telemetryflow-deployment<br/>Docker / K8s / Helm"]
        K8S["Kubernetes<br/>telemetryflow-kubernetes<br/>Helm Charts & Manifests"]
        OPERATOR["Operator<br/>telemetryflow-operator<br/>K8s Operator for TFO"]
        CORE["Core<br/>telemetryflow-core<br/>Shared Libraries"]
    end

    subgraph Security["Security & Incident Response"]
        IRM["IRM<br/>telemetryflow-irm<br/>Incident Response Management"]
        CYBER["CyberDefense<br/>telemetryflow-cyberdefense<br/>Threat Detection"]
    end

    subgraph Avail["Availability"]
        UPTIME["Uptime<br/>telemetryflow-uptime<br/>Synthetic Checks"]
        STPAGE["Status Page<br/>telemetryflow-status-page<br/>Public Status"]
    end

    subgraph AIAuto["AI Automation"]
        HERMES["Hermes<br/>telemetryflow-hermes<br/>AI Agent & Event Router"]
    end

    subgraph ITSMG["ITSM"]
        ITSM["ITSM<br/>telemetryflow-itsm<br/>IT Service Management"]
    end

    subgraph Docs["Documentation"]
        OVERVIEW["Overview Docs<br/>telemetryflow-overview"]
        PRODUCT["Product Docs<br/>telemetryflow-product"]
    end

    SDKs -->|"OTLP"| Collection
    Collection -->|"OTLP v1/v2"| Platform
    Collection -->|"OTLP"| VIZ
    Platform -->|"MCP"| AI
    Platform -->|"Deploys via"| Ops
    Platform -->|"Manages incidents"| IRM
    Platform <-->|"Events"| HERMES
    Ops --> Security
    Security --> Avail
    Docs -.->|"Reference"| Platform

    style SDKs fill:#e8f5e9,stroke:#2e7d32,color:#000
    style Collection fill:#e3f2fd,stroke:#1565c0,color:#000
    style Platform fill:#fff3e0,stroke:#e65100,color:#000
    style AI fill:#f3e5f5,stroke:#6a1b9a,color:#000
    style Ops fill:#e0f7fa,stroke:#00695c,color:#000
    style Security fill:#ffebee,stroke:#c62828,color:#000
    style Avail fill:#e0f2f1,stroke:#0d9488,color:#000
    style Docs fill:#f5f5f5,stroke:#616161,color:#000
```

### Product Icons

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/telemetryflow/telemetryflow-platform">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-platform-dark.svg">
          <img src="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-platform-light.svg" alt="TelemetryFlow Platform" width="100%">
        </picture>
      </a>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/telemetryflow/telemetryflow-viz">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-viz-dark.svg">
          <img src="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-viz-light.svg" alt="TelemetryFlow Viz" width="100%">
        </picture>
      </a>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/telemetryflow/telemetryflow-core">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-core-dark.svg">
          <img src="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-core-light.svg" alt="TelemetryFlow Core" width="100%">
        </picture>
      </a>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/telemetryflow/telemetryflow-agent">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-agent-dark.svg">
          <img src="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-agent-light.svg" alt="TelemetryFlow Agent" width="100%">
        </picture>
      </a>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/telemetryflow/telemetryflow-collector">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-collector-dark.svg">
          <img src="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-collector-light.svg" alt="TelemetryFlow Collector" width="100%">
        </picture>
      </a>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/telemetryflow/telemetryflow-go-sdk">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-sdk-dark.svg">
          <img src="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-sdk-light.svg" alt="TelemetryFlow SDK" width="100%">
        </picture>
      </a>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/telemetryflow/telemetryflow-go-mcp">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-mcp-dark.svg">
          <img src="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-mcp-light.svg" alt="TelemetryFlow MCP" width="100%">
        </picture>
      </a>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/telemetryflow/telemetryflow-uptime">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-uptime-dark.svg">
          <img src="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-uptime-light.svg" alt="TelemetryFlow Uptime" width="100%">
        </picture>
      </a>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/telemetryflow/telemetryflow-kubernetes">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-k8s-dark.svg">
          <img src="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-k8s-light.svg" alt="TelemetryFlow Kubernetes" width="100%">
        </picture>
      </a>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/telemetryflow/telemetryflow-deployment">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-deployment-dark.svg">
          <img src="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-deployment-light.svg" alt="TelemetryFlow Deployment" width="100%">
        </picture>
      </a>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/telemetryflow/telemetryflow-hermes">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-hermes-dark.svg">
          <img src="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-hermes-light.svg" alt="TelemetryFlow Hermes" width="100%">
        </picture>
      </a>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/telemetryflow/telemetryflow-cyberdefense">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-cyberdefense-dark.svg">
          <img src="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-cyberdefense-light.svg" alt="TelemetryFlow CyberDefense" width="100%">
        </picture>
      </a>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/telemetryflow/telemetryflow-irm">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-irm-dark.svg">
          <img src="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-irm-light.svg" alt="TelemetryFlow IRM" width="100%">
        </picture>
      </a>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/telemetryflow/telemetryflow-operator">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-operator-dark.svg">
          <img src="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-operator-light.svg" alt="TelemetryFlow Operator" width="100%">
        </picture>
      </a>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/telemetryflow/telemetryflow-itsm">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-itsm-dark.svg">
          <img src="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-itsm-light.svg" alt="TelemetryFlow ITSM" width="100%">
        </picture>
      </a>
    </td>
  </tr>
</table>

### Ecosystem Components

| Repository                        | Language                    | Description                                                                  |
| --------------------------------- | --------------------------- | ---------------------------------------------------------------------------- |
| **telemetryflow-platform**        | TypeScript (NestJS + Vue 3) | Core platform — backend API, frontend dashboard, dual database               |
| **telemetryflow-agent**           | Go 1.26                     | Infrastructure agent — replaces Prometheus, KSM, node-exporter, FluentBit    |
| **telemetryflow-collector**       | Go 1.26                     | OCB-native OTLP collector with TFO custom components                         |
| **telemetryflow-python-sdk**      | Python 3.12+                | Python SDK for instrumenting applications                                    |
| **telemetryflow-go-sdk**          | Go 1.26+                    | Go SDK for instrumenting applications                                        |
| **telemetryflow-viz**             | TypeScript (Vue 3)          | Standalone observability visualization dashboard                             |
| **telemetryflow-go-mcp**          | Go                          | Go MCP server for Claude AI integration                                      |
| **telemetryflow-python-mcp**      | Python                      | Python MCP server for Claude AI integration                                  |
| **telemetryflow-core**            | Go / TypeScript             | Shared libraries, types, and utilities used across the ecosystem            |
| **telemetryflow-operator**        | Go (controller-runtime)     | Kubernetes Operator for managing TFO Platform lifecycle (CRDs, reconcile)    |
| **telemetryflow-uptime**          | TypeScript (Vue 3)          | Synthetic checks and external endpoint availability monitoring              |
| **telemetryflow-kubernetes**      | YAML / Helm                 | Kubernetes Helm charts and manifests for deploying the full stack            |
| **telemetryflow-deployment**      | Docker / Terraform / Ansible| Deployment automation — Docker Compose, K8s, infrastructure-as-code          |
| **telemetryflow-hermes**          | Go                          | Event & alert message router — fan-out telemetry events to downstream channels |
| **telemetryflow-irm**             | TypeScript (NestJS + Vue 3) | Incident Response Management — on-call, runbooks, postmortems, escalation    |
| **telemetryflow-itsm**            | TypeScript (NestJS + Vue 3) | IT Service Management — ticketing, change, problem, asset, service catalog   |
| **telemetryflow-cyberdefense**    | Go / TypeScript             | Threat detection and security analytics layered on telemetry signals        |
| **telemetryflow-overview**        | Markdown                    | Comprehensive platform documentation                                         |
| **telemetryflow-product**         | Markdown                    | Product summary and features documentation                                   |

---

## 📚 Documentation

Full technical documentation lives in the **[TelemetryFlow Documentation Wiki](https://github.com/telemetryflow/.github/blob/main/docs/README.md)**. Highlights:

| Guide | Guide | Guide |
| --- | --- | --- |
| [Overview](https://github.com/telemetryflow/.github/blob/main/docs/overview.md) | [High-Level Architecture](https://github.com/telemetryflow/.github/blob/main/docs/architecture.md) | [Platform Capabilities](https://github.com/telemetryflow/.github/blob/main/docs/platform-capabilities.md) |
| [Telemetry Signals](https://github.com/telemetryflow/.github/blob/main/docs/telemetry-signals.md) | [Infrastructure Monitoring](https://github.com/telemetryflow/.github/blob/main/docs/infrastructure-monitoring.md) | [Database Monitoring](https://github.com/telemetryflow/.github/blob/main/docs/database-monitoring.md) |
| [Enterprise Features](https://github.com/telemetryflow/.github/blob/main/docs/enterprise-features.md) | [AI Intelligence](https://github.com/telemetryflow/.github/blob/main/docs/ai-intelligence.md) | [Technology Stack](https://github.com/telemetryflow/.github/blob/main/docs/technology-stack.md) |
| [Data Architecture](https://github.com/telemetryflow/.github/blob/main/docs/data-architecture.md) | [Component Registry](https://github.com/telemetryflow/.github/blob/main/docs/component-registry.md) | [Deployment](https://github.com/telemetryflow/.github/blob/main/docs/deployment.md) |
| [TelemetryFlow Hermes](https://github.com/telemetryflow/.github/blob/main/docs/hermes.md) | [Quick Start](https://github.com/telemetryflow/.github/blob/main/docs/quick-start.md) | [Repository Map](https://github.com/telemetryflow/.github/blob/main/docs/repository-map.md) |

---

## Contributing

We welcome contributions! Please see the individual repository CONTRIBUTING.md files for guidelines.

- **License**: Apache 2.0
- **Built by**: [Telemetri Data Indonesia](https://telemetridata.id)
- **Website**: [telemetryflow.id](https://telemetryflow.id)
- **Docs**: [docs.telemetryflow.id](https://docs.telemetryflow.id)

---

<div align="center">

**Built with ❤️ by [Telemetri Data Indonesia](https://github.com/telemetryflow)**

**Version**: 2.6.0 | **Status**: Production Ready | **License**: Apache 2.0

---

⭐ **Star this repository** if you find it useful!

🐛 **Report bugs** via [GitHub Issues](https://github.com/telemetryflow/telemetryflow-platform/issues)

💡 **Share ideas** via [GitHub Discussions](https://github.com/telemetryflow/telemetryflow-platform/discussions)

</div>
