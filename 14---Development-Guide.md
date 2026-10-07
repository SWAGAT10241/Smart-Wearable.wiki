# Development Guide

## Overview

This guide defines the standard workflow for contributing to SWAAS.

The development process emphasizes:

```text
Implementation
      ↓
Testing
      ↓
Security
      ↓
Documentation
      ↓
Code Review
      ↓
Integration
```

---

## Prerequisites

Developers should have:

- Git.
- Node.js.
- pnpm.
- MongoDB access.
- Python for hardware-related tooling.

Hardware developers additionally require the embedded development environment and physical hardware.

---

## Backend Setup

```bash
cd backend
pnpm install
```

Configure the required backend environment variables.

Then start the development server using the project's configured development script.

The local backend normally runs on:

```text
http://localhost:3000
```

---

## Frontend Setup

```bash
cd frontend
pnpm install
```

Configure:

```env
VITE_API_URL=<backend-url>
VITE_WS_URL=<websocket-url>
```

Then start the frontend using the project's configured development script.

---

## Database

Configure:

```env
MONGODB_URI=<mongodb-connection-string>
```

Development data should remain isolated from production data.

---

## Authentication Testing

Protected API requests require:

```http
Authorization: Bearer <JWT>
```

Developers should test more than one role when modifying authorization functionality.

---

## Branching Strategy

Use short-lived feature branches.

Examples:

```text
feature/device-registration
feature/emergency-workflow
fix/authentication-error
test/rbac-coverage
docs/wiki-update
```

Avoid directly developing experimental changes on the main branch.

---

## Development Workflow

```text
1. Update local branch
2. Create feature branch
3. Implement change
4. Add tests
5. Run local validation
6. Commit
7. Push branch
8. Open Pull Request
9. Review CI/security checks
10. Review code
11. Merge
```

---

## Commit Convention

Use clear, focused commit messages.

Examples:

```text
feat: add device ownership validation
fix: reject expired authentication tokens
test: add RBAC authorization coverage
docs: update telemetry architecture
ci: improve backend validation
```

---

## Pull Requests

A pull request should explain:

- What changed?
- Why was it changed?
- How was it tested?
- Are there security implications?
- Are there API changes?
- Are there hardware implications?

---

## Security Rules

Never commit:

```text
.env
JWT secrets
Database credentials
OAuth secrets
API keys
Private keys
Production user data
```

Use environment variables and secure CI/CD secrets.

---

## Documentation

Architecture changes should update the appropriate Wiki page.

Examples:

```text
API change
→ API Architecture

Hardware change
→ Hardware Architecture

Security change
→ Security Architecture

CI change
→ CI/CD Architecture

Testing change
→ Testing Strategy
```

---

## Engineering Principle

SWAAS development follows a simple rule:

> **Every meaningful feature should be implemented, tested, secured, and documented.**

This keeps the codebase, architecture, and project documentation synchronized.
