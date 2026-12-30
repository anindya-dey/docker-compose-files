# Keycloak

Open source identity and access management with PostgreSQL backend.

**Versions**: Keycloak 26.8.4 | PostgreSQL 19.0

## Setup

```bash
cd services/keycloak
cp .env.example .env
# Edit .env: set the PostgreSQL and Keycloak database credentials and bootstrap admin credentials.
cd ../..
```

This stack uses Keycloak's `start-dev` mode and is for local learning only. Keep it off public networks. Existing PostgreSQL data from version 18 requires a backup and an explicit major-version migration before starting version 19.

## Start

```bash
make up keycloak
```

## Access

- **Admin Console**: http://localhost:8080/admin
- **Credentials**: Use the bootstrap admin credentials configured in `.env`.

Keycloak uses host port 8080; ensure another application is not using it.

## First-time setup

1. Open http://localhost:8080/admin
2. Log in with your configured bootstrap admin credentials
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
- Enable the standard authorization code flow and PKCE (S256) for a public client.
- Set the exact callback URL of your application as a valid redirect URI, for example `http://localhost:3000/callback`.

### 3. Create a User
- **Users** → **Create User**
- Username: `testuser`
- **Credentials** tab → Set password

### 4. Connect an application

Use an established OpenID Connect library for your application's language and configure the issuer as `http://localhost:8080/realms/demo`, the client ID as `my-app`, and the same callback URL. Have the library perform the authorization code flow with PKCE. Verify sign-in and sign-out and reject requests without the required role. Do not send user passwords directly to the token endpoint.

The discovery document is at http://localhost:8080/realms/demo/.well-known/openid-configuration. See the [Keycloak OpenID Connect guide](https://www.keycloak.org/securing-apps/oidc-layers).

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

- Set unique bootstrap credentials before the first start
- Keep the service on a trusted local network
- Enable brute force detection
- Configure appropriate session timeouts
- Use dedicated realm (not master)
