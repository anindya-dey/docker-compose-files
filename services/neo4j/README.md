# Neo4j

Graph database with Browser UI.

**Version**: Neo4j 2025.10 Community Edition

## Setup

```bash
cp .env.example .env
# Edit .env and set NEO4J_AUTH=neo4j/<your-password>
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
