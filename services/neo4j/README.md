# Neo4j

Graph database with Browser UI.

**Version**: Neo4j 2026.11.0 Community Edition

Back up an existing database and check the supported Neo4j upgrade path before starting a newer version.

## Setup

```bash
cp services/neo4j/.env.example services/neo4j/.env
# Edit services/neo4j/.env and set NEO4J_AUTH=neo4j/<your-password>
```

## Start

```bash
make up neo4j
```

## Access

- **Browser**: http://localhost:3160
- **Bolt**: bolt://localhost:3161
- **Credentials**: See your `.env` file (copied from `.env.example`)

## Query Example

```cypher
CREATE (n:Person {name: 'Alice'})
MATCH (n:Person) RETURN n
```

## Environment Variables

See `.env.example` for all configuration options with explanations.
