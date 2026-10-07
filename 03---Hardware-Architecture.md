# Hardware Architecture

## Hardware Overview

The SWAAS wearable is designed as a compact IoT safety device capable of collecting health, environmental, motion, and location telemetry.

### Wearable

The primary wearable controller is:

```text
ESP32-S3
```

The wearable is responsible for:

- Sensor acquisition.
- Data processing.
- Device identification.
- Telemetry packaging.
- Long-range communication.
- Local safety-event detection.
- Communication fallback handling.

---

## Sensor Layer

The planned/implemented sensor architecture includes:

### Health Sensors

MAX3010x-class sensors are used for measurements such as:

- Heart rate.
- SpO₂.

### Motion Sensors

Motion/IMU data supports:

- Movement analysis.
- Fall detection.
- Activity context.

### Environmental Sensors

Environmental telemetry can include parameters such as:

- Temperature.
- Humidity.
- Pressure.

### GNSS

GNSS/GPS provides:

- Latitude.
- Longitude.
- Location timestamps.

---

## Long-Range Communication

LoRa is used for long-range wearable communication.

The conceptual flow is:

```text
Wearable
   │
   │ LoRa
   ▼
LoRa Gateway
   │
   │ Internet / Local Network
   ▼
SWAAS Backend
```

This allows the wearable communication layer to remain independent of the user's smartphone network in suitable deployments.

---

## Gateway

The gateway receives LoRa telemetry and performs gateway-side processing such as:

- Receiving packets.
- Validating payloads.
- Buffering data.
- Forwarding telemetry.
- Handling network availability.

The gateway architecture is designed to support network fallback.

---

## Telemetry Payload

The wearable can package telemetry into a compact representation containing fields conceptually representing:

```text
heart rate
SpO2
temperature
pressure
humidity
latitude
longitude
status
fall state
timestamp
```

The final production payload format should remain versioned so that firmware and backend changes can be introduced safely.

---

## Hardware Development Status

Hardware integration remains an engineering workstream.

The software architecture therefore supports simulated/device-originated telemetry while physical hardware validation is completed separately.

Hardware-in-the-loop testing should be treated as a separate validation stage from backend unit testing.