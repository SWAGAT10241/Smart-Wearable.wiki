# Device Provisioning & Lifecycle

## Overview

Device provisioning defines how a physical SWAAS wearable becomes a recognized platform device.

The lifecycle should distinguish device identity, ownership, activation, operation, and retirement.

---

## Device Lifecycle

```text
┌──────────────┐
│ Manufactured │
└──────┬───────┘
       ↓
┌──────────────┐
│ Provisioned  │
└──────┬───────┘
       ↓
┌──────────────┐
│ Registered   │
└──────┬───────┘
       ↓
┌──────────────┐
│ Associated   │
└──────┬───────┘
       ↓
┌──────────────┐
│ Active       │
└──────┬───────┘
       ↓
┌──────────────┐
│ Inactive     │
└──────┬───────┘
       ↓
┌──────────────┐
│ Revoked      │
└──────────────┘
```

---

## Device Identity

Every wearable should have a stable device identifier.

The identity should not depend on:

- User-entered names.
- Network addresses.
- Temporary IP addresses.
- Display labels.

---

## Registration

Registration establishes the device within the backend.

A future secure provisioning flow may include:

```text
Physical Device
      ↓
Device Identity
      ↓
Provisioning Credential
      ↓
Backend Registration
      ↓
Ownership Claim
      ↓
Activation
```

---

## Ownership Claim

A device should only become associated with a user through an authorized claim process.

Potential approaches include:

- Activation code.
- QR code.
- Device pairing token.
- Hardware-bound credential.

The final method should be selected according to the hardware security model.

---

## Activation

An activated device can send telemetry and participate in normal operations.

Inactive or revoked devices should not be allowed to perform unrestricted operations.

---

## Revocation

A device may need to be revoked when:

- Lost.
- Stolen.
- Compromised.
- Permanently retired.
- Replaced.

Revocation should prevent further trusted device operations.

---

## Firmware Tracking

Future device records should track information such as:

```text
Firmware version
Hardware revision
Bootloader version
Last update
Update status
```

This enables controlled firmware lifecycle management.

---

## Security

Future device authentication should use device-specific credentials rather than relying solely on a public device ID.

A device identifier is an identity reference, not necessarily a secret.

---

## Provisioning Principle

A secure provisioning system should establish:

```text
Who is this device?
        +
Is this device trusted?
        +
Who owns this device?
        +
Is it currently allowed to operate?
```
