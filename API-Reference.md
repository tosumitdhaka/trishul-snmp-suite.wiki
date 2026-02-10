# API Reference

Complete REST API documentation.

## Base URL

```
http://localhost:8000/api
```

## Authentication

**Session-based:**
```
POST /api/auth/login
{
  "username": "admin",
  "password": "admin123"
}

Response:
{
  "token": "abc123...",
  "expires": "2026-02-10T12:00:00Z"
}
```

**Use token in headers:**
```
Authorization: Bearer abc123...
```

## Endpoints

### Simulator

**Start simulator:**
```
POST /api/simulator/start
{
  "port": 1061,
  "community": "public",
  "oids": {
    "1.3.6.1.2.1.1.1.0": "Test Device"
  }
}
```

**Stop simulator:**
```
POST /api/simulator/stop
```

**Get status:**
```
GET /api/simulator/status

Response:
{
  "running": true,
  "port": 1061,
  "oid_count": 5
}
```

### Walker

**Execute walk:**
```
POST /api/walker/walk
{
  "host": "192.168.1.1",
  "port": 161,
  "community": "public",
  "version": "2c",
  "oid": "1.3.6.1.2.1.1"
}

Response:
{
  "results": [
    {
      "oid": "1.3.6.1.2.1.1.1.0",
      "name": "SNMPv2-MIB::sysDescr.0",
      "value": "Linux",
      "type": "OctetString"
    }
  ],
  "count": 7,
  "duration": 1.23
}
```

### Traps

**Send trap:**
```
POST /api/traps/send
{
  "target": "192.168.1.100",
  "port": 162,
  "community": "public",
  "version": "2c",
  "trap_oid": "1.3.6.1.6.3.1.1.5.3",
  "varbinds": [
    {
      "oid": "1.3.6.1.2.1.2.2.1.1",
      "value": "1",
      "type": "Integer"
    }
  ]
}
```

**Start receiver:**
```
POST /api/traps/receiver/start
```

**Stop receiver:**
```
POST /api/traps/receiver/stop
```

**Get received traps:**
```
GET /api/traps/receiver/traps

Response:
{
  "traps": [
    {
      "timestamp": "2026-02-10T10:30:00Z",
      "source": "192.168.1.1:54321",
      "trap_oid": "1.3.6.1.6.3.1.1.5.3",
      "trap_name": "IF-MIB::linkDown",
      "varbinds": [...]
    }
  ]
}
```

**List available traps:**
```
GET /api/traps/library

Response:
{
  "traps": [
    {
      "oid": "1.3.6.1.6.3.1.1.5.3",
      "name": "linkDown",
      "module": "IF-MIB",
      "description": "Link down notification",
      "varbinds": [...]
    }
  ]
}
```

### MIBs

**Upload MIB:**
```
POST /api/mibs/upload
Content-Type: multipart/form-data

file: [MIB file]

Response:
{
  "success": true,
  "module": "IF-MIB",
  "objects": 126,
  "traps": 2
}
```

**List MIBs:**
```
GET /api/mibs/list

Response:
{
  "mibs": [
    {
      "module": "IF-MIB",
      "objects": 126,
      "imports": 3,
      "traps": 2
    }
  ]
}
```

**Delete MIB:**
```
DELETE /api/mibs/{module}
```

**Get MIB details:**
```
GET /api/mibs/{module}

Response:
{
  "module": "IF-MIB",
  "description": "Interface MIB",
  "objects": [...],
  "traps": [...],
  "imports": [...]
}
```

### MIB Browser

**Get tree (module view):**
```
GET /api/mibs/browse/tree/module?module=IF-MIB&depth=3

Response:
{
  "module": "IF-MIB",
  "root": {
    "name": "interfaces",
    "oid": "1.3.6.1.2.1.2",
    "children": [...]
  }
}
```

**Get tree (OID view):**
```
GET /api/mibs/browse/tree/oid?root_oid=1.3.6.1.2.1&depth=2

Response:
{
  "oid": "1.3.6.1.2.1",
  "name": "mib-2",
  "children": [...]
}
```

**Search OIDs:**
```
GET /api/mibs/browse/search?q=ifDescr

Response:
{
  "results": [
    {
      "oid": "1.3.6.1.2.1.2.2.1.2",
      "name": "ifDescr",
      "module": "IF-MIB",
      "type": "DisplayString",
      "description": "Interface description"
    }
  ]
}
```

**Get OID details:**
```
GET /api/mibs/browse/oid/1.3.6.1.2.1.2.2.1.2

Response:
{
  "oid": "1.3.6.1.2.1.2.2.1.2",
  "name": "ifDescr",
  "full_name": "IF-MIB::ifDescr",
  "module": "IF-MIB",
  "type": "DisplayString",
  "access": "read-only",
  "status": "current",
  "description": "A textual string...",
  "parent": "1.3.6.1.2.1.2.2.1"
}
```

### Settings

**Get settings:**
```
GET /api/settings
```

**Update settings:**
```
PUT /api/settings
{
  "theme": "dark",
  "timeout": 10
}
```

**Change password:**
```
POST /api/settings/password
{
  "old_password": "admin123",
  "new_password": "newpass123"
}
```

## Error Responses

**400 Bad Request:**
```
{
  "error": "Invalid OID format",
  "details": "OID must start with 1.3.6.1"
}
```

**401 Unauthorized:**
```
{
  "error": "Authentication required",
  "details": "Please login first"
}
```

**404 Not Found:**
```
{
  "error": "MIB not found",
  "details": "IF-MIB is not loaded"
}
```

**500 Internal Server Error:**
```
{
  "error": "Internal server error",
  "details": "Check logs for details"
}
```

## Rate Limiting

**Limits:**
- 100 requests/minute per IP
- 1000 requests/hour per IP

**Headers:**
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1644494400
```

## Interactive Docs

**Swagger UI:**
http://localhost:8000/docs

**ReDoc:**
http://localhost:8000/redoc

## Examples

### Python

```
import requests

# Login
response = requests.post('http://localhost:8000/api/auth/login', json={
    'username': 'admin',
    'password': 'admin123'
})
token = response.json()['token']

# Walk device
response = requests.post('http://localhost:8000/api/walker/walk',
    headers={'Authorization': f'Bearer {token}'},
    json={
        'host': '192.168.1.1',
        'community': 'public',
        'oid': '1.3.6.1.2.1.1'
    }
)
results = response.json()['results']
```

### cURL

```
# Login
curl -X POST http://localhost:8000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin123"}'

# Walk device
curl -X POST http://localhost:8000/api/walker/walk \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"host":"192.168.1.1","community":"public","oid":"1.3.6.1.2.1.1"}'
```

### JavaScript

```
// Login
const response = await fetch('http://localhost:8000/api/auth/login', {
  method: 'POST',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({username: 'admin', password: 'admin123'})
});
const {token} = await response.json();

// Walk device
const walkResponse = await fetch('http://localhost:8000/api/walker/walk', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    host: '192.168.1.1',
    community: 'public',
    oid: '1.3.6.1.2.1.1'
  })
});
const results = await walkResponse.json();
```
