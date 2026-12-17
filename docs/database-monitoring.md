# Database Monitoring

[🏠 Documentation Home](README.md) › Database Monitoring

> Part of the **[TelemetryFlow Documentation Wiki](README.md)**.

---

Comprehensive database performance monitoring with native collectors for popular databases:

```mermaid
graph TB
    subgraph Databases["Database Sources"]
        MYSQL["MySQL / MariaDB<br/>Percona"]
        PG["PostgreSQL<br/>RDS PostgreSQL"]
        MONGO["MongoDB"]
        MSSQL["MSSQL"]
        CH["ClickHouse"]
        CRDB["CockroachDB"]
        AURORA["Amazon Aurora<br/>CloudWatch/PI/RDS"]
        TSCALE["TimescaleDB"]
        SQLITE["SQLite3"]
    end

    subgraph Agent["TFO Agent Collectors"]
        COLL["Database Collectors<br/>Direct Connection / Cloud SDK"]
    end

    subgraph Platform["TFO Platform"]
        DBMON["DB Monitoring Module<br/>Inventory, Health, Performance"]
        QAN["Query Analytics (QAN)<br/>Top Queries, Slow Queries,<br/>Execution Statistics"]
    end

    Databases -->|"OTLP Metrics"| Agent
    Agent -->|"OTLP"| Platform
    DBMON --> QAN

    style Databases fill:#e3f2fd,stroke:#1565c0,color:#000
    style Agent fill:#e8f5e9,stroke:#2e7d32,color:#000
    style Platform fill:#fff3e0,stroke:#e65100,color:#000
```

## Supported Databases

| Collector         | Source                        | Metrics                                                                               |
| ----------------- | ----------------------------- | ------------------------------------------------------------------------------------- |
| **Amazon Aurora** | AWS SDK (CloudWatch, RDS, PI) | 60+ CloudWatch metrics across storage, replication, cache, latency, transactions      |
| **MySQL/MariaDB** | Direct connection             | Global status, InnoDB, replication, Galera, query analytics, Percona                  |
| **PostgreSQL**    | Direct connection             | pg_stat_activity, pg_stat_database, pg_stat_bgwriter, pg_stat_statements, replication |
| **MSSQL**         | Direct connection             | Wait stats, perf counters, index usage, tempdb, agent jobs, query store               |
| **MongoDB**       | Direct connection             | Server status, replica set, sharding, query profiler, collection stats                |
| **ClickHouse**    | HTTP API                      | System tables, query metrics, merge stats, replication queue                          |
| **CockroachDB**   | Direct connection             | SQL stats, range stats, store metrics, replication                                    |
| **TimescaleDB**   | Direct connection             | Hypertable stats, chunk stats, compression ratios, continuous aggregates              |
| **SQLite3**       | File access                   | Page cache, WAL metrics, lock contention, integrity checks                            |

---

⬅ Prev: **[Infrastructure Monitoring](infrastructure-monitoring.md)** · ➡ Next: **[Enterprise Features](enterprise-features.md)**

[🏠 Documentation Home](README.md) · [📑 All Pages](_Sidebar.md)
