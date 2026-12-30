# Keycloak

Open source identity and access management with PostgreSQL backend.

**Version**: Latest (Keycloak + PostgreSQL)

## Start

```bash
make up keycloak
```

## Access

- **Admin Console**: http://localhost:8080/admin
- **Credentials**: admin / admin

⚠️ **Port Conflict**: Keycloak uses port 8080 (conflicts with Airflow, Jenkins, Kafka UI, Ollama WebUI)

## Setup

1. Open http://localhost:8080/admin
2. Login with admin/admin
3. Create a realm (e.g., "myrealm")
4. Configure clients, users, and roles

## Quick Start: Protecting an App

### 1. Create a Realm
- Master realm is for admin only
- Create new realm: **Realms** → **Create Realm** → Name: `demo`

### 2. Create a Client
- **Clients** → **Create Client**
- Client ID: `my-app`
- Client type: OpenID Connect
- Valid redirect URIs: `http://localhost:3000/*`

### 3. Create a User
- **Users** → **Create User**
- Username: `testuser`
- **Credentials** tab → Set password

### 4. Get Access Token

```bash
curl -X POST http://localhost:8080/realms/demo/protocol/openid-connect/token \
  -d "client_id=my-app" \
  -d "username=testuser" \
  -d "password=password" \
  -d "grant_type=password"
```

## Integration Example (Node.js)

```javascript
const Keycloak = require('keycloak-connect');
const session = require('express-session');
const express = require('express');

const app = express();

const memoryStore = new session.MemoryStore();
app.use(session({
  secret: 'secret',
  resave: false,
  saveUninitialized: true,
  store: memoryStore
}));

const keycloak = new Keycloak({ store: memoryStore }, {
  realm: 'demo',
  'auth-server-url': 'http://localhost:8080',
  'ssl-required': 'external',
  resource: 'my-app',
  'public-client': true
});

app.use(keycloak.middleware());

// Protected route
app.get('/protected', keycloak.protect(), (req, res) => {
  res.send('Protected resource');
});

app.listen(3000);
```

## Key Features

- **Single Sign-On (SSO)**: One login for multiple apps
- **Identity Federation**: Google, GitHub, Facebook login
- **OAuth2/OIDC**: Standard protocols
- **User Management**: Registration, verification, recovery
- **Multi-factor Auth**: TOTP, WebAuthn
- **Fine-grained Authorization**: Role-based access control

## Common Use Cases

- Protect microservices with OAuth2
- Add social login to your app
- Centralize user management
- Implement SSO across services
- API authentication with JWT

## Admin Tasks

### View Logs
```bash
docker logs keycloak -f
```

### Export Realm Configuration
1. **Realm Settings** → **Action** → **Partial export**
2. Download JSON file

### Enable Email
Edit realm → **Email** tab:
- SMTP Host, Port
- From address
- Enable SSL/TLS

## Security Tips

- Change default admin password immediately
- Use HTTPS in production
- Enable brute force detection
- Configure appropriate session timeouts
- Use dedicated realm (not master)
