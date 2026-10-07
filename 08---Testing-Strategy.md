# Testing Strategy

## Overview

SWAAS uses a layered testing strategy to validate application behavior, security, integration, and hardware-related functionality.

The objective is not only to verify that individual functions work, but also to ensure that the complete safety platform behaves correctly across its different components.

---

## Testing Layers

```text
┌──────────────────────────────┐
│      Field / HIL Testing     │
├──────────────────────────────┤
│       E2E / Integration      │
├──────────────────────────────┤
│       API / Backend Tests    │
├──────────────────────────────┤
│          Unit Tests          │
├──────────────────────────────┤
│       Static / Security      │
└──────────────────────────────┘
```

---

## Backend Testing

The backend uses automated tests for authentication, authorization, APIs, and business logic.

The current test environment uses Jest and Supertest.

### Authentication Coverage

Authentication tests cover:

- Successful registration.
- Missing registration fields.
- Duplicate email registration.
- Successful login.
- Incorrect password.
- Unknown email.
- Accounts without local passwords.
- Valid `/api/auth/me`.
- Missing authentication.
- Invalid JWT.
- Expired JWT.
- Nonexistent user.
- Profile completion.
- Profile completion authentication.
- Profile completion validation.

---

## RBAC Testing

Role-based authorization must verify both successful and rejected requests.

Example:

```text
Citizen
   ↓
Admin endpoint
   ↓
403 Forbidden
```

Whereas:

```text
Admin
   ↓
Admin endpoint
   ↓
Authorized
```

Authentication and authorization failures are tested separately.

```text
401 = Authentication failure
403 = Authorization failure
```

---

## Device Testing

Device-management tests should verify:

- Device registration.
- Duplicate device rejection.
- Device ownership.
- Device listing.
- Device rename.
- Device status changes.
- Device unpairing.
- Unauthorized access.
- Administrative device access.

---

## Frontend Testing

Frontend tests validate:

- Component rendering.
- User interactions.
- Authentication state.
- Protected routes.
- API responses.
- Error states.
- Loading states.
- Realtime telemetry rendering.

The frontend build is also executed during CI to ensure that the application remains deployable.

---

## Security Testing

Security validation is integrated into CI.

Current checks include:

- CodeQL.
- Dependency Review.
- Dependency auditing.
- Authentication testing.
- Authorization testing.

---

## Hardware Testing

Software CI cannot replace physical hardware validation.

Hardware testing should eventually validate:

- Sensor readings.
- GNSS location.
- LoRa communication.
- Gateway reception.
- Packet integrity.
- Offline operation.
- Battery behavior.
- Fall detection.
- Recovery after communication failure.

---

## Continuous Testing

Every pull request should pass the applicable automated checks before merging.

```text
Code Change
    ↓
Tests
    ↓
Security Checks
    ↓
Code Review
    ↓
Merge
```

---

## Testing Principle

Passing automated tests means that the tested software behavior is functioning as expected.

It does **not** by itself prove:

- Medical accuracy.
- Physical safety.
- Hardware reliability.
- Network coverage.
- Production readiness.

Those require additional validation.
