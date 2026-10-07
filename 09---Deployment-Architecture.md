# Deployment Architecture

## Overview

SWAAS is designed as a distributed application consisting of frontend, backend, database, realtime communication, and IoT components.

```text
                    Internet
                       │
             ┌─────────┴─────────┐
             │                   │
             ▼                   ▼
        React Frontend       IoT Gateway
             │                   │
             │                   │
             ▼                   ▼
          Backend ◄──────── Telemetry
        Node + Express
             │
       ┌─────┴─────┐
       ▼           ▼
    MongoDB     WebSocket
                   │
                   ▼
             Live Clients
```

---

## Frontend Deployment

The frontend is built using React/Vite.

Production configuration should provide the backend API endpoint through:

```text
VITE_API_URL
```

The WebSocket endpoint is configured through:

```text
VITE_WS_URL
```

---

## Backend Deployment

The backend runs as a Node.js/Express application.

The deployment environment must provide:

- Node.js runtime.
- MongoDB connectivity.
- Environment variables.
- HTTPS.
- WebSocket support.
- Appropriate network access.

---

## Database Deployment

MongoDB stores:

- User data.
- Device data.
- Telemetry.
- Location records.
- Fall events.
- Emergency/incident information.

Production databases must use:

- Authentication.
- Encrypted connections.
- Restricted network access.
- Backups.
- Appropriate indexes.
- Monitoring.

---

## WebSocket Deployment

Development:

```text
ws://localhost:3000/live
```

Production:

```text
wss://<production-domain>/live
```

Secure WebSocket transport should be used in production.

---

## Production Security

Production deployment must include:

- HTTPS.
- Secure WebSockets.
- Restricted CORS.
- Strong JWT secrets.
- Secure session secrets.
- Protected database credentials.
- Rate limiting.
- Security headers.
- Logging and monitoring.

---

## Current Deployment Status

The application architecture supports deployment, but production infrastructure should only be considered complete after:

- Deployment validation.
- Environment validation.
- Security validation.
- Database validation.
- WebSocket validation.
- Monitoring setup.
- Backup validation.

Physical IoT deployment also requires separate hardware and field testing.