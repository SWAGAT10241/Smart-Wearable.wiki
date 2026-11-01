# Knowledge Graph & Codebase Topology

> Automated architectural knowledge graph powered by **Graphify** (2,012 nodes · 3,317 edges · 147 communities).

---

## 1. Overview

SWAAS / TrailGuard maintains an automated, deterministic knowledge graph of the entire repository. The knowledge graph extracts AST symbols across JavaScript (Node.js/Express, React, React Native), C/C++ (ESP32-S3 FreeRTOS firmware), Python (sensor drivers), and Markdown architectural specifications.

It detects architectural communities, identifies **God Nodes** (critical coupling points), and provides semantic traversal tools for AI agents and human contributors.

---

## 2. Core God Nodes & Architectural Hubs

God Nodes represent the primary architectural junction points across the 4 tiers:

| Tier | Hub Node | Primary File | Architectural Role |
| :--- | :--- | :--- | :--- |
| **Tier 1** | `MAX30100` | `hardware/Drivers/max30100.py` | Photoplethysmography sensor driver for Heart Rate & $SpO_2$ |
| **Tier 1** | `NEO6M` | `hardware/firmware/main/main.c` | GPS positioning module driver |
| **Tier 2** | `useDashboardData` | `mobile/src/hooks/useDashboardData.js` | Edge domain hook extracting telemetry state |
| **Tier 2** | `apiClient` | `mobile/src/lib/apiClient.js` | Hardened HTTP transport throwing standardized `ApiError` |
| **Tier 3** | `devicePairingService` | `backend/services/devicePairingService.js` | 3-Way Ed25519 pairing challenge-response engine |
| **Tier 3** | `emergencySessionService`| `backend/services/emergencySessionService.js`| Incident coordination & fail-closed historical access |
| **Tier 3** | `socketManager` | `backend/realtime/socketManager.js` | Session-scoped WebSocket ticket validation over `/live` |
| **Tier 4** | `StatCard` | `frontend/src/components/StatCard.jsx` | Telemetry visualization card consuming modular traces |
| **Tier 4** | `LiveMap` | `frontend/src/components/LiveMap.jsx` | Real-time MapLibre GL emergency coordinate mapping |

---

## 3. Top Architectural Communities

Graphify groups connected symbols into clustered communities via Leiden community detection:

1. **Authentication & Identity (`Community 0`):** JWT token generation, password hashing, and user profile lifecycle.
2. **Device Identity & Cryptographic Auth (`Community 1`):** Ed25519 signature checks, authority keys, and nonces.
3. **Emergency Coordination & Sessions (`Community 2`):** Incident workflows, 6-hour bounded replay, and status escalation.
4. **Hardware Firmware & Drivers (`Community 3`):** ESP-IDF FreeRTOS drivers, I2C sensor reading, and LoRa transmission.
5. **Rescue Web Dashboard (`Community 21`):** React 19 monitoring interface and real-time subscription panels.

---

## 4. Querying the Knowledge Graph Locally

For developers and AI agents working in the repository:

```bash
# Broad BFS query across codebase relationships
graphify query "How does Ed25519 device authentication work?"

# Shortest path between two architectural concepts
graphify path "devicePairingService" "Device"

# Detailed explanation of a specific symbol
graphify explain "emergencySessionService"
```
