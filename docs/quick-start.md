# Quick Start

[🏠 Documentation Home](README.md) › Quick Start

> Part of the **[TelemetryFlow Documentation Wiki](README.md)**.

---

## Prerequisites

- **Node.js** 20+ & **pnpm** 9+
- **Docker** & **Docker Compose**
- **Go** 1.24+ (for Agent/Collector development)

## Local Development

```bash
# 1. Clone the platform monolith
git clone https://github.com/telemetryflow/telemetryflow-platform.git
cd telemetryflow-platform

# 2. Start infrastructure
docker-compose --profile core up -d

# 3. Install dependencies
pnpm install

# 4. Run migrations & seed data
pnpm db:migrate
pnpm db:seed

# 5. Start development servers
pnpm dev
```

## Access Points

| Service            | URL                            |
| ------------------ | ------------------------------ |
| Frontend Dashboard | http://localhost:8080          |
| Backend API        | http://localhost:3000/api/v2   |
| API Documentation  | http://localhost:3000/api/docs |
| Health Check       | http://localhost:3000/health   |
| ClickHouse         | http://localhost:8123          |

## Application Instrumentation

**Python:**

```bash
pip install telemetryflow-python-sdk
```

```python
from telemetryflow import TelemetryFlow

tfo = TelemetryFlow(
    endpoint="http://localhost:4318",
    api_key="your-api-key"
)
tfo.init()  # Auto-instruments Flask/FastAPI/Django
```

**Go:**

```bash
go get github.com/telemetryflow/telemetryflow-go-sdk
```

```go
import tfo "github.com/telemetryflow/telemetryflow-go-sdk"

func main() {
    sdk, _ := tfo.NewBuilder().
        WithEndpoint("localhost:4318").
        WithAPIKey("your-api-key").
        Build()
    defer sdk.Shutdown()
    // Auto-instruments net/http, gin, echo, grpc
}
```

---

⬅ Prev: **[TelemetryFlow Hermes](hermes.md)** · ➡ Next: **[Repository Map](repository-map.md)**

[🏠 Documentation Home](README.md) · [📑 All Pages](_Sidebar.md)
