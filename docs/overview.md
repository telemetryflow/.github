# What is TelemetryFlow?

[🏠 Documentation Home](README.md) › Overview

> Part of the **[TelemetryFlow Documentation Wiki](README.md)**.

---

**TelemetryFlow** is an **enterprise-grade, open-source observability and incident response platform** that provides unified telemetry collection, storage, analysis, and visualization. It is **100% OpenTelemetry Protocol (OTLP) compliant** and built with a **Domain-Driven Design (DDD/CQRS)** architecture for production-scale deployments.

## Problem It Solves

| Problem                      | TelemetryFlow Solution                                                    |
| ---------------------------- | ------------------------------------------------------------------------- |
| **Fragmented Tooling**       | Unifies metrics, logs, traces, and exemplars into a single platform       |
| **Vendor Lock-in**           | 100% OTLP-compliant — works with any OpenTelemetry SDK or Collector       |
| **Multi-Tenancy Complexity** | Hierarchical isolation: Region → Organization → Workspace → Tenant        |
| **High Cost**                | Self-hosted with no per-GB pricing or per-seat licensing                     |
| **Compliance Requirements**  | Built-in audit logging, GDPR compliance, regional data segregation        |
| **Monitoring Silos**         | Consolidates Prometheus, kube-state-metrics, node-exporter into one agent |

## Why Choose TelemetryFlow?

**OpenTelemetry Native**

- 100% OTLP Compliance — Full support for metrics, logs, traces, and exemplars
- Zero Vendor Lock-in — Standard OpenTelemetry SDKs and collectors
- Dual Endpoint Support — Community v1 + Platform v2 on same collector

**Enterprise Architecture**

- Domain-Driven Design — 25+ bounded contexts with clear module isolation
- CQRS Implementation — Optimized read/write with 40+ command/query handlers
- Event-Driven — NATS + BullMQ hybrid messaging for real-time events
- Multi-Tenancy — Hierarchical isolation (Region → Organization → Workspace → Tenant)

**Security First**

- 5-Tier RBAC System — Granular role-based access control
- AWS-Style API Keys — Dual-key authentication (tfk-_/tfs-_) with Argon2id hashing
- MFA + SSO — TOTP, Google, GitHub, Azure AD, Okta, SAML, OIDC
- Complete Audit Trail — Every action logged to ClickHouse

---

➡ Next: **[High-Level Architecture](architecture.md)**

[🏠 Documentation Home](README.md) · [📑 All Pages](_Sidebar.md)
