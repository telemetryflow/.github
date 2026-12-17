# Data Architecture

[🏠 Documentation Home](README.md) › Data Architecture

> Part of the **[TelemetryFlow Documentation Wiki](README.md)**.

---

## Dual Database Design

```mermaid
graph TB
    subgraph Write["Write Path"]
        CMD["Commands<br/>(CQRS Writes)"]
        OTLP["OTLP Ingestion"]
    end

    subgraph Read["Read Path"]
        QRY["Queries<br/>(CQRS Reads)"]
        TFQL["TFQL Engine"]
    end

    subgraph PG_Layer["PostgreSQL Layer"]
        IAM["IAM Data<br/>Users, Roles, Permissions"]
        CONFIG["Configuration<br/>Dashboards, Alerts, Retention"]
        STATE["App State<br/>Subscriptions, API Keys, Tenants"]
    end

    subgraph CH_Layer["ClickHouse Layer"]
        METS["Metrics<br/>10 base tables, 24 MVs"]
        LOGS_CH["Logs<br/>Structured + Full-text"]
        TRACES["Traces<br/>Spans + Services"]
        AUDIT["Audit Logs<br/>Immutable Trail"]
        K8S_DATA["K8s Monitoring<br/>Node/Pod/Container Metrics"]
    end

    CMD --> PG_Layer
    OTLP -->|"BullMQ Worker"| CH_Layer
    QRY --> PG_Layer
    QRY --> CH_Layer
    TFQL --> CH_Layer

    style Write fill:#e8f5e9,stroke:#2e7d32,color:#000
    style Read fill:#e3f2fd,stroke:#1565c0,color:#000
    style PG_Layer fill:#336791,stroke:#1a4a6e,color:#fff
    style CH_Layer fill:#ffcc00,stroke:#b8860b,color:#000
```

## ClickHouse Rollup Strategy

```mermaid
graph LR
    RAW["Raw Data<br/>Full fidelity<br/>TTL: 7-30d"]
    ONE_M["1-Minute Agg<br/>Sum, Avg, Min, Max<br/>TTL: 30-90d"]
    ONE_H["1-Hour Agg<br/>Pre-computed rollups<br/>TTL: 90-180d"]
    ONE_D["1-Day Agg<br/>Long-term trends<br/>TTL: 365d+"]

    RAW -->|"Materialized View"| ONE_M
    ONE_M -->|"Materialized View"| ONE_H
    ONE_H -->|"Materialized View"| ONE_D

    style RAW fill:#ffebee,stroke:#c62828,color:#000
    style ONE_M fill:#fff3e0,stroke:#e65100,color:#000
    style ONE_H fill:#e3f2fd,stroke:#1565c0,color:#000
    style ONE_D fill:#e8f5e9,stroke:#2e7d32,color:#000
```

## Queue System

| Queue                  | Concurrency | Purpose                           |
| ---------------------- | ----------- | --------------------------------- |
| `otlp-ingestion`       | 10          | OTLP telemetry data processing    |
| `telemetry-processing` | 10          | Post-ingestion transformations    |
| `domain-events`        | 5           | Cross-module event propagation    |
| `alerts`               | 5           | Alert evaluation and notification |
| `notifications`        | 3           | Email, Slack, webhook delivery    |
| `reports`              | 3           | Scheduled report generation       |

## Cache Strategy

| Layer          | TTL   | Storage        | Purpose                           |
| -------------- | ----- | -------------- | --------------------------------- |
| L1 — In-Memory | 60s   | Process memory | Hot data, API responses           |
| L2 — Valkey    | 1800s | `cache-valkey` | Distributed cache, cross-instance (Redis-compatible) |

Key prefix: `tf:cache:` with event-driven invalidation.

---

⬅ Prev: **[Technology Stack](technology-stack.md)** · ➡ Next: **[Component Registry System](component-registry.md)**

[🏠 Documentation Home](README.md) · [📑 All Pages](_Sidebar.md)
