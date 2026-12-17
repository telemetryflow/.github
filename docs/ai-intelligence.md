# AI Intelligence

[🏠 Documentation Home](README.md) › AI Intelligence

> Part of the **[TelemetryFlow Documentation Wiki](README.md)**.

---

## MCP Integration

Model Context Protocol servers enable AI-powered observability:

```mermaid
flowchart LR
    subgraph AI["AI Assistants"]
        CLAUDE["Claude AI"]
    end

    subgraph MCPS["MCP Servers"]
        GMCP["Go MCP Server<br/>telemetryflow-go-mcp"]
        PMCP["Python MCP Server<br/>telemetryflow-python-mcp"]
    end

    subgraph Platform["TFO Platform"]
        API["REST API<br/>/api/v2/"]
        CH["ClickHouse<br/>Telemetry Data"]
        PG["PostgreSQL<br/>Config & State"]
    end

    AI -->|"MCP Protocol"| MCPS
    MCPS -->|"DDD/CQRS"| API
    API --> CH
    API --> PG
```

## LLM Module

- **Claude AI integration** for natural language querying
- **TFQL generation** from natural language descriptions
- **Anomaly explanation** with contextual analysis
- **Incident summarization** across correlated signals

## Query Engine (TFQL)

TelemetryFlow Query Language translates to multiple backends:

```mermaid
flowchart LR
    USER["User Query<br/>(TFQL or NL)"]
    TFQL["TFQL Engine"]
    PROM["PromQL<br/>Metrics"]
    CHSQL["ClickHouse SQL<br/>Logs/Traces"]
    ES["Elasticsearch DSL<br/>Full-text"]

    USER --> TFQL
    TFQL --> PROM
    TFQL --> CHSQL
    TFQL --> ES
```

---

⬅ Prev: **[Enterprise Features](enterprise-features.md)** · ➡ Next: **[Technology Stack](technology-stack.md)**

[🏠 Documentation Home](README.md) · [📑 All Pages](_Sidebar.md)
