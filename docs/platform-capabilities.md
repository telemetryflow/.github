# Platform Capabilities

[🏠 Documentation Home](README.md) › Platform Capabilities

> Part of the **[TelemetryFlow Documentation Wiki](README.md)**.

---

## Backend Modules (DDD/CQRS Architecture)

The platform backend follows **Domain-Driven Design** with strict layer separation — Domain, Application, Infrastructure, and Presentation:

```mermaid
graph LR
    subgraph Core["Core Modules"]
        AUTH["Auth"]
        IAM["IAM"]
        TEN["Tenancy"]
        CACHE["Cache"]
    end

    subgraph Telemetry["Telemetry Modules"]
        MET["Metrics"]
        LOGS["Logs"]
        TRC["Traces"]
        EXM["Exemplars"]
        COR["Correlations"]
    end

    subgraph Monitoring["Monitoring Modules"]
        AGT["Agent"]
        K8S["Kubernetes"]
        VM_M["VM"]
        UPT["Uptime"]
        STP["Status Page"]
        SVM["Service Map"]
        NWM["Network Map"]
        DBM["DB Monitoring"]
    end

    subgraph Platform["Platform Modules"]
        DSH["Dashboard"]
        ALR["Alerting"]
        RET["Retention"]
        SUB["Subscription"]
        APK["API Keys"]
        NOT["Notification"]
        SSO["SSO"]
        AUD["Audit"]
    end

    subgraph Intelligence["Intelligence"]
        AI["AI Intelligence"]
        LLM["LLM"]
        QRY["Query (TFQL)"]
        DM["Data Masking"]
    end

    subgraph Reporting["Reporting"]
        RPT["Reporting"]
    end

    style Core fill:#e8f5e9,stroke:#2e7d32,color:#000
    style Telemetry fill:#e3f2fd,stroke:#1565c0,color:#000
    style Monitoring fill:#fff3e0,stroke:#e65100,color:#000
    style Platform fill:#fce4ec,stroke:#880e4f,color:#000
    style Intelligence fill:#f3e5f5,stroke:#6a1b9a,color:#000
    style Reporting fill:#e0f7fa,stroke:#00695c,color:#000
```

## Monitoring Modules (25+ Backend Modules)

| Category         | Modules                                                                             |
| ---------------- | ----------------------------------------------------------------------------------- |
| **Core**         | Auth, IAM, Tenancy, Cache                                                           |
| **Telemetry**    | Metrics, Logs, Traces, Exemplars, Correlations                                      |
| **Monitoring**   | Agent, Kubernetes, VM, Uptime, Status Page, Service Map, Network Map, DB Monitoring |
| **APM / Errors** | **Error Tracking (TFO-Sentry)** — Sentry-compatible ingest gateway (DSN-auth, gated off by default), JS source-map symbolication, HMAC-verified Sentry webhook with trace-id correlation; **Deployment Tracking** (groundwork) |
| **Platform**     | Dashboard, Alerting, Retention, Subscription, API Keys, Notification, SSO, Audit    |
| **Intelligence** | AI Intelligence, LLM, Query (TFQL), Data Masking                                    |
| **Reporting**    | Reporting                                                                           |

## DDD Module Layer Structure

Each module follows the same internal architecture:

```mermaid
graph TB
    subgraph Module["Module (e.g., Kubernetes)"]
        PRE["Presentation Layer<br/>Controllers, DTOs, Guards"]
        APP["Application Layer<br/>Commands, Queries, Handlers"]
        DOM["Domain Layer<br/>Aggregates, Entities,<br/>Value Objects, Events,<br/>Repository Interfaces"]
        INF["Infrastructure Layer<br/>TypeORM Repos,<br/>Persistence, Messaging"]
    end

    PRE --> APP
    APP --> DOM
    INF -.->|"implements"| DOM

    style PRE fill:#e3f2fd,stroke:#1565c0,color:#000
    style APP fill:#e8f5e9,stroke:#2e7d32,color:#000
    style DOM fill:#fff3e0,stroke:#e65100,color:#000
    style INF fill:#f3e5f5,stroke:#6a1b9a,color:#000
```

> The frontend counterpart — graph/stat-panel/datatable registries that render these modules — is documented in **[Component Registry System](component-registry.md)**.

---

⬅ Prev: **[High-Level Architecture](architecture.md)** · ➡ Next: **[Telemetry Signals](telemetry-signals.md)**

[🏠 Documentation Home](README.md) · [📑 All Pages](_Sidebar.md)
