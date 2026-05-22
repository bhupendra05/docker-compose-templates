# docker-compose-templates

> Production-ready Docker Compose files for common stacks. Copy, configure, and run.

![License](https://img.shields.io/badge/license-MIT-green) ![Docker](https://img.shields.io/badge/docker-compose-blue)

Each template is **self-contained** in its own directory. Every template includes:
- A `docker-compose.yml` with health checks, restart policies, and named volumes
- A `.env.example` with all required variables documented
- Comments explaining every non-obvious setting

---

## Templates

| Stack | Directory | Services | Port(s) |
|-------|-----------|----------|---------|
| **PostgreSQL** | [`postgres/`](./postgres/) | Postgres 16, PgAdmin, auto-backups | 5432, 5050 |
| **Redis** | [`redis/`](./redis/) | Redis 7, RedisInsight UI | 6379, 8001 |
| **Kafka** | [`kafka/`](./kafka/) | Kafka, Zookeeper, Kafka UI | 9092, 8080 |
| **Monitoring** | [`monitoring/`](./monitoring/) | Prometheus, Grafana, Node Exporter, cAdvisor, Alertmanager | 3000, 9090 |
| **FastAPI + Postgres + Redis** | [`fastapi-postgres-redis/`](./fastapi-postgres-redis/) | FastAPI, Postgres, Redis, Nginx | 80 |
| **n8n Automation** | [`n8n-automation/`](./n8n-automation/) | n8n, Postgres | 5678 |
| **ML / Jupyter** | [`ml-jupyter/`](./ml-jupyter/) | JupyterLab, MLflow | 8888, 5000 |

---

## Quick Start

```bash
# Clone
git clone https://github.com/bhupendra05/docker-compose-templates.git
cd docker-compose-templates

# Pick a template
cd postgres

# Configure
cp .env.example .env
# Edit .env with your values

# Run
docker compose up -d

# Check status
docker compose ps
docker compose logs -f
```

---

## Template Details

### PostgreSQL (`postgres/`)

```bash
cd postgres && cp .env.example .env && docker compose up -d
```

- PostgreSQL 16 with health check
- PgAdmin 4 web UI on port 5050
- Automatic nightly backup with 7-day retention

### Redis (`redis/`)

```bash
cd redis && cp .env.example .env && docker compose up -d
```

- Redis 7 with password + AOF persistence
- `allkeys-lru` eviction policy
- RedisInsight UI on port 8001

### Kafka (`kafka/`)

```bash
cd kafka && docker compose up -d
```

- Confluent Platform Kafka 7.6
- Kafka UI on port 8080 — create topics, browse messages, monitor consumer groups
- Auto-creates topics, 3 partitions by default
- 7-day log retention

### Monitoring (`monitoring/`)

```bash
cd monitoring && docker compose up -d
# Open http://localhost:3000 (admin/admin)
# Import dashboard ID 1860 for Node Exporter Full
```

- Prometheus with 30-day retention
- Grafana with pre-configured Prometheus datasource
- Node Exporter — CPU, memory, disk, network metrics
- cAdvisor — Docker container metrics
- Alertmanager — configure Slack/email alerts in `alertmanager.yml`

### FastAPI + Postgres + Redis (`fastapi-postgres-redis/`)

Full production stack for FastAPI apps:

```
fastapi-postgres-redis/
├── docker-compose.yml
├── nginx.conf             # Reverse proxy config
├── .env.example
└── app/                   # Put your FastAPI app here
    └── Dockerfile
```

### n8n Automation (`n8n-automation/`)

```bash
cd n8n-automation && cp .env.example .env && docker compose up -d
# Open http://localhost:5678
```

n8n with PostgreSQL backend — persistent workflows, 400+ integrations.

### ML / Jupyter (`ml-jupyter/`)

```bash
cd ml-jupyter && docker compose up -d
docker compose logs jupyter | grep token  # get access token
```

- JupyterLab with TensorFlow, PyTorch, scikit-learn pre-installed
- MLflow experiment tracking on port 5000
- Your notebooks saved to `./notebooks/`

---

## Conventions

All templates follow the same conventions:

**Health checks** — every service has a health check. Dependent services wait for `service_healthy`.

**Named volumes** — data persists through restarts. To reset: `docker compose down -v`

**Environment variables** — all secrets go in `.env`. Never hardcode passwords. The `.env.example` shows all required vars with safe defaults.

**Restart policy** — `unless-stopped` on all services. Services survive host reboots.

**Networks** — each stack uses an isolated bridge network. No cross-stack port conflicts.

---

## Adding to your existing project

To add a service from any template to your project's `docker-compose.yml`, copy the service block and make sure the network names match.

Example — adding Redis to an existing project:

```yaml
services:
  redis:
    image: redis:7-alpine
    command: redis-server --requirepass ${REDIS_PASSWORD}
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "${REDIS_PASSWORD}", "ping"]
      interval: 10s
    networks:
      - your_network  # change to match your project
```

## License

MIT © bhupendra05
