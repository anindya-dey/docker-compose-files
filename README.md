# Docker Compose Services

Self-hosted services for local development and learning. These Compose files are lab configurations, not production-ready deployments. Read [Production Readiness](PRODUCTION_READINESS.md) before adapting any service for a real environment.

## Port Allocation

Most services use standardized ports in the 3000-3289 range to avoid conflicts. Kafka retains one conventional port for client compatibility.

| Service | Ports | Access |
|---------|-------|--------|
| **Airflow** | 3010-3011 | Web: 3010, Flower: 3011 |
| **Kafka** | 29092, 3081-3083 | Brokers: 29092, 3081-3082, UI: 3083 |
| **MongoDB** | 3120 | Database: 3120 |
| **n8n** | 3150 | Web: 3150 |
| **Neo4j** | 3160-3161 | Browser: 3160, Bolt: 3161 |
| **Ollama** | 3170-3171 | API: 3170, WebUI: 3171 |
| **PostgreSQL** | 3190-3191 | Database: 3190, pgAdmin: 3191 |
| **Redis** | 3220-3221 | Database: 3220, Insight: 3221 |

## Quick Start

```bash
# List all services
make list

# Start a service
make up SERVICE=postgres

# View logs
make logs SERVICE=postgres

# Stop a service without removing volumes
make down SERVICE=postgres
```

## Available Services

### Databases

- **[PostgreSQL](services/postgres)** - Relational database with pgAdmin (3190-3191)
- **[MongoDB](services/mongodb)** - Document database (3120)
- **[Redis](services/redis)** - In-memory cache with RedisInsight (3220-3221)
- **[Neo4j](services/neo4j)** - Graph database (3160-3161)

### Messaging & Streaming

- **[Kafka](services/kafka)** - Event streaming with Kafka UI (29092, 3081-3083)

### Orchestration & Automation

- **[Airflow](services/airflow)** - Workflow orchestration (3010-3011)
- **[n8n](services/n8n)** - Workflow automation (3150)

### Applications

- **[Ollama](services/ollama)** - Local AI with Open WebUI (3170-3171)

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

## Elsewhere

Some services originally explored here now live in other projects instead of duplicating infrastructure across repos:

- **Gitea** and **Outline** moved to `raspberry-pi-5-setup` (`~/GitHub/raspberry-pi-5-setup`), which already runs Vaultwarden and Ollama for always-on personal use on a Raspberry Pi.

## Learning Roadmap

This is a focused set of eight services, each covering a distinct fundamental:

| Service | What it teaches |
|---------|------------------|
| PostgreSQL | Relational modeling, SQL, backups, and the database most other services depend on |
| MongoDB | Document modeling and schema-less data |
| Redis | Caching, pub/sub, and in-memory data structures |
| Neo4j | Graph modeling and Cypher queries |
| Kafka | Event streaming, partitions, consumer groups, and KRaft-mode clustering |
| Airflow | DAG-based workflow orchestration and scheduling |
| n8n | Low-code workflow automation and API integrations |
| Ollama | Running local LLMs and building on top of them |

### Suggested Learning Order

1. **PostgreSQL** and **Redis** — get comfortable with a relational store and a cache before anything else needs them.
2. **MongoDB** and **Neo4j** — contrast document and graph modeling against the relational model above.
3. **Kafka** — event streaming, once you have data sources worth streaming.
4. **Airflow** — orchestrate batch jobs across the databases above.
5. **n8n** — automate integrations and webhooks with less code than Airflow requires.
6. **Ollama** — run local models and wire them into any of the above (e.g. an n8n workflow that calls a local LLM).

### Possible Future Additions

If you want to go further without re-adding the full previous lineup:

- **MinIO** — object storage, useful once you have files to store (backups, Airflow logs, LLM artifacts).
- **Grafana + Prometheus** — metrics and dashboards, useful once you have more than one or two services running long-term.
- **Traefik or Caddy** — a reverse proxy in front of several of these services at once, instead of memorizing ports.
- **LocalStack** — practice common AWS APIs locally if you start building cloud-oriented examples.

Add these back individually and deliberately rather than restoring the whole previous set — the point of trimming down was to run fewer things, better understood.
