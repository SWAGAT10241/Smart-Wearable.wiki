# Community 11

> 17 nodes

## Key Concepts

- **app.js** (24 connections) — `backend/app.js`
- **socketManager.js** (9 connections) — `backend/realtime/socketManager.js`
- **broadcast()** (2 connections) — `backend/realtime/socketManager.js`
- **initWebSocket()** (2 connections) — `backend/realtime/socketManager.js`
- **errorHandler.js** (2 connections) — `backend/middleware/errorHandler.js`
- **notFoundHandler.js** (2 connections) — `backend/middleware/notFoundHandler.js`
- **apiLimiter** (2 connections) — `backend/middleware/rateLimiter.js`
- **clients** (2 connections) — `backend/realtime/socketManager.js`
- **origin()** (1 connections) — `backend/app.js`
- **errorHandler()** (1 connections) — `backend/middleware/errorHandler.js`
- **notFoundHandler()** (1 connections) — `backend/middleware/notFoundHandler.js`
- **http** (1 connections) — `http`
- **cors** (1 connections) — `backend/app.js`
- **express** (1 connections) — `backend/app.js`
- **helmet** (1 connections) — `backend/app.js`
- **passport** (1 connections) — `backend/app.js`
- **{ WebSocketServer }** (1 connections) — `backend/realtime/socketManager.js`

## Relationships

- [Community 8](Community_8) (6 shared connections)
- [Community 31](Community_31) (5 shared connections)
- [Community 7](Community_7) (3 shared connections)
- [Community 28](Community_28) (1 shared connections)
- [Community 14](Community_14) (1 shared connections)
- [Community 19](Community_19) (1 shared connections)
- [Community 27](Community_27) (1 shared connections)

## Source Files

- `backend/app.js`
- `backend/middleware/errorHandler.js`
- `backend/middleware/notFoundHandler.js`
- `backend/middleware/rateLimiter.js`
- `backend/realtime/socketManager.js`
- `http`

## Audit Trail

- EXTRACTED: 34 (94%)
- INFERRED: 2 (6%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index) to navigate.*