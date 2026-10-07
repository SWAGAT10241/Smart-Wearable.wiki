# Database Architecture

## Overview

SWAAS uses MongoDB as its primary persistent data store.

Mongoose provides the application data-modeling layer between the Node.js backend and MongoDB.

The database stores user information, device associations, telemetry, safety events, and other platform records.

---

## Database Architecture

```text
┌──────────────────────────────┐
│        SWAAS Backend         │
│       Node.js + Express      │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│           Mongoose           │
│     Models + Validation      │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│           MongoDB            │
│       Persistent Data        │
└──────────────────────────────┘
```

---

## Major Models

The current architecture includes models such as:

```text
User
Device
VitalsReading
EnvironmentReading
LocationReading
FallEvent
```

Emergency and incident-related models can be added or extended as the emergency workflow evolves.

---

## User Data

The `User` model contains account and profile information.

Important fields include:

- Username.
- Email.
- Password hash.
- Authentication provider.
- Role.
- Google account identifier where applicable.
- Phone information.
- Emergency-contact information.
- Profile information.
- Profile-completion state.

Passwords are hashed before storage.

---

## Device Data

The `Device` model represents a wearable device.

Important properties include:

- Device ID.
- Device name.
- Associated user.
- Status.
- Last-seen information.
- Creation/update timestamps.

The device ID is unique and normalized to uppercase.

---

## Telemetry Data

Telemetry is separated into domain-specific collections/models.

### Vitals

Stores health measurements such as heart rate and SpO₂.

### Environment

Stores environmental measurements such as temperature, humidity, and pressure.

### Location

Stores geographic measurements and timestamps.

### Fall Events

Stores detected fall-related events and their state.

---

## Relationships

The logical relationships are:

```text
User
 │
 ├──── Device
 │        │
 │        ├──── Vitals
 │        ├──── Environment
 │        ├──── Location
 │        └──── Fall Events
 │
 └──── Emergency / Incident
```

The exact relationship depends on the application's current data model.

---

## Indexing

Indexes should be used for frequently queried fields.

Examples include:

```text
User.email
Device.deviceId
Device.userId
Telemetry timestamps
```

Indexes should be introduced based on actual query patterns rather than indiscriminately indexing every field.

---

## Data Retention

Telemetry can grow significantly faster than account data.

A production deployment should therefore define retention policies for:

- Raw telemetry.
- Location history.
- Fall events.
- Resolved incidents.
- Audit records.

Retention periods should consider operational, privacy, and legal requirements.

---

## Backup Strategy

Production databases should have:

- Automated backups.
- Recovery procedures.
- Backup verification.
- Appropriate access controls.
- Disaster-recovery documentation.

A backup should not be considered reliable until restoration has been tested.

---

## Database Security

Database credentials must never be stored in source code.

Production MongoDB should use:

- Authentication.
- Encrypted connections.
- Restricted access.
- Least-privilege database users.
- Network controls.
- Backup protection.

---

## Future Improvements

Potential future database improvements include:

- Advanced telemetry indexes.
- Data archival.
- Time-series optimization.
- Automated retention.
- Audit collections.
- Query-performance monitoring.
- Database-level encryption strategies.
