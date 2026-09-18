# n8n

Workflow automation platform with PostgreSQL backend.

**Version**: n8n 1.120.3 | PostgreSQL 18.1

## Setup

```bash
cp .env.example .env
# Edit .env and set N8N_DB_PASSWORD and, optionally, N8N_ENCRYPTION_KEY
```

## Start

```bash
make up n8n
```

## Access

- **Web UI**: http://localhost:3150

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
