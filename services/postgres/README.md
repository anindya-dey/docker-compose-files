# PostgreSQL

PostgreSQL with pgAdmin web interface.

**Versions**: PostgreSQL 19.0 | pgAdmin4 9.20.0

If you already have PostgreSQL 18 data, back it up and migrate it before starting this version. A major image update does not upgrade an existing data volume.

## Setup

```bash
cp services/postgres/.env.example services/postgres/.env
# Edit services/postgres/.env and set POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_DB,
# PGADMIN_DEFAULT_EMAIL, and PGADMIN_DEFAULT_PASSWORD
```

## Start

```bash
make up postgres
```

## Access

- **Database**: `localhost:3190`
- **pgAdmin**: http://localhost:3191
- **Credentials**: See your `.env` file (copied from `.env.example`)

## Connect

**CLI:**

```bash
docker exec -it postgres-server psql -U <POSTGRES_USER> -d <POSTGRES_DB>
```

Or from the host if you have `psql` installed:

```bash
psql postgresql://<POSTGRES_USER>:<POSTGRES_PASSWORD>@localhost:3190/<POSTGRES_DB>
```

**pgAdmin:**

1. Open http://localhost:3191 and log in with `PGADMIN_DEFAULT_EMAIL` / `PGADMIN_DEFAULT_PASSWORD`.
2. Right-click Servers → Register → Server.
3. General tab: give it a name.
4. Connection tab: Host `postgres`, Port `5432`, Username and Password from your `.env`.

## Backup

```bash
docker exec postgres-server pg_dump -U <POSTGRES_USER> <POSTGRES_DB> > backup.sql
```

## Environment Variables

See `.env.example` for all configuration options with explanations.
