# Privacy & Data Governance

## 1. Privacy Objectives & Zero-Knowledge Target

SWAAS / TrailGuard handles highly sensitive personal data:
- Biometric health metrics (heart rate, blood oxygen $SpO_2$)
- Precise physical location history (GPS latitude, longitude, elevation)
- Motion characteristics (fall acceleration spikes, immobility durations)
- Emergency contacts and personal identities

Because continuous health tracking poses severe surveillance and privacy risks, the platform treats **data minimization**, **local-first storage**, and **incident-bounded access** as strict architectural requirements.

---

## 2. Local-First 7-Day Rolling Buffer

Under normal conditions, continuous health and location telemetry never touches the cloud:

```text
  Wearable Device
        │
        │ Authenticated BLE (ECDH P-256)
        ▼
┌────────────────────────────────────────┐
│        Mobile Companion App            │
│                                        │
│  ┌──────────────────────────────────┐  │
│  │   Encrypted Local SQLite Store   │  │
│  │   7-Day Rolling Telemetry Window │  │
│  └──────────────────────────────────┘  │
│                   │                    │
│                   ▼                    │
│  ┌──────────────────────────────────┐  │
│  │    On-Device Edge Risk Engine    │  │
│  │    (Fall & Anomaly Evaluation)   │  │
│  └──────────────────────────────────┘  │
└────────────────────────────────────────┘
        │
        │ [NO CLOUD STREAMING DURING NORMAL USE]
        ▼
   Cloud Backend (Incident Coordinator Only)
```

1. **Storage Mechanism:** Local encrypted SQLite store managed on the user's mobile device.
2. **Rolling Window:** Automatically discards sensor samples older than 7 days.
3. **Edge Processing:** Fall detection algorithms, impact thresholds, and anomaly indicators are calculated directly on the phone processor.

---

## 3. Emergency-Bounded Cloud Sharing

Data is only transmitted to the cloud when an active emergency is declared:

```text
Normal Operation:         Local Storage Only (0 Cloud Records)
                                   │
                           Emergency Incident
                          (SOS / Confirmed Fall)
                                   │
                                   ▼
Active Emergency Window:  [T_incident - 6 Hours] ───► [Active Resolution]
```

- **Strict Incident Bound:** Telemetry shared with the cloud backend is strictly limited to the duration of the emergency plus at most the preceding **6 hours**.
- **Query Capping:** Historical replay queries (`GET /api/emergency/sessions/:sessionId/historical`) are capped at a maximum of **100 readings per sensor type** to prevent mass exfiltration.
- **Fail-Closed Auditing:** Every query for emergency health data writes an immutable audit record to `AuditLog` *before* the database is accessed. If the audit write fails, an `AUDIT_FAILURE` error is raised and 0 data points are returned.

---

## 4. Ephemeral Retention & Automated Purge

The cloud backend is an incident coordinator, not a permanent health data warehouse:

| Data Entity | Retention Policy | Enforcement Mechanism |
| :--- | :--- | :--- |
| **WebSocket Tickets** | 60 seconds | MongoDB TTL Index (`expireAfterSeconds: 0`) |
| **Emergency Sessions** | 48 hours | MongoDB TTL Index on `expiresAt` |
| **Emergency Telemetry** | 48 hours | Cascadely purged with session expiration |
| **Device Auth Nonces** | 300 seconds | MongoDB TTL Index on `createdAt` |
| **Audit Logs** | Immutable / Permanent | Write-once append log for compliance |

---

## 5. Data Minimization Principles

1. **Structured Log Redaction:** Structured logs emitted via `backend/utils/logger.js` automatically redact JWTs, auth nonces, digital signatures, GPS coordinates, vitals, and phone numbers.
2. **Opaque Identifiers:** Public APIs expose opaque UUIDs (`sessionId`) instead of MongoDB internal `_id`.
3. **No ID-Only Claiming:** Device ownership is tied to cryptographic public key ownership verified via Ed25519 signatures, preventing unauthorized claiming.
