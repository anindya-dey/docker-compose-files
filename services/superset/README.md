# Apache Superset

Modern data exploration and visualization platform.

**Version**: Latest (Apache Superset + PostgreSQL + Redis)

## Start

```bash
make up superset
```

## Access

- **Web UI**: http://localhost:8088
- **Credentials**: admin / admin

## Setup

1. Open http://localhost:8088
2. Login with admin/admin
3. Add database connections
4. Start exploring and creating dashboards

## Connect to Your Databases

### PostgreSQL
```
postgresql://user:password@host.docker.internal:5432/database
```

### MongoDB (via MongoDB Connector)
```
mongodb://user:password@host.docker.internal:27017/database
```

### Redis (via Redis Connector)
```
redis://host.docker.internal:6379/0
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

- Use `host.docker.internal` to connect to databases on host
- Enable caching for better performance
- Use Jinja templating in SQL for dynamic queries
- Import/export dashboards as JSON
