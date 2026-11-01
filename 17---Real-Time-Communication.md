# Real-Time Communication

## 1. Overview & Architecture

SWAAS / TrailGuard uses session-scoped WebSocket communication over `/live` for delivering low-latency emergency telemetry, GPS coordinates, and rescue coordination updates.

```text
┌──────────────────────┐         ┌──────────────────────┐
│  Mobile Companion    │         │  Rescue Web Client   │
└──────────┬───────────┘         └──────────┬───────────┘
           │                                │
           │ 1. POST /api/emergency/ws-ticket
           ▼                                ▼
┌───────────────────────────────────────────────────────┐
│                 Express Cloud Backend                 │
│                                                       │
│  - Generates 60s single-use cryptographically random  │
│    ticket in MongoDB (TTL expireAfterSeconds: 0)      │
└──────────────────────────┬────────────────────────────┘
                           │
                           │ 2. WS Upgrade: Sec-WebSocket-Protocol
                           │    "trailguard, ticket.<ticket>"
                           ▼
┌───────────────────────────────────────────────────────┐
│           Session-Scoped WebSocket Manager            │
│                                                       │
│  - Atomically consumes ticket (findOneAndUpdate)      │
│  - Maps socket to authenticated userId and role       │
│  - Subscribes client to specific sessionId channels   │
└───────────────────────────────────────────────────────┘
```

---

## 2. Ephemeral Single-Use Ticket Handshake

### Why Query Parameters Are Forbidden
Passing JWT tokens or API keys via URL query strings (e.g., `/live?token=eyJ...`) is strictly prohibited. URLs are stored in plain text across proxy logs, load balancer access records, and browser histories.

### The Ticket Exchange Protocol

#### Step 1: Obtain Single-Use Ticket
Authenticated clients request a short-lived upgrade ticket:

```http
POST /api/emergency/ws-ticket
Authorization: Bearer <jwt_token>
```

Response:
```json
{
  "success": true,
  "ticket": "9f3a8b2c-e123-4d56-b789-0123456789ab",
  "expiresIn": 60
}
```

The ticket is stored in MongoDB collection `WebSocketTicket` with a 60-second TTL index.

#### Step 2: Connect via WebSocket Subprotocol
The client opens the WebSocket connection passing the ticket in the standard `Sec-WebSocket-Protocol` header:

```javascript
const socket = new WebSocket('wss://api.trailguard.net/live', [
  'trailguard',
  `ticket.${ticket}`
]);
```

#### Step 3: Atomic Consumption
During the HTTP upgrade handshake:
1. `socketManager.js` extracts the ticket from the subprotocol header.
2. Atomically queries and deletes the ticket using `findOneAndUpdate({ ticket, used: false }, { used: true })`.
3. If the ticket is invalid, expired, or already used, the connection is immediately terminated with HTTP `401 Unauthorized`.

---

## 3. Scoped Routing & Subscription Boundaries

Global broadcast anti-patterns (`clients = new Set(); clients.forEach(c => c.send(...))`) are strictly prohibited. Telemetry and incident data are isolated into three verified scopes:

| Scope Type | Target Audience | Data Delivered |
| :--- | :--- | :--- |
| **Device Owner Scope** | Authenticated `userId` | Personal device telemetry, pairing confirmations, battery/status alerts |
| **Session Scope** | Subscribed `sessionId` | Live GPS coordinates, active vitals, edge risk assessments, responder notes |
| **Broadcast Scope** | Verified rescue staff | New incident announcements only (`emergency_session_created`) |

### Client Session Subscription

Responders subscribe to an authorized emergency session:

```json
{
  "action": "subscribe",
  "sessionId": "4b5d6e7f-8901-2345-6789-abcdef012345"
}
```

The backend verifies that the requester has access rights (`responder`, `coordinator`, or session owner) before streaming live telemetry for that session.

---

## 4. Connection Resilience & Heartbeats

- **Ping / Pong Interval:** Heartbeats run every 30 seconds to detect dead connections.
- **Client Auto-Reconnect:** When a disconnect occurs, the web and mobile clients request a fresh ticket via `POST /api/emergency/ws-ticket` before reconnecting.
- **Rate Limiting:** WebSocket connection upgrades are governed by the connection rate limiter to mitigate DoS attempts.
