# CI/CD Architecture

## 🎯 Purpose

The SWAAS CI/CD pipeline is designed to ensure that every code change is validated for correctness, security, and build integrity before it reaches the `main` branch.

The pipeline is built around GitHub Actions.

---

## 🚀 CI/CD Lifecycle

```text
Feature Branch
      │
      ▼
Pull Request
      │
      ▼
Continuous Integration
      │
      ├── Backend Check
      ├── Frontend Tests
      ├── Frontend Build
      └── Hardware Python Check
      │
      ▼
Security Validation
      │
      ├── CodeQL
      ├── Dependency Review
      └── Dependency Audit
      │
      ▼
Code Review
      │
      ▼
main
      │
      ▼
Staging
      │
      ▼
Health / E2E Validation
      │
      ▼
Production
```