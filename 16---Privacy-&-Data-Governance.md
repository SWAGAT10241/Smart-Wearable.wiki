# Privacy & Data Governance

## Privacy objective

SWAAS handles potentially sensitive information including:

- Health measurements
- Location
- Emergency contacts
- Device identity
- User account information
- Safety incidents

The architecture therefore treats ownership and access control as core system requirements.

## Data ownership

User-specific data should be associated with the authenticated user's identity.

```text
Authenticated User
       │
       ▼
     userId
       │
       ▼
Owned Devices
       │
       ▼
Owned Telemetry / Events
```

## Access control

A normal user should only access resources belonging to their account.

Administrative access is separated through RBAC.

Responders and coordinators should receive only the information required for their authorized emergency/incident responsibilities.

## Data minimization

Only information necessary for a specific feature should be collected and retained.

Examples:

- Device telemetry should contain required sensor information.
- Emergency workflows should expose only necessary emergency information.
- Administrative interfaces should not expose credentials or secrets.

## Credentials

Passwords are hashed before storage.

Secrets such as JWT, session, OAuth, Twilio, and device credentials must be supplied through environment configuration.

## Location privacy

Location is safety-critical information.

The system should avoid exposing a user's location to unrelated users or unauthorized clients.

## Historical data

Unpairing a device does not automatically delete historical telemetry. Any future data-retention/deletion policy should explicitly define:

- Retention duration
- User deletion rights
- Administrative retention requirements
- Emergency/legal retention requirements
- Backup deletion behavior

## Privacy principle

Security protects the system from unauthorized access.

Privacy determines **who should be allowed to access information in the first place**.

Both must be enforced by the backend.