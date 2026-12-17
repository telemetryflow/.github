# Technology Stack

[🏠 Documentation Home](README.md) › Technology Stack

> Part of the **[TelemetryFlow Documentation Wiki](README.md)**.

---

```mermaid
graph TB
    subgraph Frontend["Frontend"]
        VUE["Vue 3.5+<br/>Composition API"]
        TS["TypeScript 5.x"]
        PINIA["Pinia<br/>State Management"]
        NAIVE["Naive UI<br/>Component Library"]
        ECHARTS["Apache ECharts 5.x<br/>Visualizations"]
        VITE["Vite 6.x<br/>Build Tool"]
        UNO["UnoCSS<br/>Utility Styles"]
    end

    subgraph Backend["Backend"]
        NEST["NestJS 11.x<br/>Framework"]
        TYPEORM["TypeORM<br/>PostgreSQL ORM"]
        BULL["BullMQ<br/>Job Queues"]
        NATS_CLIENT["NATS<br/>Event Bus"]
    end

    subgraph Databases["Databases"]
        PG["PostgreSQL 16<br/>Relational State"]
        CLICK["ClickHouse 23+<br/>Time-Series Analytics"]
        REDIS["Valkey 9 ×2<br/>cache + queue<br/>Redis-compatible"]
    end

    subgraph Agent["Agent & Collector"]
        GOAGENT["Go 1.26<br/>TFO Agent v1.3.8"]
        GOCOL["Go 1.26<br/>TFO Collector v1.4.0 (OCB)"]
        OTEL_SDK["OpenTelemetry SDK<br/>SDK v1.48.0 / Core v1.71.0"]
    end

    subgraph Infra["Infrastructure"]
        DOCKER["Docker / Docker Compose"]
        K8S_DEPLOY["Kubernetes<br/>(Helm Charts)"]
        PROM_SERVER["Prometheus<br/>(Remote Write)"]
    end

    style Frontend fill:#42b883,stroke:#2c3e50,color:#fff
    style Backend fill:#e0234e,stroke:#fff,color:#fff
    style Databases fill:#336791,stroke:#fff,color:#fff
    style Agent fill:#00add8,stroke:#fff,color:#fff
    style Infra fill:#2496ed,stroke:#fff,color:#fff
```

| Layer                | Technology                | Purpose                                               |
| -------------------- | ------------------------- | ----------------------------------------------------- |
| **Frontend**         | Vue 3 + TypeScript + Vite | SPA dashboard with Pinia stores                       |
| **UI Framework**     | Naive UI + UnoCSS         | Enterprise component library + utility CSS            |
| **Visualization**    | Apache ECharts 5.x        | Time-series, heatmaps, flame graphs, treemaps         |
| **Backend**          | NestJS 11.x               | REST API with DDD/CQRS architecture                   |
| **ORM**              | TypeORM                   | PostgreSQL entity management with migrations          |
| **Relational DB**    | PostgreSQL 16             | IAM, configuration, multi-tenant state                |
| **Time-Series DB**   | ClickHouse 23+            | Metrics, logs, traces with materialized views         |
| **Cache**            | Valkey 9 (Redis-compatible) | Dual-layer cache (L1 in-memory, L2 `cache-valkey`); Redis optional |
| **Queue**            | BullMQ on `queue-valkey`    | Async processing (ingestion, events, alerts, reports); noeviction |
| **Messaging**        | NATS                      | Cross-module domain events                            |
| **Agent**            | Go 1.26                   | Infrastructure collection (replaces Prometheus stack) |
| **Collector**        | Go 1.26 (OCB)             | OTLP routing with TFO authentication                  |
| **SDKs**             | Python 3.12+ / Go 1.26+   | Application instrumentation                           |
| **Containerization** | Docker + Docker Compose   | Development and deployment                            |
| **Orchestration**    | Kubernetes + Helm         | Production deployment                                 |

---

⬅ Prev: **[AI Intelligence](ai-intelligence.md)** · ➡ Next: **[Data Architecture](data-architecture.md)**

[🏠 Documentation Home](README.md) · [📑 All Pages](_Sidebar.md)
