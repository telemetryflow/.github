# TelemetryFlow Hermes

[🏠 Documentation Home](README.md) › TelemetryFlow Hermes

> Part of the **[TelemetryFlow Documentation Wiki](README.md)**.

---

**[TelemetryFlow Hermes](https://github.com/telemetryflow/telemetryflow-hermes)** is the ecosystem's event and alert message router — named after the messenger god. It fans out telemetry events, alerts, and incident notifications to downstream channels.

## What Hermes Does

```mermaid
flowchart LR
    subgraph Sources["Event Sources"]
        PLATFORM["TFO Platform<br/>Domain Events"]
        ALERT["Alerting Engine<br/>33 Rules"]
        AUDIT["Audit Trail"]
    end

    subgraph Hermes["TelemetryFlow Hermes"]
        ROUTER["Event Router<br/>Filter / Dedupe / Group"]
        RULES["Routing Rules<br/>Severity / Tenant / Channel"]
    end

    subgraph Channels["Downstream Channels"]
        EMAIL["Email"]
        SLACK["Slack"]
        PD["PagerDuty"]
        WEBHOOK["Webhook"]
        NATS_OUT["NATS / Message Bus"]
    end

    Sources -->|"NATS / BullMQ"| Hermes
    Hermes --> ROUTER --> RULES
    RULES --> EMAIL
    RULES --> SLACK
    RULES --> PD
    RULES --> WEBHOOK
    RULES --> NATS_OUT

    style Sources fill:#fff3e0,stroke:#e65100,color:#000
    style Hermes fill:#e8f5e9,stroke:#2e7d32,color:#000
    style Channels fill:#e3f2fd,stroke:#1565c0,color:#000
```

## Key Features

- **Multi-source ingestion** — Subscribes to platform domain events, alert evaluations, and audit records
- **Fan-out routing** — One event → many channels with per-channel formatting
- **Alert fatigue control** — Deduplication, grouping, and silencing windows before delivery
- **Pluggable channels** — Email, Slack, PagerDuty, generic Webhook, and message-bus fan-out
- **Tenant-aware** — Routes respect the Region → Organization → Workspace → Tenant hierarchy

---

⬅ Prev: **[Deployment](deployment.md)** · ➡ Next: **[Quick Start](quick-start.md)**

[🏠 Documentation Home](README.md) · [📑 All Pages](_Sidebar.md)
