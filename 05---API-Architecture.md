# API Architecture 

## Base URL

Local development:

```text
http://localhost:3000
```

API prefix:

```text
/api
```

## Authentication

Protected endpoints use:

```http
Authorization: Bearer <JWT>
```

## Authentication API

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register user |
| POST | `/api/auth/login` | Login |
| GET | `/api/auth/me` | Get authenticated user |
| GET | `/api/auth/google` | Start Google OAuth |
| GET | `/api/auth/google/callback` | OAuth callback |
| PATCH | `/api/auth/complete-profile` | Complete profile |

## Device API

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/devices/register` | Register/claim device |
| GET | `/api/devices` | List user's devices |
| GET | `/api/device/:deviceId` | Get device |
| PATCH | `/api/devices/:deviceId` | Rename device |
| PATCH | `/api/devices/:deviceId/status` | Change device status |
| DELETE | `/api/devices/:deviceId` | Unpair device |
| GET | `/api/devices/admin/all` | Admin device management |

## Telemetry API

```http
POST /api/device/readings
```

Used by the wearable/device telemetry pipeline.

A packet may contain:

```text
deviceId
timestamp
heartRate
spo2
temperature
humidity
pressure
latitude
longitude
altitude
satellites
accelerometer
gyroscope
fall information
```

## Vitals API

```text
GET /api/vitals/latest
GET /api/vitals/history
GET /api/vitals/stats
```

## Environment API

```text
GET /api/environment/latest
GET /api/environment/history
GET /api/environment/stats
```

## Location API

```text
GET /api/location/latest
GET /api/location/history
```

## Fall API

```text
GET   /api/falls
GET   /api/falls/latest
PATCH /api/falls/:id
```

## WebSocket

Realtime monitoring uses:

```text
ws://localhost:3000/live
```

Production deployments should use secure WebSockets:

```text
wss://<backend-domain>/live
```

## Health check

```http
GET /
```

Expected response:

```json
{
  "status": "TrailGuard backend running"
}
```

## API design principles

- Authentication is enforced server-side.
- Device ownership is checked server-side.
- Administrative endpoints require explicit authorization.
- API routes should remain independent from frontend implementation details.
- Breaking API changes should be documented before frontend integration.