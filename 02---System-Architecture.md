# System Architecture

## Architecture Overview

SWAAS follows a layered IoT architecture:

```text
┌───────────────────────────────┐
│        Wearable Device        │
│ ESP32-S3 + Sensors + GNSS     │
│ + LoRa                        │
└───────────────┬───────────────┘
                │
                │ LoRa / Gateway
                ▼
┌───────────────────────────────┐
│          Gateway Layer        │
│ LoRa Receiver + Buffering     │
└───────────────┬───────────────┘
                │
                │ HTTP / MQTT
                ▼
┌───────────────────────────────┐
│          SWAAS Backend        │
│ Node.js + Express             │
│ Authentication + RBAC         │
│ Device + Telemetry APIs       │
└───────────────┬───────────────┘
                │
        ┌───────┴────────┐
        ▼                ▼
┌──────────────┐  ┌──────────────┐
│   MongoDB    │  │ WebSocket    │
│ Persistent   │  │ /live        │
│ Data         │  │ Realtime     │
└──────────────┘  └──────┬───────┘
                         │
              ┌──────────┴──────────┐
              ▼                     ▼
       User Interface        Rescue Interface
```

---

## Backend Layers

The backend is organized into several logical layers:

```text
Client / Device
      ↓
HTTP / WebSocket
      ↓
Express Routes
      ↓
Authentication
      ↓
Authorization / RBAC
      ↓
Validation
      ↓
Business Logic
      ↓
Mongoose Models
      ↓
MongoDB
```

This separation reduces coupling between transport, authorization, application logic, and persistence.

---

## Main Backend Routes

Important API groups include:

```text
/api/auth
/api/devices/register
/api/devices
/api/device
/api/vitals
/api/environment
/api/location
/api/falls
```

The exact endpoint contract should be treated as the API source of truth.

---

## Real-Time Architecture

The backend exposes a WebSocket channel:

```text
/live
```

Telemetry events can be broadcast to connected authorized clients.

Typical event categories include:

```text
vitals
environment
location
fall_detected
fall_status_update
```

---

## Design Principles

SWAAS uses:

- Layered architecture.
- Separation of authentication and authorization.
- Resource ownership enforcement.
- Stateless JWT authentication.
- Persistent telemetry storage.
- Real-time event delivery.
- Modular Express routes.
- Centralized permission definitions.
- Automated CI/security checks.
