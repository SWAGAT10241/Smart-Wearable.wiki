# Device Provisioning & Cryptographic Lifecycle

## 1. Overview & Trust Model

In safety-critical IoT systems, simple UUID or serial-number claiming is insecure. An attacker could claim devices they do not own or spoof telemetry. 

SWAAS / TrailGuard uses an **asymmetric Ed25519 cryptographic trust model** to govern the entire hardware lifecycle:

```text
┌────────────────────────┐
│ 1. Factory Provision   │  Pre-load Ed25519 keypair into hardware flash.
└───────────┬────────────┘  Register public key in backend database.
            │
            ▼
┌────────────────────────┐
│ 2. Crypto Pairing      │  3-Way cryptographic challenge-response handshake.
└───────────┬────────────┘  Server issues signed DeviceAuthorizationReceipt.
            │
            ▼
┌────────────────────────┐
│ 3. Active Telemetry    │  Every request includes Ed25519 signature, SHA-256
└───────────┬────────────┘  digest of body, timestamp skew check, & nonce.
            │
            ▼
┌────────────────────────┐
│ 4. Revocation / Unpair │  Device unlinked; authorization receipts revoked.
└────────────────────────┘
```

---

## 2. Factory Provisioning Pipeline

Before a physical wearable is distributed to a user, it must be provisioned using backend authority scripts:

### Step 1: Generate Device Authority Keys
```bash
corepack pnpm generate-device-authority-keys -- \
  --private-key-file device-authority-private.pem \
  --public-key-file device-authority-public.txt
```

### Step 2: Provision Device Identity
```bash
corepack pnpm provision-device -- \
  --device-id "d3b07384-d113-4696-b516-e522961d7647" \
  --public-key-file device-public.key \
  --device-name "TrailGuard S3-Alpha" \
  --qr-output pairing-qr.svg
```

This creates an unassociated `Device` record in MongoDB containing:
- `deviceId`: Immutable UUIDv4.
- `publicKey`: Base64URL-encoded Ed25519 public key.
- `status`: `"unpaired"`.
- `userId`: `null`.

The matching private key is written to the ESP32-S3's secure NVS partition protected by **Hardware Flash Encryption**.

---

## 3. Cryptographic 3-Way Pairing Handshake

Pairing securely associates the provisioned hardware with the authenticated citizen's user account:

```text
Mobile Companion App            Cloud Backend                 Wearable Hardware
         │                             │                               │
         │ 1. POST /devices/register/initiate                          │
         │────────────────────────────►│                               │
         │    (deviceId)               │                               │
         │                             │ 2. Generate 300s Nonce        │
         │◄────────────────────────────│    in DeviceAuthNonce         │
         │    (nonce challenge)        │                               │
         │                             │                               │
         │ 3. Forward Challenge over BLE                               │
         │────────────────────────────────────────────────────────────►│
         │                             │                               │ 4. Compute Ed25519
         │                             │                               │    Signature over
         │                             │                               │    Canonical Challenge
         │ 5. Return Signature over BLE                                │
         │◄────────────────────────────────────────────────────────────│
         │    (signature)              │                               │
         │                             │                               │
         │ 6. POST /devices/register/complete                          │
         │────────────────────────────►│                               │
         │    (deviceId, signature)    │ 7. Verify Ed25519 signature   │
         │                             │    against Device.publicKey.  │
         │                             │    Set Device.userId = user.  │
         │                             │    Issue Authorization Receipt│
         │◄────────────────────────────│                               │
         │    (signed receipt)         │                               │
```

### Implemented Services:
- `backend/services/devicePairingService.js`: Handles challenge creation, signature validation, and receipt generation.
- `backend/controllers/deviceRegistrationController.js`: Manages the REST endpoint dispatch.
- `backend/routes/deviceRegistrationRoutes.js`: Exposes `/api/devices/register/initiate` and `/api/devices/register/complete`.

---

## 4. Hardware Telemetry Ingestion Authentication

When the wearable or mobile bridge sends telemetry to the cloud during an emergency, each HTTP payload must be digitally signed:

### Required Headers:
```http
X-Device-ID: d3b07384-d113-4696-b516-e522961d7647
X-Device-Timestamp: 1730482000
X-Device-Nonce: a8c1b3d4e5f6
X-Device-Signature: 6a3f... (base64url signature)
```

### Verification Pipeline (`deviceAuthMiddleware.js`):
1. **Clock Skew Check:** Rejects requests where `|Date.now() - X-Device-Timestamp| > 5 minutes`.
2. **Replay Protection:** Checks `DeviceAuthNonce` for `(deviceId, nonce)`. If the nonce already exists, the request is rejected with `401 Unauthorized` (replay attack prevented).
3. **Digest Verification:** Calculates the raw SHA-256 hash of the request body:
   $$\text{digest} = \text{SHA256}(\text{rawBody})$$
4. **Canonical Signature Verification:** Verifies `X-Device-Signature` using the device's pre-provisioned public key against the canonical string:
   $$\text{canonicalPayload} = \text{deviceId} + \text{timestamp} + \text{nonce} + \text{digest}$$

If valid, the request proceeds and the nonce is saved with a 300-second TTL.
