# Infrastructure Monitoring

[🏠 Documentation Home](README.md) › Infrastructure Monitoring

> Part of the **[TelemetryFlow Documentation Wiki](README.md)**.

---

## TFO Agent v1.3.8 — One-For-All Collector

The TFO Agent is a Go-based agent that replaces multiple traditional monitoring tools.

**New in v1.3.8:** deployment reporting (`tfo-agent deploy`), a local RUM ingestion edge (`tfo-agent rum-proxy`), a redacted diagnostic bundle (**TFO-Agent Flare v1.3.8** — `tfo-agent flare` captures config, recent logs, pprof, and health, with auto-flare on crash), and PostgreSQL 14→18 compatibility across the DB collectors (PostgreSQL/MySQL/MSSQL/MongoDB/TimescaleDB).

```mermaid
graph TB
    subgraph Replaced["Replaces These Tools"]
        PROM["Prometheus"]
        KSM["kube-state-metrics"]
        NE["node-exporter"]
        FB["FluentBit"]
        MS["metrics-server"]
        CAD["cAdvisor"]
    end

    subgraph Agent["TFO Agent v1.3.8 (Go 1.26)"]
        NE_MOD["Node Exporter Module<br/>CPU, Memory, DiskIO,<br/>Filesystem, Network, Load"]
        K8S_MOD["Kubernetes Module<br/>Nodes, Pods, Deployments,<br/>Services, HPA, PDB, Events"]
        CAD_MOD["cAdvisor Module<br/>Container CPU, Memory,<br/>Network, Filesystem"]
        LOG_MOD["Log Collector<br/>Pod Logs, Node Logs,<br/>Kubelet, Containerd"]
        DB_MOD["Database Collectors<br/>MySQL, PostgreSQL, MongoDB,<br/>MSSQL, ClickHouse, CockroachDB,<br/>Aurora, TimescaleDB, SQLite3"]
        EBPF_MOD["eBPF Module<br/>Syscalls, Network, File I/O,<br/>Scheduler, Hubble"]
    end

    Replaced -.->|"Consolidated into"| Agent
    NE_MOD -->|"k8s.* metrics"| PLATFORM["TFO Platform"]
    K8S_MOD -->|"k8s.* metrics"| PLATFORM
    CAD_MOD -->|"container.cadvisor.*"| PLATFORM
    LOG_MOD -->|"OTLP Logs"| PLATFORM
    DB_MOD -->|"OTLP Metrics"| PLATFORM
    EBPF_MOD -->|"ebpf.* metrics"| PLATFORM

    style Replaced fill:#ffebee,stroke:#c62828,color:#000
    style Agent fill:#e8f5e9,stroke:#2e7d32,color:#000
```

**Key Capabilities:**

- 9 database collectors (MySQL, PostgreSQL, MongoDB, MSSQL, ClickHouse, CockroachDB, Aurora, TimescaleDB, SQLite3)
- 28 eBPF kernel-level metrics across 7 categories
- 39+ third-party integrations (Cloud, APM, OSS Observability, Streaming, Network)
- Docker container monitoring (32 per-container metrics)
- Disk-backed buffer for offline resilience
- Diagnostics: **TFO-Agent Flare v1.3.8** (`tfo-agent flare`) — redacted support bundle with auto-flare on crash
- Cross-platform: Linux, macOS, Windows

## TFO Collector v1.4.0 — OCB-Native Gateway

Enterprise-grade OTLP collector built on **OpenTelemetry Collector Builder (OCB)** with 85+ community components and 4 custom TFO components.

**New in v1.4.0:** upgraded to OpenTelemetry Collector **0.165** (core 0.165.0, contrib 0.165.1, stable pdata v1.71.0) with security patches (grpc/thrift/go-jose/otel CVEs); gzip decompression in the HTTP receiver (v1/v2 logs); agent-identity header alias (`X-TelemetryFlow-Agent-ID`) for v2 auth.

The 4 custom TFO components:

| Component     | Type      | Description                                            |
| ------------- | --------- | ------------------------------------------------------ |
| `tfootlp`     | Receiver  | OTLP receiver with v1/v2 dual endpoint support         |
| `tfo`         | Exporter  | Platform exporter with automatic auth header injection |
| `tfoauth`     | Extension | API key management for TFO authentication              |
| `tfoidentity` | Extension | Collector identity and resource enrichment             |

**Pipeline Architecture:**

- **Traces**: tfootlp → k8sattributes → batch → tfo + spanmetrics + servicegraph
- **Metrics**: tfootlp → k8sattributes → transform → batch → tfo + prometheus
- **Logs**: tfootlp → k8sattributes → batch → tfo

## Kubernetes Monitoring

Comprehensive K8s observability with 79+ graph definitions and 8 datatables:

| Category          | Metrics                               | Graphs |
| ----------------- | ------------------------------------- | ------ |
| **Node Metrics**  | CPU, Memory, Disk, Network, Load      | 15+    |
| **Pod/Container** | CPU, Memory, Restarts, Status         | 20+    |
| **Workloads**     | Deployments, StatefulSets, DaemonSets | 12+    |
| **Storage**       | PV, PVC, Storage Classes              | 8+     |
| **Network**       | Services, Endpoints, Ingresses        | 10+    |
| **Cluster**       | API Server, CoreDNS, Events, HPA      | 14+    |

## VM Monitoring

Infrastructure monitoring for virtual machines and bare-metal servers with agent-based collection.

## Uptime Monitoring

Synthetic checks and endpoint monitoring for external service availability tracking — powered by **[TelemetryFlow Uptime](https://github.com/telemetryflow/telemetryflow-uptime)**.

## eBPF Metrics (Linux-only)

The eBPF collector provides 28 kernel-level metrics across 7 categories:

- **Syscall**: count, latency, errors (with pid, comm, syscall labels)
- **Network**: TCP connections, bytes, RTT, retransmits; UDP packets
- **File I/O**: operations, bytes, latency
- **Scheduler**: context switches, runq latency, oncpu, migrations
- **Memory**: page faults (major/minor)
- **TCP State**: state transitions tracking
- **Hubble**: flows, drops, policy verdicts, HTTP requests, DNS queries

## 3rd Party Integrations (39+)

| Category              | Integrations                                                 | Count |
| --------------------- | ------------------------------------------------------------ | ----- |
| **Cloud Providers**   | GCP, Azure, Alibaba Cloud, AWS CloudWatch                    | 4     |
| **Infrastructure**    | Proxmox, VMware vSphere, Nutanix, Azure Arc                  | 4     |
| **Network & IoT**     | Cisco (DNA Center/Meraki), SNMP v1/v2c/v3, MQTT              | 3     |
| **Kernel/System**     | eBPF (syscalls, network, file I/O, scheduler), Cilium Hubble | 2     |
| **APM Platforms**     | Dynatrace, IBM Instana, Datadog, New Relic                   | 4     |
| **OSS Observability** | SigNoz, Coroot, HyperDX, OpenObserve, Netdata                | 5     |
| **Observability**     | Prometheus, Splunk, Elasticsearch                            | 3     |
| **Streaming & Logs**  | Kafka, Loki, InfluxDB                                        | 3     |
| **Tracing**           | Jaeger, Zipkin                                               | 2     |
| **Monitoring Tools**  | Telegraf, Grafana Alloy, Percona PMM, Blackbox, ManageEngine | 5     |
| **Custom**            | Webhook                                                      | 1     |

---

⬅ Prev: **[Telemetry Signals](telemetry-signals.md)** · ➡ Next: **[Database Monitoring](database-monitoring.md)**

[🏠 Documentation Home](README.md) · [📑 All Pages](_Sidebar.md)
