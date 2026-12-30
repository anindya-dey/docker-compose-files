# MongoDB

Document database.

**Version**: MongoDB 9.0.9

For an existing database, back up and follow MongoDB's supported upgrade path before starting the newer major version; do not delete the volume to work around an upgrade error.

## Setup

```bash
cp services/mongodb/.env.example services/mongodb/.env
# Edit services/mongodb/.env and set MONGO_INITDB_ROOT_USERNAME and MONGO_INITDB_ROOT_PASSWORD
```

## Start

```bash
make up mongodb
```

## Access

- **Port**: `localhost:3120`
- **Credentials**: See your `.env` file (copied from `.env.example`)

## Connect

**CLI inside the container:**

```bash
docker exec -it mongodb-server mongosh \
  --username <MONGO_INITDB_ROOT_USERNAME> \
  --password <MONGO_INITDB_ROOT_PASSWORD>
```

**Connection string for applications:**

```
mongodb://<username>:<password>@localhost:3120
```

## Create an Application User

Use the root account only for administration. Create a dedicated user for each application:

```js
use myapp
db.createUser({
  user: "myapp_user",
  pwd: "strong-password",
  roles: [{ role: "readWrite", db: "myapp" }]
})
```

## Environment Variables

See `.env.example` for all configuration options with explanations.
