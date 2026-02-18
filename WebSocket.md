# WebSocket API

**Available since:** v1.2.3  
**Endpoint:** `ws://host/api/ws?token=<session_token>`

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

Pass the session token (obtained from `POST /api/login`) as a query parameter:

