# Emergency & SOS

## Purpose

The emergency workflow defines how SWAAS moves from a detected safety event to an actionable response.

The system is designed around the principle:

> **Detect → Verify → Locate → Assign → Respond → Resolve**

## Emergency lifecycle

```text
Wearable / User SOS
        │
        ▼
Emergency Event
        │
        ▼
Backend Validation
        │
        ├── Invalid ───────► Reject
        │
        ▼
Create Incident
        │
        ▼
Determine Location
        │
        ▼
Notify / Assign
        │
        ▼
Responder
        │
        ▼
Response Updates
        │
        ▼
Incident Resolved
```

## Event sources

An emergency can originate from:

- Automatic fall detection
- Manual SOS
- Future wearable emergency triggers
- Future responder/coordinator actions

## Fall-triggered emergency

```text
Wearable
   │
   │ fallDetected = true
   ▼
Telemetry API
   │
   ▼
Fall Event
   │
   ├── Sensor information
   ├── Timestamp
   ├── Device identity
   └── Location
        │
        ▼
Emergency workflow
```

## Important information

An emergency event should be associated with:

```text
incidentId
deviceId
userId
event type
timestamp
location
severity
status
assigned responder
createdAt
updatedAt
```

## Role responsibilities

### Citizen

A citizen can:

- Create an emergency
- View their own emergency
- Update their own emergency where permitted
- Provide emergency/profile information

### Responder

A responder handles assigned incidents.

Typical responsibilities:

- View assigned emergency
- Update response state
- Record observations
- Provide response information

### Coordinator

A coordinator manages active emergency operations.

Typical responsibilities:

- View active emergencies
- Assign responders
- View response information
- Coordinate ongoing incidents

### Admin

An administrator manages system-level resources.

Typical responsibilities:

- Manage users
- Manage roles
- Manage devices
- Manage emergencies
- Manage incidents
- Manage system configuration

## Incident state model

The current fall-event model includes:

```text
detected
    │
    ├── confirmed_false_alarm
    │
    ├── sos_triggered
    │
    └── resolved
```

Future emergency workflows may introduce a more detailed incident state machine.

## Safety principle

Emergency information should be treated as high-priority data.

The backend must enforce authorization independently of what the frontend displays.