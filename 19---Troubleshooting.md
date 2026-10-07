# Troubleshooting

## Overview

This page provides common troubleshooting procedures for local SWAAS development.

---

## Backend Does Not Start

Check:

```bash
node --check server.js
```

Then install dependencies:

```bash
pnpm install
```

Check the environment configuration, especially:

```text
MONGODB_URI
JWT_SECRET
SESSION_SECRET
PORT
```

---

## MongoDB Connection Failure

Check:

1. MongoDB is reachable.
2. `MONGODB_URI` is correct.
3. Credentials are valid.
4. Network access is allowed.
5. The selected database is available.

Avoid exposing the complete MongoDB connection string in logs or issue reports.

---

## Authentication Returns 401

Check:

```text
Authorization: Bearer <JWT>
```

Possible causes:

- Missing token.
- Malformed token.
- Expired token.
- Invalid signature.
- User no longer exists.

---

## Authentication Returns 403

A `403` generally means authentication succeeded but the user does not have permission for the requested operation.

Check:

- User role.
- Required permission.
- Resource ownership.
- Route authorization middleware.

---

## Frontend Cannot Reach Backend

Verify:

```text
VITE_API_URL
```

Check that the backend is running.

Also verify:

- Browser network requests.
- CORS configuration.
- Backend port.
- Local network configuration.

---

## WebSocket Not Connecting

Check:

```text
VITE_WS_URL
```

Development example:

```text
ws://localhost:3000/live
```

Production should use:

```text
wss://...
```

Also check whether the backend WebSocket server is running.

---

## No Live Telemetry

Verify the complete chain:

```text
Device
  ↓
Gateway
  ↓
Backend
  ↓
Database
  ↓
WebSocket
  ↓
Frontend
```

Determine where the data stops before changing code.

---

## CI Failure

Check the failed GitHub Actions job.

Typical categories:

```text
Dependency installation
Backend tests
Frontend tests
Frontend build
Python syntax
CodeQL
Dependency Review
Audit
```

Run the relevant command locally before pushing another change.

---

## Dependency Vulnerability

When a package audit reports a vulnerability:

1. Identify the affected package.
2. Check the recommended patched version.
3. Determine whether it is direct or transitive.
4. Update dependencies where appropriate.
5. Regenerate the lockfile.
6. Run tests.
7. Re-run the audit.

Do not blindly suppress security warnings without understanding the dependency path.

---

## Git Merge Conflicts

Before merging:

```bash
git status
```

Inspect conflicting files and resolve them carefully.

Then:

```bash
git add <resolved-files>
git commit
```

Never resolve conflicts by blindly choosing one side when both branches contain legitimate changes.

---

## Hardware Communication Problems

Check in order:

```text
Power
 ↓
Firmware
 ↓
Sensor
 ↓
MCU
 ↓
LoRa
 ↓
Gateway
 ↓
Network
 ↓
Backend
```

Test the lowest failing layer first.

---

## Reporting a Bug

A useful bug report should include:

```text
Expected behavior
Actual behavior
Steps to reproduce
Environment
Relevant logs
Commit/branch
Screenshots when useful
```

Never include secrets, passwords, tokens, or private user data.
