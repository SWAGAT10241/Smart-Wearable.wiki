# SWAAS

## Smart Wearable Assistance & Alert System

Welcome to the **SWAAS engineering documentation**.

SWAAS / TrailGuard is a safety-oriented smart wearable platform designed to provide wearable telemetry, health monitoring, location awareness, edge fall detection, emergency workflows, and real-time rescue dispatch monitoring.

This Wiki documents the 4-tier decoupled architecture, development practices, security model, CI/CD pipeline, and engineering decisions behind the platform.

---

## 🧭 Documentation Index

### 🏠 System & Graph
- [[Home]]
- [[Knowledge Graph|Knowledge-Graph]] — Automated AST codebase topology & god node analysis

### 🗺️ System Overview & Core Architecture
- [[01 - Project Overview]] — Mission, problem statement, and scope
- [[02 - System Architecture]] — 4-Tier Decoupled Architecture & component flows
- [[03 - Hardware Architecture]] — ESP32-S3 microcontroller, sensors (MAX30100, MPU6050, GPS), and LoRa
- [[04 - Backend Architecture]] — Express 5 MVC/Service separation, rate limiting, and error handling
- [[05 - API Architecture]] — RESTful routes and schemas
- [[06 - Security Architecture]] — 7 Mandatory Architectural Invariants, Ed25519 signatures, fail-closed audit

### ⚙️ CI/CD & Engineering
- [[07 - CI-CD Architecture]] — Multi-tier GitHub Actions validation pipelines
- [[08 - Testing Strategy]] — Automated regression test suites across all 4 tiers
- [[09 - Deployment Architecture]] — Staging, production, and zero-downtime rollback readiness
- [[10 - Environment Strategy]] — Frozen, schema-validated configuration isolation

### 📱 Platform Components
- [[11 - Device Management]] — Device pairing, metadata, and status tracking
- [[12 - Telemetry Pipeline]] — Local-first ingestion, normalization, and metrics
- [[13 - Emergency & SOS]] — Fall detection triggers, SOS alerts, and responder coordination

### 🔐 Governance & Security
- [[14 - Development Guide]] — Code style, camelHump conventions, and workflow rules
- [[15 - Database Architecture]] — Mongoose 9 models with automatic TTL purge indexes
- [[16 - Privacy & Data Governance]] — Local-first 7-day SQLite buffer & strict 6-hour emergency bounds
- [[17 - Real-Time Communication]] — Ephemeral 60s single-use tickets over session-scoped `/live` WebSockets
- [[18 - Device Provisioning & Lifecycle]] — Ed25519 root authority keys & 3-way challenge-response pairing
- [[19 - Troubleshooting]] — Common error conditions, audit failure recovery, and diagnostic steps
- [[20 - Glossary]] — Terminology, units, and protocol definitions

---

## 🚀 SWAAS 4-Tier Architecture

```text
┌─────────────────────────┐
│ 1. Wearable Sensing     │  ESP32-S3, MAX30100, MPU6050, NEO-6M GPS, LoRa
└───────────┬─────────────┘
            │ Authenticated BLE (ECDH P-256)
            ▼
┌─────────────────────────┐
│ 2. Mobile Companion     │  React Native / Expo 57, Encrypted Local SQLite (7 Days)
└───────────┬─────────────┘  On-Device Edge Risk & Fall Detection Engine
            │ Explicit Emergency Package Only (HTTPS)
            ▼
┌─────────────────────────┐
│ 3. Cloud Backend        │  Express 5, MongoDB, Ephemeral TTL purges (48 Hours)
└───────────┬─────────────┘  Session-Scoped WebSocket (/live) with Single-Use Tickets
            │ Authenticated WS / REST
            ▼
┌─────────────────────────┐
│ 4. Rescue Dashboard     │  React 19 / Vite 6, MapLibre GL, Modular Trace Charts
└─────────────────────────┘
```
