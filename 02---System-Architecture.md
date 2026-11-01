# System Architecture

## Architecture Overview

SWAAS / TrailGuard is a safety-critical smart wearable ecosystem designed for hikers, lone workers, and vulnerable individuals. It operates across four tightly decoupled tiers:

```mermaid
flowchart TD
    subgraph Tier1["1. Wearable Sensing Tier (Hardware)"]
        W["ESP32-S3 Wearable"]
        S["Sensors: MAX30100, MPU6050, NEO-6M GPS, LoRa SX1278"]
        W --- S
    end

    subgraph Tier2["2. Mobile Companion Tier (Local-First)"]
        M["React Native / Expo Companion App"]
        LDB[("Encrypted Local SQLite Store<br/>7-Day Rolling Telemetry")]
        RE["On-Device Edge Risk Engine"]
        M --- LDB
        M --- RE
    end

    subgraph Tier3["3. Cloud Backend & Realtime Tier"]
        B["Express 5 / Node.js Backend"]
        DB[("MongoDB Database")]
        WS["Session-Scoped WebSocket (/live)"]
        B --- DB
        B --- WS
    end

    subgraph Tier4["4. Monitoring & Rescue Web Tier"]
        R["Vite / React Rescue Web Dashboard"]
    end

    W -->|"Authenticated BLE Link"| M
    M -->|"Explicit Emergency Package Only (HTTPS)"| B
    B <-->|"Session-Scoped WebSocket (Single-Use Ticket)"| R
    R -->|"Authenticated REST / Rescue Dispatch"| B
```

---

## 4-Tier Subsystem Responsibilities

### Tier 1: Wearable Sensing Tier (`hardware/`)
- **MCU Platform:** Espressif ESP32-S3 microcontroller with BLE 5.0 and sub-GHz LoRa transceivers.
- **Sensor Drivers:**
  - `MAX30100`: Photoplethysmography (PPG) sensor for heart rate and blood oxygen saturation ($SpO_2$).
  - `MPU6050`: 6-axis IMU capturing acceleration vector magnitudes, tilt angles, and fall impact signatures.
  - `NEO-6M GPS`: Satellite positioning providing latitude, longitude, and elevation.
  - `SX1278 LoRa`: Long-range beacon fallback when cellular infrastructure is unavailable.
- **Hardware Security:** Flash encryption, Secure Boot v2, and pre-provisioned Ed25519 device credentials.

### Tier 2: Mobile Companion Tier (`mobile/`)
- **Framework:** React Native / Expo 57 with native module bridges.
- **Local-First Privacy:** Continuous vitals and GPS coordinates are stored locally in an encrypted 7-day rolling SQLite database. Normal telemetry is never uploaded to the cloud.
- **Edge Risk Engine:** Analyzes acceleration spikes, heart rate variance, and immobility directly on-device.
- **BLE Link:** Authenticated pairing via LE Secure Connections (ECDH P-256).

### Tier 3: Cloud Backend & Realtime Tier (`backend/`)
- **Framework:** Node.js / Express 5 with Mongoose 9 ODM.
- **Architectural Pattern:** Strict Controller-Service separation:
  - `routes/`: Declarative HTTP route definitions with express rate limiters.
  - `controllers/`: Request parsing, HTTP status dispatching, and async error trapping.
  - `services/`: Pure business logic, cryptographic signing (`devicePairingService`), and database interactions.
- **Incident Coordination:** The backend is an emergency coordinator, not a continuous health data lake. Ephemeral MongoDB collections with TTL indexes automatically purge expired sessions.
- **Session-Scoped WebSocket:** Realtime updates delivered via single-use tickets over `/live`.

### Tier 4: Monitoring & Rescue Web Tier (`frontend/`)
- **Framework:** React 19 / Vite 6 / Tailwind CSS / MapLibre GL.
- **Component Decomposition:** Decoupled modular UI:
  - Modular SVG charts (`LineTrace`, `BarTrace`, `GaugeBar`, `TemperatureGauge`).
  - Common stat widgets (`MiniStats`, `StatCard`).
  - Domain hooks (`useDashboardData`, `useUpdatedTime`, `useTelemetryHistory`).
- **Emergency Rescue View:** Real-time location plotting, live vitals monitoring, and historical 6-hour replay for incident responders.

---

## Backend Architectural Layers

```text
Client / Device
      ↓
HTTP / WebSocket Upgrade
      ↓
Security Middleware (Helmet, CORS, Rate Limiters)
      ↓
Authentication & Device Crypto Middleware (JWT / Ed25519 Signature Verification)
      ↓
Authorization / RBAC (AuthorizeRole)
      ↓
Express Controllers (deviceRegistrationController, emergencySessionController)
      ↓
Business & Cryptographic Services (devicePairingService, emergencySessionService)
      ↓
Mongoose Models (TTL indexes on expiresAt)
      ↓
MongoDB Persistent Store
```

---

## Core API Route Groups

```text
/api/auth                # User authentication & JWT management
/api/devices/register    # Asymmetric Ed25519 device pairing & receipt issuance
/api/devices             # User-owned device inventory & status
/api/emergency           # Emergency sessions, WS tickets, and 6-hour historical replay
/api/vitals              # Ephemeral vitals ingestion during emergency
/api/location            # Live GPS coordinates during emergency incidents
/api/falls               # Edge-confirmed fall detection alerts
```
