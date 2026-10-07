# Security Architecture

## Security objectives

SWAAS follows several security principles:

1. Authenticate users before accessing protected resources.
2. Authorize operations on the backend.
3. Isolate device identity from user identity.
4. Protect credentials and secrets.
5. Limit abusive requests.
6. Continuously scan dependencies and source code.
7. Preserve user/device ownership boundaries.

## Security layers

```text
                SWAAS SECURITY
                      │
        ┌─────────────┼─────────────┐
        │             │             │
        ▼             ▼             ▼
 Authentication   Authorization   Transport
        │             │             │
       JWT           RBAC          HTTPS
        │             │             │
        └─────────────┼─────────────┘
                      │
              Application Security
                      │
        ┌─────────────┼─────────────┐
        ▼             ▼             ▼
     Helmet       Rate Limit      Validation
        │             │             │
        └─────────────┼─────────────┘
                      ▼
                Data Ownership
                      │
                      ▼
                   MongoDB
```

## Authentication

JWT authentication protects user-facing API resources.

The backend verifies:

- Token existence
- Token signature
- Token expiration
- User existence

Invalid authentication results in:

```text
401 Unauthorized
```

## Authorization

RBAC is enforced after authentication.

Unauthorized operations return:

```text
403 Forbidden
```

## Rate limiting

Rate limiting is applied to sensitive operations such as authentication and device management.

This reduces the risk of:

- Brute-force attempts
- Excessive requests
- Resource abuse

## HTTP security

Helmet provides security-related HTTP headers.

The application also disables the Express `x-powered-by` header.

## CORS

The backend restricts cross-origin requests using the configured:

```env
CLIENT_URL
```

Production deployments should use an explicit trusted frontend origin.

## Request size protection

The JSON body parser is configured with a request-size limit.

This prevents unnecessarily large JSON payloads from consuming backend resources.

## Secret management

Sensitive values must remain in environment variables.

Never commit:

```text
.env
JWT_SECRET
SESSION_SECRET
GOOGLE_CLIENT_SECRET
TWILIO_AUTH_TOKEN
DEVICE_KEY
```

## Security automation

The repository uses:

- CodeQL
- Dependency Review
- pnpm dependency audits
- Automated tests

Security is therefore part of the development workflow rather than a final deployment step.