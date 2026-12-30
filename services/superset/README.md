# Apache Superset

Modern data exploration and visualization platform.

**Versions**: Apache Superset 6.1.0 | PostgreSQL 19.0 | Redis 8.12.2

## Environment setup

```bash
cd services/superset
cp .env.example .env
# Edit .env and set the database, Superset secret, and administrator credentials.
cd ../..
```

Back up existing data and migrate the PostgreSQL 18 database before starting version 19. Check Superset's upgrade instructions before upgrading the application.

## Start

```bash
make up superset
```

## Access

- **Web UI**: http://localhost:8088
- **Credentials**: Use the administrator values configured in `.env`.

## Setup

1. Open http://localhost:8088
2. Log in with the configured administrator credentials
3. Add database connections
4. Start exploring and creating dashboards

## Connect to Your Databases

### PostgreSQL
```
postgresql://user:password@host.docker.internal:3190/database
```

### MongoDB (via MongoDB Connector)
```
mongodb://user:password@host.docker.internal:3120/database
```

### Redis (via Redis Connector)
```
redis://host.docker.internal:3220/0
```

## Create Your First Chart

1. **Data** → **Databases** → **+ Database**
2. Select database type and enter connection string
3. **Data** → **Datasets** → Create dataset from table
4. **Charts** → **+ Chart** → Select visualization type
5. Configure chart and save
6. Add to dashboard

## Features

- **SQL Lab**: Interactive SQL editor
- **Charts**: 50+ visualization types
- **Dashboards**: Combine charts with filters
- **Alerts**: Schedule reports and alerts
- **Security**: Row-level security and roles

## Example Use Cases

- Business intelligence dashboards
- Ad-hoc data exploration
- Real-time metrics visualization
- Data catalog and documentation
- Self-service analytics

## Tips

- Use `host.docker.internal` to connect to host-published ports on Docker Desktop; Linux Docker Engine may require additional host-gateway configuration. Database connectors and drivers must be installed and supported by Superset; the example URLs alone do not install them.
- Enable caching for better performance
- Use Jinja templating in SQL for dynamic queries
- Import/export dashboards as JSON
