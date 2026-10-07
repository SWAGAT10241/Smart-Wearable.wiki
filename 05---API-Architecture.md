# 05 - API Architecture

## API Design

SWAAS exposes REST APIs through Express.

The API is organized by domain rather than by individual database models.

```text
/api/auth
/api/devices
/api/device
/api/vitals
/api/environment
/api/location
/api/falls
```

---

## Request Flow

Every protected API follows the general pattern:

```text
HTTP Request
     ↓
Rate Limiting
     ↓
Authentication
     ↓
Authorization
     ↓
Validation
     ↓
Business Logic
     ↓
Database
     ↓
Response
```

---

## Authentication APIs

The authentication subsystem supports operations such as:

```text
Registration
Login
Current-user retrieval
Profile completion
Google authentication
```

Protected requests require:

```http
Authorization: Bearer <JWT>
```

---

## Device APIs

Device APIs provide functionality for:

- Device registration.
- Device association.
- Device listing.
- Device unpairing.
- Device renaming.
- Device status management.
- Administrative device management.

---

## Telemetry APIs

Telemetry is separated by data domain.

Examples:

```text
/api/vitals
/api/environment
/api/location
/api/falls
/api/device/readings
```

This separation makes individual telemetry domains independently testable and maintainable.

---

## HTTP Status Semantics

The API follows conventional HTTP semantics.

```text
200  Successful request
201  Resource created
400  Invalid request
401  Authentication required/invalid
403  Authenticated but not authorized
404  Resource not found
409  Resource conflict
429  Rate limit exceeded
500  Internal server error
```

---

## Security Requirements

Clients must never rely on frontend route visibility as authorization.

For example:

```text
Frontend hides admin button
        ≠
Backend authorization
```

The backend must independently enforce permissions.

---

## API Evolution

API contracts should be changed deliberately.

Breaking changes should include:

- Updated documentation.
- Updated tests.
- Frontend updates.
- Device/firmware compatibility considerations.
- Migration planning where necessary.
- Versioning when required.
