# n8n

Workflow automation platform with PostgreSQL backend.

**Versions**: n8n 3.7.8 | PostgreSQL 19.0

Existing users: back up workflows, credentials, the `.n8n` volume, and the actual PostgreSQL data before upgrading. PostgreSQL 18 data needs a major-version migration. The old Compose file mounted its named volume at the wrong path for PostgreSQL 18, so the database may instead be in an anonymous volume. Inspect the existing container's mounts before changing or removing anything. The corrected mount does not automatically recover or migrate that data.

## Setup

```bash
cp services/n8n/.env.example services/n8n/.env
# Edit services/n8n/.env and set N8N_DB_PASSWORD and, optionally, N8N_ENCRYPTION_KEY
```

## Start

```bash
make up n8n
```

## Access

- **Web UI**: http://localhost:3150
- **Webhook base URL**: `http://localhost:3150/` (reachable only from the local machine unless configured otherwise)

## First-Time Setup

1. Open http://localhost:3150
2. Create your owner account
3. Start building workflows

## Use Cases

- API integrations
- Data synchronization
- Automated tasks
- Webhooks

## Environment Variables

See `.env.example` for all configuration options with explanations.
