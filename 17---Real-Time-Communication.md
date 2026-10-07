# Real-Time Communication

## Overview

SWAAS uses WebSocket communication for real-time telemetry and safety-event updates.

The primary realtime channel is:

```text
/live
```

---

## Architecture

```text
┌───────────────┐
│ Wearable      │
└───────┬───────┘
        │
        ▼
   Backend API
        │
        ├──────────────► MongoDB
        │
        ▼
 WebSocket Layer
        │
   ┌────┴────┐
   ▼         ▼
User UI   Rescue UI
```

---

## Connection

Development example:

```text
ws://localhost:3000/live
```

Production should use:

```text
wss://<production-domain>/live
```

---

## Event Types

Current telemetry event categories include:

```text
vitals
environment
location
fall_detected
fall_status_update
```

---

## Event Flow

```text
Telemetry Received
       ↓
Validation
       ↓
Persistence
       ↓
Event Creation
       ↓
WebSocket Broadcast
       ↓
Connected Clients
```

Persistence and realtime delivery should remain logically separate.

A WebSocket failure should not automatically imply that the telemetry itself was lost if persistence succeeded.

---

## Client Behavior

A realtime client should handle:

- Connection establishment.
- Connection failure.
- Reconnection.
- Event parsing.
- Unknown event types.
- Stale data.
- Server disconnects.

The frontend should not assume that a WebSocket connection is permanently available.

---

## Reconnection

A production client should implement controlled reconnection.

Conceptually:

```text
Connection Lost
      ↓
Wait
      ↓
Reconnect
      ↓
Connection Successful
      ↓
Resume Live Updates
```

Exponential backoff can prevent large numbers of clients from repeatedly reconnecting at the same time.

---

## Event Validation

Clients should validate incoming messages before using them.

A realtime event should contain enough information to identify:

- Event type.
- Device.
- Timestamp.
- Payload.
- Optional event identifier/version.

---

## Security

Realtime communication should not bypass normal authorization requirements.

A production implementation should ensure that a connected client cannot subscribe to sensitive information belonging to unauthorized users.

---

## Reliability

Future improvements may include:

- Event IDs.
- Sequence numbers.
- Replay support.
- Acknowledgements.
- Connection authentication.
- Per-user subscriptions.
- Per-device subscriptions.
- Message deduplication.

---

## Design Principle

WebSocket communication is a **delivery mechanism**, not the permanent source of truth.

```text
MongoDB
   ↓
Persistent state

WebSocket
   ↓
Live state updates
```

This separation allows a client to recover from temporary network failures by retrieving the current state through the API.
