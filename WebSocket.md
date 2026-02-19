# WebSocket API

**Available since:** v1.2.3  
**Endpoint:** `ws://host:8000/api/ws?token=<session_token>`

Real-time server-push for simulator status, trap receiver status, newly received traps, and stats updates. Designed to replace all frontend HTTP polling.

---

## Table of Contents

- [Authentication](#authentication)
- [Connection Flow](#connection-flow)
- [Message Reference](#message-reference)
- [Keepalive](#keepalive)
- [Internal Architecture](#internal-architecture)
- [Testing with wscat](#testing-with-wscat)
- [Frontend Migration Plan](#frontend-migration-plan)

---

## Authentication

Pass the session token (obtained from `POST /api/auth/login`) as a query parameter:

```
ws://localhost:8000/api/ws?token=<session_token>
```

**Get a token first:**

```http
POST /api/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "admin123"
}
```

Response:

```json
{
  "token": "abc123...",
  "expires": "2026-02-10T12:00:00Z"
}
```

If the token is missing or invalid, the server closes the connection immediately with close code `4001`.

---

## Connection Flow

```
Client                          Server
  |                                |
  |-- WS Handshake (?token) -----> |
  |                                |-- Validate token
  |                                |-- Accept / Reject (4001)
  |                                |
  | <-- initial_state ------------ |   snapshot of all current states
  |                                |
  | <-- simulator_status --------- |   on simulator start / stop / metrics tick
  | <-- trap_receiver_status ----- |   on receiver start / stop
  | <-- trap_received ------------ |   on each new incoming SNMP trap
  | <-- stats_update ------------- |   periodic dashboard stats (~5 s)
  |                                |
  |-- ping ----------------------> |   keepalive, every 30 s
  | <-- pong -------------------- |
  |                                |
```

1. **Connect** — client opens a WebSocket with `?token=<token>`.
2. **Initial snapshot** — server immediately pushes `initial_state` with the full current status of all services.
3. **Live events** — server pushes messages as state changes; no client polling needed.
4. **Keepalive** — client must send `ping` at least every 30 seconds to prevent the idle timeout.
5. **Disconnect** — either side may close cleanly at any time.

---

## Message Reference

All messages are JSON objects. Every message has a `type` string field and a `data` object payload.

### Server → Client

#### `initial_state`

Sent immediately on successful connection. Contains a full snapshot of all service states so the UI can render without waiting for individual change events.

```json
{
  "type": "initial_state",
  "data": {
    "simulator": {
      "running": false,
      "port": 1061,
      "community": "public",
      "oid_count": 0,
      "uptime_seconds": 0,
      "request_count": 0,
      "last_activity": null
    },
    "trap_receiver": {
      "running": false,
      "port": 162,
      "community": "public",
      "last_trap_time": null
    },
    "stats": {
      "total_traps_received": 0,
      "last_trap_time": null,
      "top_trap_source": null
    }
  }
}
```

---

#### `simulator_status`

Pushed whenever the simulator starts, stops, restarts, or its runtime metrics change.

```json
{
  "type": "simulator_status",
  "data": {
    "running": true,
    "port": 1061,
    "community": "public",
    "oid_count": 12,
    "uptime_seconds": 347,
    "request_count": 84,
    "last_activity": "2026-02-18T10:22:00Z"
  }
}
```

| Field | Type | Description |
|---|---|---|
| `running` | boolean | Whether the simulator is currently active |
| `port` | integer | UDP port the simulator listens on |
| `community` | string | SNMP community string |
| `oid_count` | integer | Number of OIDs loaded in the current config |
| `uptime_seconds` | integer | Seconds elapsed since last start |
| `request_count` | integer | SNMP requests served since last start |
| `last_activity` | ISO 8601 \| null | Timestamp of the most recent SNMP request |

---

#### `trap_receiver_status`

Pushed whenever the trap receiver starts or stops.

```json
{
  "type": "trap_receiver_status",
  "data": {
    "running": true,
    "port": 162,
    "community": "public",
    "last_trap_time": "2026-02-18T10:15:00Z"
  }
}
```

| Field | Type | Description |
|---|---|---|
| `running` | boolean | Whether the receiver is actively listening |
| `port` | integer | UDP port for incoming traps |
| `community` | string | SNMP community string |
| `last_trap_time` | ISO 8601 \| null | Timestamp of the most recently received trap |

---

#### `trap_received`

Pushed for every new SNMP trap the moment it arrives at the receiver. Structure mirrors the REST `GET /api/traps/receiver/traps` response items.

```json
{
  "type": "trap_received",
  "data": {
    "timestamp": "2026-02-18T10:30:00Z",
    "source": "192.168.1.1:54321",
    "trap_oid": "1.3.6.1.6.3.1.1.5.3",
    "trap_name": "IF-MIB::linkDown",
    "community": "public",
    "version": "2c",
    "varbinds": [
      {
        "oid": "1.3.6.1.2.1.2.2.1.1",
        "name": "IF-MIB::ifIndex",
        "value": "1",
        "type": "Integer"
      }
    ]
  }
}
```

---

#### `stats_update`

Broadcast approximately every 5 seconds when at least one client is connected. Drives the dashboard summary cards.

```json
{
  "type": "stats_update",
  "data": {
    "total_traps_received": 42,
    "last_trap_time": "2026-02-18T10:30:00Z",
    "top_trap_source": "192.168.1.1",
    "simulator_running": true,
    "trap_receiver_running": true
  }
}
```

---

#### `error`

Sent when a client message is malformed or an internal error occurs.

```json
{
  "type": "error",
  "data": {
    "code": "AUTH_EXPIRED",
    "message": "Session token has expired. Please re-authenticate."
  }
}
```

| Code | When |
|---|---|
| `AUTH_EXPIRED` | Token has expired mid-session; client should re-login |
| `UNKNOWN_TYPE` | Client sent an unrecognised message `type` |
| `INTERNAL_ERROR` | Unexpected server-side error |

---

### Client → Server

#### `ping`

Keepalive heartbeat. Must be sent at least every **30 seconds**.

```json
{ "type": "ping" }
```

Server replies:

```json
{ "type": "pong", "ts": "2026-02-18T10:30:01Z" }
```

---

## Keepalive

The server closes idle connections after **60 seconds** of no messages. Send a `ping` every **30 seconds** to stay connected.

```javascript
const ws = new WebSocket(`ws://localhost:8000/api/ws?token=${token}`);

const keepalive = setInterval(() => {
  if (ws.readyState === WebSocket.OPEN) {
    ws.send(JSON.stringify({ type: 'ping' }));
  }
}, 30_000);

ws.addEventListener('close', () => clearInterval(keepalive));
```

For production use, implement **exponential back-off reconnection** in case the server restarts:

```javascript
function connectWS(token, attempt = 0) {
  const ws = new WebSocket(`ws://localhost:8000/api/ws?token=${token}`);

  ws.addEventListener('open', () => { attempt = 0; });

  ws.addEventListener('close', (event) => {
    if (event.code === 4001) return; // auth failure — do not retry
    const delay = Math.min(1000 * 2 ** attempt, 30_000);
    setTimeout(() => connectWS(token, attempt + 1), delay);
  });

  return ws;
}
```

---

## Internal Architecture

```
┌────────────────────────────────────────────────────────┐
│                     FastAPI Backend                    │
│                                                        │
│  ┌─────────────────┐     ┌──────────────────────────┐  │
│  │   WS Manager    │     │      Event Bus / Hooks   │  │
│  │  (per-session   │ <── │                          │  │
│  │   connection    │     │  • SimulatorService       │  │
│  │   registry)     │     │  • TrapReceiverService    │  │
│  └────────┬────────┘     │  • StatsCollector         │  │
│           │              └──────────────────────────┘  │
│  ┌────────▼──────────────────────────────────────────┐ │
│  │   GET /api/ws  (WebSocket endpoint)               │ │
│  │   • Auth via ?token query param                   │ │
│  │   • Sends initial_state on connect                │ │
│  │   • Broadcasts events to all active clients       │ │
│  │   • Handles ping → pong                           │ │
│  └───────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────┘
```

- **WS Manager** maintains a live set of `WebSocket` connection objects keyed by session token.
- **Event Bus / Hooks** integrates with `SimulatorService`, `TrapReceiverService`, and `StatsCollector` to intercept state changes and trigger broadcasts.
- On each **simulator or receiver state change**, the service calls `ws_manager.broadcast(message)` to push to all connected clients.
- On each **new trap**, `TrapReceiverService` calls `ws_manager.broadcast(trap_received_message)` immediately after writing the trap to storage.
- **StatsCollector** runs a background task that calls `ws_manager.broadcast(stats_update_message)` every ~5 seconds when clients are connected.

---

## Testing with wscat

### Install

```bash
npm install -g wscat
```

### 1 — Obtain a session token

```bash
TOKEN=$(curl -s -X POST http://localhost:8000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin123"}' | jq -r '.token')
echo $TOKEN
```

### 2 — Connect and listen

```bash
wscat -c "ws://localhost:8000/api/ws?token=$TOKEN"
```

You will immediately receive an `initial_state` message. Start the simulator or send a trap from another terminal / the UI and watch the push events arrive in real-time.

### 3 — Keepalive ping

Inside the wscat session:

```
> {"type":"ping"}
< {"type":"pong","ts":"2026-02-18T10:31:00Z"}
```

### 4 — Invalid token test

```bash
wscat -c "ws://localhost:8000/api/ws?token=INVALID"
# Connection closed with code 4001
```

---

## Frontend Migration Plan

All polling `setInterval` calls in the frontend should be removed and replaced with WebSocket event handlers.

### Before — polling (current state)

```javascript
// app.js / dashboard.js — polls every 3 s
setInterval(async () => {
  const res = await fetch('/api/simulator/status', { headers });
  updateSimulatorUI(await res.json());
}, 3000);

// traps.js — polls receiver status every 3 s
setInterval(async () => {
  const res = await fetch('/api/traps/receiver/status', { headers });
  updateTrapReceiverUI(await res.json());
}, 3000);
```

### After — WebSocket event-driven

```javascript
// app.js — initialise WebSocket after login
const ws = connectWS(token);

ws.addEventListener('message', (event) => {
  const msg = JSON.parse(event.data);

  switch (msg.type) {
    case 'initial_state':
      updateSimulatorUI(msg.data.simulator);
      updateTrapReceiverUI(msg.data.trap_receiver);
      updateStatsUI(msg.data.stats);
      break;

    case 'simulator_status':
      updateSimulatorUI(msg.data);
      break;

    case 'trap_receiver_status':
      updateTrapReceiverUI(msg.data);
      break;

    case 'trap_received':
      appendTrapRow(msg.data);         // live append to traps table
      incrementTrapCount();            // update dashboard counter
      break;

    case 'stats_update':
      updateStatsUI(msg.data);
      break;

    case 'error':
      if (msg.data.code === 'AUTH_EXPIRED') redirectToLogin();
      break;
  }
});
```

### Migration Checklist

- [ ] Remove `setInterval` polling for simulator status in `app.js` / `dashboard.js`
- [ ] Remove `setInterval` polling for trap receiver status in `traps.js`
- [ ] Remove `setInterval` polling for stats / dashboard metrics
- [ ] Initialise WebSocket connection after successful login in `app.js`
- [ ] Implement `connectWS()` with exponential back-off reconnection
- [ ] Handle `AUTH_EXPIRED` error message → redirect to login
- [ ] Verify `initial_state` correctly seeds all UI components on fresh page load
- [ ] Remove redundant REST status calls that now duplicate WebSocket data

---

*See also: [API Reference](API-Reference.md) · [Trap Manager Guide](Trap-Manager-Guide.md) · [Architecture Overview](Architecture-Overview.md)*
