# Production Readiness Guide

These Compose files are designed for local development, practice, and experimentation. They are **not production-ready defaults**. Most services publish ports on all host interfaces, and every service ships with a placeholder or default credential until you edit its `.env`.

Use this guide as a checklist before adapting any service for production. Do not expose these files directly to the public internet.

## Findings And Required Actions

### High: Default or placeholder credentials

Airflow, MongoDB, n8n, Neo4j, and PostgreSQL all ship an `.env.example` with a `change-me` (or similarly weak) placeholder. If you copy the example to `.env` without editing it, the service starts with a credential that is identical across every clone of this repository.

Before production use:

- Replace every `change-me` placeholder with a unique, high-entropy secret (`openssl rand -base64 24` or `openssl rand -hex 32`, as noted in each `.env.example`).
- Store secrets in a secret manager or your deployment platform, not in a tracked `.env` file.
- Rotate credentials if a placeholder value was ever used, even briefly.
- Remember that database root credentials (Postgres, MongoDB) are only applied on first volume initialization — changing `.env` later has no effect until the volume is recreated.

### High: Unauthenticated services

Several services have no authentication in front of them by default:

- **Kafka brokers** (`services/kafka/compose.yaml`) use `PLAINTEXT` listeners with no TLS, SASL, or ACLs. Any client that can reach the published ports can read and write every topic.
- **Kafka UI** has no login configured and can browse and modify cluster/topic configuration.
- **Redis** (`services/redis/compose.yaml`) has no `requirepass` set and is published on the host.
- **Ollama** and **Open WebUI** (`services/ollama/compose.yaml`) have no authentication on the model API; Open WebUI's first created account becomes admin with no email verification step.

Before production use:

- Add SASL/TLS and ACLs to Kafka, and put authentication in front of Kafka UI (a reverse proxy with basic auth, or a built-in auth provider).
- Set `requirepass` (or ACLs, for Redis 6+) on Redis and pass the password to any client.
- Put Ollama and Open WebUI behind an authenticated reverse proxy, and disable open sign-up in Open WebUI once your account exists (`ENABLE_SIGNUP=false`).
- Remove host `ports` for any service that only needs to be reachable from other containers on the same Compose network.

### Medium: Airflow encryption at rest disabled

`services/airflow/compose.yaml` sets `AIRFLOW__CORE__FERNET_KEY: ''`, which disables encryption of connection passwords and sensitive variables stored in the metadata database.

Before production use:

- Generate a Fernet key: `python3 -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"`.
- Set it via `AIRFLOW__CORE__FERNET_KEY` in `services/airflow/.env` (see `.env.example`).
- Never change the key after connections/variables have been saved without first re-encrypting them, or they become unreadable.

### Medium: n8n credential encryption key is ephemeral by default

`N8N_ENCRYPTION_KEY` in `services/n8n/.env.example` defaults to empty. n8n will auto-generate and store a key inside the container volume if none is provided, which works locally but makes migrating or restoring saved credentials to a new host harder.

Before production use:

- Generate and set `N8N_ENCRYPTION_KEY` explicitly (`openssl rand -hex 32`) before creating any workflows with saved credentials.
- Back up this key with the same care as any other secret — losing it makes stored credentials unrecoverable even if the database is intact.

### High: Missing local environment files

Airflow, MongoDB, n8n, Neo4j, and PostgreSQL reference `.env` files that are ignored by Git. A fresh checkout needs `cp .env.example .env` (and real values) in each service directory before `docker compose config` will reflect anything beyond the built-in defaults.

Before production use:

- Supply environment values through your deployment system rather than copying local `.env` files.
- Validate required variables during deployment rather than relying on Compose defaults.
- Keep every `.env.example` complete, non-secret, and synchronized with its `compose.yaml`.

### High: Destructive lifecycle commands

`make clean` runs `docker compose down -v`, which removes named volumes and destroys all data for that service. `make down` was fixed to omit `-v` for normal shutdowns, but `clean` is intentionally still destructive.

Before production use:

- Require a backup and explicit confirmation before running any volume-removing command against real data.
- Document restore testing, rollback, and retention policies for each service's volumes.

## Production Baseline

For any service retained beyond local learning, require all of the following:

- A threat model and data classification.
- Private networking and an authenticated HTTPS entry point.
- Secret-managed credentials and key rotation.
- Pinned images, vulnerability scanning, and signed artifacts where available.
- Health checks that represent readiness, not only process liveness.
- Persistent volumes with tested backups and restore procedures.
- Resource limits, log rotation, metrics, alerts, and an incident response path.
- A documented upgrade and rollback procedure.
- No host mounts or Linux capabilities beyond the minimum required.
- A staging deployment that is exercised before production.

## Safe Usage Rule

Treat this repository as a lab. Run one service or one small learning stack at a time, bind ports to localhost where possible, use disposable data, and assume every published development endpoint is reachable by another process on the host network.
