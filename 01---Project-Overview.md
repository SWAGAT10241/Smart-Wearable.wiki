# Project Overview

## SWAAS — Smart Wearable Assistance & Alert System

SWAAS is an IoT-based safety platform designed to provide continuous monitoring, emergency detection, device connectivity, and responder-oriented incident handling through a connected wearable ecosystem.

The platform combines wearable sensors, long-range communication, a backend service, real-time telemetry, authentication, role-based access control, and a web-based interface.

The system is designed around the principle that safety-critical telemetry should remain structured, authenticated, and available even when network conditions are unreliable.

---

## Objectives

SWAAS aims to:

- Monitor user health and environmental parameters.
- Capture location and movement information.
- Detect safety events such as falls.
- Provide emergency/SOS communication.
- Maintain secure device-to-user association.
- Provide real-time telemetry to authorized clients.
- Separate citizen, responder, coordinator, and administrator privileges.
- Maintain historical telemetry and incident information.
- Provide a scalable backend architecture for future IoT deployment.

---

## Major Components

| Component          | Responsibility                               |
| ------------------ | -------------------------------------------- |
| Wearable           | Collects sensor and location data            |
| LoRa communication | Long-range telemetry transport               |
| Gateway            | Receives and forwards device telemetry       |
| Backend            | Authentication, processing, storage and APIs |
| MongoDB            | Persistent application and telemetry storage |
| WebSocket          | Real-time telemetry delivery                 |
| User interface     | User-facing monitoring and management        |
| Rescue interface   | Responder/coordinator monitoring             |
| CI/CD              | Automated testing and security validation    |

---

## User Roles

### Citizen

The citizen is the primary wearable user.

Typical permissions include:

- Read/update own profile.
- Connect/manage own device.
- Create emergency events.
- Read own emergency information.
- Update permitted emergency information.

### Responder

Responders handle authorized emergency and incident information.

### Coordinator

Coordinators manage active emergencies and response coordination.

### Administrator

Administrators have system-management privileges including:

- User management.
- Role management.
- Device management.
- Emergency management.
- Incident management.
- System management.

---

## Current Development Status

| Area                                 | Status            |
| ------------------------------------ | ----------------- |
| CI foundation                        | Implemented       |
| Security scanning                    | Implemented       |
| JWT authentication                   | Implemented       |
| RBAC                                 | Implemented       |
| Device management                    | Implemented       |
| Telemetry APIs                       | Implemented       |
| MongoDB persistence                  | Implemented       |
| WebSocket realtime channel           | Implemented       |
| Hardware integration                 | In development    |
| Production deployment                | Planned/iterative |
| Full hardware-in-the-loop testing    | Planned           |
| Complete emergency-response workflow | In development    |

SWAAS is an active engineering project. Production certification, physical validation, and complete field deployment should not be considered complete until their corresponding testing is finished.