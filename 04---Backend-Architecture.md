# Backend Architecture

## Technology

The SWAAS backend uses:

```text
Node.js
Express
MongoDB
Mongoose
JWT
WebSocket
Passport
```

---

## Application Entry Points

### `server.js`

Responsible for server startup and infrastructure initialization.

Conceptually:

```text
Load configuration
      ↓
Create HTTP server
      ↓
Initialize MongoDB
      ↓
Attach WebSocket
      ↓
Start listening
```

### `app.js`

Responsible for Express application configuration.

It includes functionality such as:

- Helmet.
- CORS.
- JSON parsing.
- Sessions.
- Passport.
- Authentication routes.
- Device routes.
- Telemetry routes.
- WebSocket registration/broadcast support.
- Error handling.

---

## Backend Modules

The backend is organized around domain-specific modules.

Examples include:

```text
auth
devices
telemetry
vitals
environment
location
falls
emergency
incidents
users
```

---

## Authentication

Authentication is implemented using JWT.

The request flow is:

```text
Client
  ↓
Authorization: Bearer <JWT>
  ↓
JWT verification
  ↓
User lookup
  ↓
req.user / req.userId
  ↓
Route authorization
```

Invalid, missing, expired, or unusable credentials result in HTTP `401 Unauthorized`.

---

## Authorization

Authorization is separate from authentication.

```text
Authentication
"Who are you?"

Authorization
"What are you allowed to do?"
```

The project uses centralized role/permission definitions.

---

## Database

MongoDB stores application and telemetry information through Mongoose models.

Major models include:

```text
User
Device
VitalsReading
EnvironmentReading
LocationReading
FallEvent
Emergency / Incident related records
```

---

## Realtime Layer

The backend maintains a WebSocket channel for real-time data delivery.

The architecture is:

```text
Telemetry request
       ↓
Validation
       ↓
Persistence
       ↓
Event generation
       ↓
WebSocket broadcast
       ↓
Connected clients
```

This allows the web interface to receive live information without repeatedly polling the backend.