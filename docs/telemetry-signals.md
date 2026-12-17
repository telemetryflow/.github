# Telemetry Signals

[🏠 Documentation Home](README.md) › Telemetry Signals

> Part of the **[TelemetryFlow Documentation Wiki](README.md)**.

---

## Unified OTLP Ingestion

All telemetry signals flow through a unified OTLP ingestion pipeline:

```mermaid
sequenceDiagram
    participant SRC as Telemetry Source
    participant COL as TFO Collector
    participant API as Platform API
    participant AUTH as API Key Auth
    participant Q as BullMQ Queue
    participant W as Queue Worker
    participant CH as ClickHouse

    SRC->>COL: OTLP Export
    COL->>API: POST /v1/metrics (or /v1/logs, /v1/traces)
    API->>AUTH: Validate API Key (Argon2id)
    AUTH-->>API: Authorized
    API->>Q: Enqueue Job (async)
    API-->>COL: 202 Accepted
    Q->>W: Process Job
    W->>W: Batch 10K rows
    W->>CH: INSERT with MV rollup
    Note over CH: raw → 1m → 1h → 1d cascade
```

## Metrics

- **Storage**: ClickHouse time-series with pre-aggregation materialized views
- **Types**: Gauges, Counters, Histograms, Summaries
- **Aggregation**: sum, avg, min, max, percentiles (p50, p90, p95, p99)
- **Rollup Cascade**: raw → 1m → 1h → 1d (automatic via materialized views)
- **Exemplars**: Metric-to-trace correlation for contextual debugging

## Logs

- **Structured logging** with full-text search across all attributes
- **Severity levels**: DEBUG, INFO, WARN, ERROR, FATAL
- **Trace context** propagation (traceId, spanId linking)
- **Real-time streaming** via WebSocket
- **High-cardinality** attribute indexing

## Traces

- **Distributed tracing** with waterfall span visualization
- **Service dependency** mapping from span relationships
- **Critical path analysis** identifying bottlenecks
- **Trace-log correlation** for unified debugging
- **Span attribute search** with flexible filtering

## Correlations & Exemplars

- **Correlations**: Links traces → logs → metrics for unified incident investigation
- **Exemplars**: Attach exemplar trace IDs to metric data points for contextual drill-down
- **TTL**: 7d (exemplars) → 30d (logs/traces) → 90d (metrics/audit/uptime)

---

⬅ Prev: **[Platform Capabilities](platform-capabilities.md)** · ➡ Next: **[Infrastructure Monitoring](infrastructure-monitoring.md)**

[🏠 Documentation Home](README.md) · [📑 All Pages](_Sidebar.md)
