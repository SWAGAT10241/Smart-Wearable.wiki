# Environment Strategy

## Overview

SWAAS separates application code from environment-specific configuration.

The primary environments are:

```text
Development
     ↓
CI / Testing
     ↓
Staging
     ↓
Production
```

---

## Development

Development is used for local implementation and debugging.

Typical configuration:

```env
NODE_ENV=development
PORT=3000
MONGODB_URI=<development-database>
JWT_SECRET=<development-secret>
SESSION_SECRET=<development-secret>
CLIENT_URL=<frontend-url>
```

---

## CI Environment

GitHub Actions provides an isolated environment for automated validation.

CI should use:

- Test data.
- Test credentials.
- Temporary secrets.
- Isolated databases where required.

Production credentials must never be used for ordinary CI tests.

---

## Staging

Staging should reproduce production architecture as closely as practical.

It is used to verify:

- API integration.
- Authentication.
- RBAC.
- Database connectivity.
- WebSocket communication.
- Frontend/backend integration.
- Deployment configuration.
- Security configuration.

---

## Production

Production requires independently managed secrets and infrastructure.

Typical backend variables include:

```text
NODE_ENV
PORT
MONGODB_URI
JWT_SECRET
SESSION_SECRET
CLIENT_URL
GOOGLE_CLIENT_ID
GOOGLE_CLIENT_SECRET
GOOGLE_CALLBACK_URL
```

Frontend configuration may include:

```text
VITE_API_URL
VITE_WS_URL
```

---

## Secret Management

Secrets must never be committed to Git.

Never commit:

```text
.env
JWT secrets
MongoDB credentials
OAuth secrets
API keys
Private keys
```

Secrets should be provided through environment configuration or a secure secret-management system.

---

## Environment Principle

The application should remain as environment-independent as possible.

```text
Application Code
       +
Environment Configuration
       ↓
Development / Staging / Production
```

This prevents environment-specific values from being hard-coded into the application.