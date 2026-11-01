# Security Architecture

## 1. Zero-Tolerance Safety & Security Principles

SWAAS / TrailGuard is a safety-critical platform handling real-time biometric telemetry, physical location coordinates, and emergency dispatches. Security is enforced through **7 Mandatory Architectural Invariants**:

```text
                               SWAAS SECURITY POSTURE
                                         │
        ┌────────────────────────────────┼────────────────────────────────┐
        ▼                                ▼                                ▼
 Cryptographic Identity            Privacy & Limits              Fail-Closed Governance
        │                                │                                │
  Ed25519 Signatures           Local 7-Day Buffer SQLite          AuditLog Before Read
  SHA-256 Raw Digest           6-Hour Emergency Bound             AUDIT_FAILURE on Error
  Anti-Replay Nonces           Max 100 Query Cap                  Redacted Structured Logs
  ±5-Min Skew Window           48-Hour TTL Purge                  Ephemeral WS Tickets
```

---

## 2. The 7 Mandatory Architectural Invariants

### Invariant 1: Local-First Privacy (No Continuous Cloud Streaming)
- Continuous vitals and location data (heart rate, $SpO_2$, GPS coordinates, accelerometer/gyroscope samples, temperature, pressure) are strictly stored **locally** on the mobile device in an encrypted rolling 7-day SQLite buffer.
- **Strict Prohibition:** Automatic cloud streaming of background health telemetry in normal operation is forbidden. The cloud backend acts as an incident coordinator, not a continuous health data lake.

### Invariant 2: Emergency-Bounded Cloud Sharing
- Telemetry leaves the mobile companion and enters the cloud backend ONLY when an authorized emergency session is active (via manual SOS trigger or uncancelled fall countdown).
- **Strict Bound:** Cloud sharing is bounded to the active incident plus at most the preceding **6 hours**.
- **Query Cap:** Historical replay queries are capped at a maximum of 100 readings per sensor type.

### Invariant 3: Fail-Closed Security Audit Logging
- All access to protected health and location data (`GET /api/emergency/sessions/:sessionId/historical`) must write an immutable entry to `AuditLog` **before** reading from the database.
- **Enforcement:** If writing the audit record fails for any reason (database timeout, replica failover), the operation must immediately throw `AUDIT_FAILURE` (HTTP 500) and return zero health data. Fail-open behavior is strictly prohibited.

### Invariant 4: Cryptographic Device Authentication
- Hardware devices prove identity via pre-provisioned Ed25519 asymmetric digital signatures.
- **Required Headers:** `X-Device-ID`, `X-Device-Timestamp`, `X-Device-Nonce`, `X-Device-Signature`.
- **Verification:** The backend computes a SHA-256 digest of the raw request body and verifies the canonical signature against `Device.publicKey`.
- **Replay Protection:** Nonces are recorded in `DeviceAuthNonce` with a compound unique index and TTL; request timestamps must fall strictly within a ±5-minute skew window.
- **Prohibition:** Never trust `deviceId` or `userId` in JSON payloads. Never allow ID-only device claiming.

### Invariant 5: Ephemeral Retention & Automated TTL Cleanup
- All emergency sessions and real-time authentication tickets are strictly ephemeral:
  - `WebSocketTicket`: Single-use, expires in 60 seconds via MongoDB TTL index (`expireAfterSeconds: 0`), atomically consumed via `findOneAndUpdate`.
  - `EmergencySession`: Automatically purged 48 hours after resolution/expiration via MongoDB TTL index on `expiresAt`.

### Invariant 6: Authenticated, Session-Scoped Real-Time Delivery
- Legacy global WebSocket broadcasts (`clients = new Set()`) are strictly prohibited for telemetry and emergency data.
- **Scoped Routing:**
  - Device telemetry is delivered strictly to the authenticated device owner (`userId`).
  - Live emergency updates (GPS coordinates, vitals summary, risk scores) are delivered strictly to clients with verified subscriptions to that specific `sessionId`.
  - General feed subscribers only receive new session alerts (`emergency_session_created`).

### Invariant 7: Structured Redacted Logging
- Sensitive fields must never appear in application logs.
- **Redacted Fields:** Passwords, JWTs, refresh tokens, pairing challenge nonces, digital signatures, GPS coordinates (`latitude`, `longitude`), vitals (`heartRate`, `spo2`), and phone numbers.
- **Implementation:** Always use `backend/utils/logger.js`. In production, logs are emitted as single-line JSON.

---

## 3. Role-Based Access Control (RBAC) Matrix

| Endpoint / Capability | Citizen | Responder | Coordinator | Admin | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `POST /api/emergency/ws-ticket` | ✅ | ✅ | ✅ | ✅ | Single-use 60s ticket for WebSocket upgrade |
| `POST /api/emergency/sessions` | ✅ | ❌ | ✅ | ✅ | Citizens initiate for own paired devices |
| `GET /api/emergency/sessions/active` | Own only | Assigned | All | All | Scoped by role in `emergencySessionService` |
| `GET /api/emergency/sessions/:sessionId` | Owner | Assigned | All | All | Audited access |
| `PATCH /api/emergency/sessions/:sessionId/status` | Cancel/Resolve | Escalate/Resolve | All | All | Only owner/admin can cancel; rescue staff escalate |
| `POST /api/emergency/sessions/:sessionId/location` | Owner | ❌ | Admin | Admin | Live GPS updates during active emergency |
| `POST /api/emergency/sessions/:sessionId/responders` | ❌ | Self-join | Assign any | Assign any | Assigned user must have `responder` or rescue role |
| `GET /api/emergency/sessions/:sessionId/historical` | ❌ | Assigned | All | All | Strict 6h window; fail-closed audit |
| `GET /api/emergency/sessions/:sessionId/audit` | ❌ | ❌ | ✅ | ✅ | Requires `emergency:audit:read` |

---

## 4. Prohibited Anti-Patterns

1. **NEVER accept raw tokens in WebSocket URL queries:** Do not use `/live?token=...`; query strings leak into access logs. Always use `POST /api/emergency/ws-ticket` to obtain a single-use ticket and send it via the WebSocket subprotocol header (`trailguard, ticket.<ticket>`).
2. **NEVER swallow audit log errors:** Catching an audit write error without re-throwing causes a fail-open security hole. Always throw `AUDIT_FAILURE` (HTTP 500).
3. **NEVER trust client-provided IDs without ownership validation:** Always verify `Device.userId === req.userId` in the database.
4. **NEVER expose MongoDB internal `_id` in public session routes:** Always use the opaque UUID `sessionId`.
5. **NEVER remove or bypass rate limiters on public endpoints:** Ensure `authLimiter`, `deviceLimiter`, and `telemetryLimiter` remain intact.
