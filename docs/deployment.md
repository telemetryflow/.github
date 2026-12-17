# Deployment

[🏠 Documentation Home](README.md) › Deployment

> Part of the **[TelemetryFlow Documentation Wiki](README.md)**.

---

TelemetryFlow ships with multiple deployment paths. The dedicated **[TelemetryFlow Deployment](https://github.com/telemetryflow/telemetryflow-deployment)** repository bundles everything you need — Docker Compose stacks, Kubernetes manifests, Helm charts, and infrastructure-as-code templates.

## TelemetryFlow Deployment Repository

[**github.com/telemetryflow/telemetryflow-deployment**](https://github.com/telemetryflow/telemetryflow-deployment) provides:

- **Docker Compose** — Single-command local/development stacks with profiles (`core`, `monitoring`, `all`)
- **Kubernetes** — Production-grade manifests with persistent volumes, secrets, and ingress
- **Helm Charts** — Parameterized charts for the Platform, Agent, and Collector
- **Infrastructure-as-Code** — Terraform modules for managed PostgreSQL, ClickHouse, and Valkey
- **Environment Templates** — `.env.example` files for every deployment topology

> For Kubernetes-native deployment, see also **[TelemetryFlow Kubernetes](https://github.com/telemetryflow/telemetryflow-kubernetes)** for the canonical Helm chart registry and operator configs.

## Docker Compose Profiles

```bash
# Core services (PostgreSQL, ClickHouse, Valkey ×2, NATS, Backend, Frontend)
docker-compose --profile core up -d

# Core + Monitoring (TFO Collector, TFO Agent, Jaeger)
docker-compose --profile core --profile monitoring up -d

# Everything
docker-compose --profile all up -d
```

## Infrastructure Services

```mermaid
graph LR
    subgraph Core["Core Profile"]
        PG_SVC["PostgreSQL 16<br/>:5432"]
        CH_SVC["ClickHouse 23+<br/>:8123 / :9000"]
        RD_SVC["Valkey 9<br/>:6379 / :6380"]
        NT_SVC["NATS<br/>:4222"]
        BE_SVC["Backend (NestJS)<br/>:3000"]
        FE_SVC["Frontend (Vue)<br/>:8080"]
    end

    subgraph Mon["Monitoring Profile"]
        COL_SVC["TFO Collector v1.4.0<br/>:4317 / :4318"]
        AGT_SVC["TFO Agent v1.3.8<br/>Daemon"]
        JAEGER["Jaeger<br/>:16686"]
    end

    subgraph Tools["Tools Profile"]
        PORTAINER["Portainer<br/>:9443"]
    end

    style Core fill:#e8f5e9,stroke:#2e7d32,color:#000
    style Mon fill:#e3f2fd,stroke:#1565c0,color:#000
    style Tools fill:#f5f5f5,stroke:#616161,color:#000
```

## Kubernetes Deployment

TFO Agent and Collector include Helm charts and Kubernetes manifests:

- **Agent**: DaemonSet deployment for node-level collection
- **Collector**: Deployment with Service for OTLP routing
- **Platform**: Full stack deployment with persistent volumes

---

⬅ Prev: **[Component Registry System](component-registry.md)** · ➡ Next: **[TelemetryFlow Hermes](hermes.md)**

[🏠 Documentation Home](README.md) · [📑 All Pages](_Sidebar.md)
