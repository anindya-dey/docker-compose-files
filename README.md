# Docker Compose Services

Self-hosted services for local testing and hands-on learning. Use disposable data and a trusted network: some services publish ports on all host interfaces or have no authentication.

**Existing installations:** image tags now include major upgrades, including PostgreSQL 18 → 19 and MongoDB 8 → 9. Back up and follow each product's upgrade procedure before starting the new images with existing volumes. Changing a tag does not migrate data. The corrected n8n database mount may expose an empty volume; inspect and back up the old container's actual data first. No data is migrated automatically.

## Port Allocation

Most services use ports in the 3000-3289 range. Keycloak, Superset, TimescaleDB and Kafka use other ports. Monitoring binds to localhost; most other services publish on all host interfaces.

| Service | Ports | Access |
|---------|-------|--------|
| **Airflow** | 3010-3011 | Web: 3010, Flower: 3011 (optional profile) |
| **Monitoring** | 3050-3051 | Grafana: 3050, Prometheus: 3051 |
| **Kafka** | 29092, 3081-3083 | Brokers: 29092, 3081-3082, UI: 3083 |
| **Keycloak** | 8080 | Admin console: 8080 |
| **MongoDB** | 3120 | Database: 3120 |
| **n8n** | 3150 | Web: 3150 |
| **Neo4j** | 3160-3161 | Browser: 3160, Bolt: 3161 |
| **Ollama** | 3170-3171 | API: 3170, WebUI: 3171 |
| **PostgreSQL** | 3190-3191 | Database: 3190, pgAdmin: 3191 |
| **Redis** | 3220-3221 | Database: 3220, Insight: 3221 |
| **Superset** | 8088 | Web: 8088 |
| **TimescaleDB** | 5433, 5050 | Database: 5433, pgAdmin: 5050 |

## Quick Start

```bash
# List all services
make list

# Prepare PostgreSQL; edit the copied file before starting
cp services/postgres/.env.example services/postgres/.env

# Start a service
make up SERVICE=postgres

# View logs
make logs SERVICE=postgres

# Stop a service without removing volumes
make down SERVICE=postgres
```

Run these commands from the repository root. Read each service's README first: several require their own `.env`, and monitoring requires an exported password. `make clean` deletes that stack's volumes and data.

## Available Services

### Databases

- **[PostgreSQL](services/postgres)** - Relational database with pgAdmin (3190-3191)
- **[MongoDB](services/mongodb)** - Document database (3120)
- **[Redis](services/redis)** - In-memory cache with RedisInsight (3220-3221)
- **[Neo4j](services/neo4j)** - Graph database (3160-3161)
- **[TimescaleDB](services/timescaledb)** - PostgreSQL extension for time-series data (5433, 5050)

### Messaging & Streaming

- **[Kafka](services/kafka)** - Event streaming with Kafka UI (29092, 3081-3083)

### Orchestration & Automation

- **[Airflow](services/airflow)** - Workflow orchestration (3010-3011)
- **[n8n](services/n8n)** - Workflow automation (3150)

### Identity & Monitoring

- **[Keycloak](services/keycloak)** - Authentication and identity management (8080)
- **[Prometheus + Grafana](services/monitoring)** - Metrics and dashboards (3050-3051)

### Applications

- **[Ollama](services/ollama)** - Local AI with Open WebUI (3170-3171)
- **[Superset](services/superset)** - Data exploration and dashboards (8088)

## Commands

| Command | Description |
|---------|-------------|
| `make list` | List all services |
| `make up SERVICE=name` | Start service |
| `make down SERVICE=name` | Stop service without removing volumes |
| `make restart SERVICE=name` | Restart service |
| `make logs SERVICE=name` | View logs |
| `make ps SERVICE=name` | Show status |
| `make clean SERVICE=name` | Remove volumes |

## Learning Roadmap

Start with these fundamentals; run only the stacks you need for an exercise:

| Service | What it teaches |
|---------|------------------|
| PostgreSQL | Relational modeling, SQL, transactions and backups |
| Redis | Caching, expiration and in-memory data structures |
| Keycloak | Login, roles, OpenID Connect and single sign-on |
| Kafka | Event streaming, partitions and consumer groups |
| Prometheus + Grafana | Application metrics and dashboards |

### Suggested Learning Order

1. Build an API using **PostgreSQL**, then add a **Redis** cache.
2. Add login and roles with **Keycloak**.
3. Publish and consume events with **Kafka**.
4. Add metrics to your API and visualize them with **Prometheus + Grafana**.

### Explore when relevant

- **MongoDB**: document modeling; **Neo4j**: graph relationships; **TimescaleDB**: time-series data.
- **Airflow**: scheduled data pipelines; **n8n**: low-code integrations and webhooks.
- **Ollama**: applications with local models; **Superset**: SQL analytics dashboards.

The stacks use separate Compose networks and some include their own database. They are not automatically connected to each other. From another container, `localhost` refers to that container, not the host: configure a shared network or use a reachable host address and the published port. On Docker Desktop, `host.docker.internal` can reach host services; Linux Docker Engine may need host-gateway configuration. Kafka additionally requires all advertised broker addresses to be reachable by the client.

### Project ideas

See [hands-on project ideas](projects/) for five ways to combine these services. Start with one small end-to-end path and add services one at a time; the integrations are not preconfigured.

### Possible Future Additions

If you want to go further without re-adding the full previous lineup:

- **MinIO** — object storage, useful once you have files to store (backups, Airflow logs, LLM artifacts).
- **Traefik or Caddy** — a reverse proxy in front of several of these services at once, instead of memorizing ports.
- **LocalStack** — practice common AWS APIs locally if you start building cloud-oriented examples.

Add these back individually and deliberately rather than restoring the whole previous set — the point of trimming down was to run fewer things, better understood.
