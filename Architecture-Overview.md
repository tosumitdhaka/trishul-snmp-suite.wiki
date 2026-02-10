# Architecture Overview

Complete technical architecture of Trishul-SNMP.

## System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                      Web Browser (Port 8080)                        │
│                                                                     │
│  ┌──────────┐ ┌──────────┐ ┌───────┐ ┌──────┐ ┌────────┐ ┌─────┐    │
│  │Dashboard │ │Simulator │ │Walker │ │Traps │ │Browser │ │MIBs │    │
│  └──────────┘ └──────────┘ └───────┘ └──────┘ └────────┘ └─────┘    │
└────────────────────────────┬────────────────────────────────────────┘
                             │ HTTP
                             │
              ┌──────────────▼──────────────┐
              │   Nginx (Frontend)          │
              │   • Serves static files     │
              │   • Reverse proxy to API    │
              └──────────────┬──────────────┘
                             │ REST API
                             │
┌────────────────────────────▼────────────────────────────────────────┐
│                  FastAPI Backend (Port 8000)                        │
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                      API Endpoints                            │  │
│  │  /api/simulator/*  /api/walker/*   /api/traps/*               │  │
│  │  /api/mibs/*       /api/browser/*  /api/settings/*            │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    Service Layer                              │  │
│  │                                                               │  │
│  │  ┌─────────────────────────────────────────────────────────┐  │  │
│  │  │              MIB Service (pysmi/pysnmp)                 │  │  │
│  │  │  • Parse & validate MIB files                           │  │  │
│  │  │  • Check syntax & dependencies                          │  │  │
│  │  │  • Build OID tree (module/hierarchy views)              │  │  │
│  │  │  • Resolve OID names ↔ numeric OIDs                     │  │  │
│  │  │  • Enumerate traps (24: 19 loaded + 5 system)           │  │  │
│  │  │  • Search & filter (name, OID, type, module)            │  │  │
│  │  └─────────────────────────────────────────────────────────┘  │  │
│  │                                                               │  │
│  │  ┌─────────────────────────────────────────────────────────┐  │  │
│  │  │              SNMP Service (pysnmp)                      │  │  │
│  │  │  • Simulator: Test SNMP agent responses                 │  │  │
│  │  │  • Walker: Test SNMP client queries                     │  │  │
│  │  │  • Trap Sender: Send test traps (client)                │  │  │
│  │  │  • Trap Receiver: Receive test traps (server)           │  │  │
│  │  └─────────────────────────────────────────────────────────┘  │  │
│  │                                                               │  │
│  │  ┌─────────────────────────────────────────────────────────┐  │  │
│  │  │              Auth Service                               │  │  │
│  │  │  • Session management (token-based)                     │  │  │
│  │  │  • User authentication                                  │  │  │
│  │  └─────────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    SNMP Network Layer                         │  │
│  │                                                               │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │  │
│  │  │Simulator │  │  Sender  │  │ Receiver │  │  Walker  │       │  │
│  │  │  (SVR)   │  │  (CLI)   │  │  (SVR)   │  │  (CLI)   │       │  │
│  │  │UDP: 1061 │  │ Dynamic  │  │UDP: 1162 │  │ Dynamic  │       │  │
│  │  │          │  │          │  │          │  │          │       │  │
│  │  │Test SNMP │  │Send test │  │Receive   │  │Test SNMP │       │  │
│  │  │agent     │  │traps to  │  │test traps│  │queries   │       │  │
│  │  │responses │  │dev/test  │  │from dev/ │  │to dev/   │       │  │
│  │  │          │  │targets   │  │test env  │  │test env  │       │  │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘       │  │
│  │       │             │             │             │             │  │
│  └───────┼─────────────┼─────────────┼─────────────┼─────────────┘  │
│          │             │             │             │                │
│  ┌───────▼─────────────▼─────────────▼─────────────▼─────────────┐  │
│  │              Data Storage (Docker Volume)                     │  │
│  │  /app/data/                                                   │  │
│  │    ├── mibs/           (MIB files for validation)             │  │
│  │    ├── sessions.json   (Auth tokens)                          │  │
│  │    └── settings.json   (User config)                          │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
└───────────────────────────┬─────────────────────────────────────────┘
                            │ SNMP Protocol (UDP)
                            │ Host Network Mode
                            │
             ┌──────────────┴──────────────┐
             │                             │
     ┌───────▼────────┐           ┌────────▼────────┐
     │ Test SNMP      │           │  Test Trap      │
     │ Clients/Agents │           │  Receivers      │
     │ (Dev/Test Env) │           │  (Dev/Test Env) │
     │                │           │                 │
     │ • Your NMS     │           │ • Your NMS      │
     │ • Custom apps  │           │ • Trap parsers  │
     │ • Test devices │           │ • Log servers   │
     │ • Simulators   │           │ • Test apps     │
     └────────────────┘           └─────────────────┘
```

## Technology Stack

### Frontend
- **Nginx 1.25** - Web server and reverse proxy
- **HTML5/CSS3** - Semantic markup and modern styling
- **JavaScript (ES6+)** - Vanilla JS, no frameworks
- **Bootstrap 5.3** - Responsive UI components
- **Font Awesome 6** - Icons
- **SessionStorage** - Client-side state persistence

### Backend
- **Python 3.11** - Core language
- **FastAPI 0.104** - REST API framework
- **pysnmp 4.4** - SNMP protocol implementation
- **pysmi 1.1** - MIB parser and compiler
- **Uvicorn** - ASGI server
- **asyncio** - Asynchronous operations

### Infrastructure
- **Docker 20.10+** - Containerization
- **Docker Compose 2.0+** - Multi-container orchestration
- **Host Network Mode** - Direct network access for SNMP
- **Docker Volumes** - Data persistence

## Component Details

### 1. Frontend (Nginx Container)

**Purpose:** Serve static files and proxy API requests

**Structure:**
```
frontend/
├── html/
│   ├── index.html          # Dashboard
│   ├── simulator.html      # Simulator UI
│   ├── walker.html         # Walker UI
│   ├── traps.html          # Trap Manager UI
│   ├── mibs.html           # MIB Manager UI
│   ├── browser.html        # MIB Browser UI
│   └── settings.html       # Settings UI
├── css/
│   └── style.css           # Custom styles
├── js/
│   ├── common.js           # Shared utilities
│   ├── simulator.js        # Simulator logic
│   ├── walker.js           # Walker logic
│   ├── traps.js            # Trap logic
│   ├── mibs.js             # MIB Manager logic
│   └── browser.js          # MIB Browser logic
└── nginx.conf              # Nginx configuration
```

**Key Features:**
- Single Page Applications (SPAs)
- Client-side routing
- State persistence via SessionStorage
- Responsive design (mobile-friendly)

**Nginx Configuration:**
```
server {
    listen 8080;
    root /usr/share/nginx/html;
    
    # Serve static files
    location / {
        try_files $uri $uri/ /index.html;
    }
    
    # Proxy API requests
    location /api/ {
        proxy_pass http://localhost:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

---

### 2. Backend (FastAPI Container)

**Purpose:** REST API, SNMP operations, MIB management

**Structure:**
```
backend/
├── main.py                 # FastAPI app entry point
├── routers/
│   ├── simulator.py        # Simulator endpoints
│   ├── walker.py           # Walker endpoints
│   ├── traps.py            # Trap endpoints
│   ├── mibs.py             # MIB endpoints
│   ├── browser.py          # Browser endpoints
│   └── auth.py             # Auth endpoints
├── services/
│   ├── mib_service.py      # MIB parsing/validation
│   ├── snmp_service.py     # SNMP operations
│   └── auth_service.py     # Authentication
├── models/
│   ├── requests.py         # Request schemas
│   └── responses.py        # Response schemas
├── utils/
│   ├── oid_resolver.py     # OID name resolution
│   └── cache.py            # In-memory caching
└── data/                   # Persistent data (volume)
    ├── mibs/               # MIB files
    ├── sessions.json       # Auth sessions
    └── settings.json       # User settings
```

**Key Features:**
- Async/await for non-blocking I/O
- Automatic API documentation (Swagger/ReDoc)
- Request validation with Pydantic
- In-memory caching (60s TTL)
- Session-based authentication

---

### 3. MIB Service

**Purpose:** Parse, validate, and manage MIB files

**Core Functions:**

**MIB Parsing:**
```
from pysmi.reader import FileReader
from pysmi.searcher import StubSearcher
from pysnmp.smi import builder, view

class MibService:
    def __init__(self):
        self.mib_builder = builder.MibBuilder()
        self.mib_builder.addMibSources(
            FileReader('/app/data/mibs')
        )
        self.mib_view = view.MibViewController(self.mib_builder)
    
    def load_mib(self, module_name):
        """Load MIB with automatic dependency resolution"""
        self.mib_builder.loadModules(module_name)
```

**OID Resolution:**
```
def resolve_oid(self, oid):
    """Convert numeric OID to name"""
    # 1.3.6.1.2.1.1.1.0 → SNMPv2-MIB::sysDescr.0
    obj_identity = ObjectIdentity(oid)
    obj_identity.resolveWithMib(self.mib_view)
    return str(obj_identity)
```

**Tree Building:**
```
def build_tree(self, root_oid, depth):
    """Build OID tree with configurable depth"""
    tree = self._get_node(root_oid)
    if depth > 0:
        tree['children'] = [
            self.build_tree(child_oid, depth - 1)
            for child_oid in self._get_children(root_oid)
        ]
    return tree
```

**Caching Strategy:**
```
class MibService:
    def __init__(self):
        self._trap_cache = None
        self._trap_cache_time = 0
        self._trap_cache_ttl = 60  # seconds
    
    def list_traps(self):
        """List traps with 60s cache"""
        if self._is_cache_valid():
            return self._trap_cache
        
        traps = self._build_trap_list()
        self._update_cache(traps)
        return traps
```

---

### 4. SNMP Service

**Purpose:** SNMP protocol operations

**Simulator (Server):**
```
from pysnmp.entity import engine, config
from pysnmp.carrier.asyncore.dgram import udp

class SnmpSimulator:
    def start(self, port=1061, oids={}):
        """Start SNMP agent"""
        self.snmp_engine = engine.SnmpEngine()
        
        # Configure transport
        config.addTransport(
            self.snmp_engine,
            udp.domainName,
            udp.UdpTransport().openServerMode(('0.0.0.0', port))
        )
        
        # Add OIDs
        for oid, value in oids.items():
            self._add_oid(oid, value)
        
        # Start listening
        self.snmp_engine.transportDispatcher.jobStarted(1)
        self.snmp_engine.transportDispatcher.runDispatcher()
```

**Walker (Client):**
```
from pysnmp.hlapi import *

class SnmpWalker:
    def walk(self, host, community, oid):
        """Execute SNMP walk"""
        results = []
        
        for (errorIndication, errorStatus, errorIndex, varBinds) in nextCmd(
            SnmpEngine(),
            CommunityData(community),
            UdpTransportTarget((host, 161)),
            ContextData(),
            ObjectType(ObjectIdentity(oid)),
            lexicographicMode=False
        ):
            if errorIndication or errorStatus:
                raise Exception(f"SNMP error: {errorIndication or errorStatus}")
            
            for varBind in varBinds:
                results.append({
                    'oid': str(varBind[0]),
                    'value': str(varBind[1])
                })
        
        return results
```

**Trap Sender (Client):**
```
from pysnmp.hlapi import *

class TrapSender:
    def send(self, target, port, trap_oid, varbinds):
        """Send SNMP trap"""
        sendNotification(
            SnmpEngine(),
            CommunityData('public'),
            UdpTransportTarget((target, port)),
            ContextData(),
            'trap',
            NotificationType(ObjectIdentity(trap_oid)).addVarBinds(
                *[(ObjectIdentity(vb['oid']), vb['value']) for vb in varbinds]
            )
        )
```

**Trap Receiver (Server):**
```
from pysnmp.entity import engine, config
from pysnmp.carrier.asyncore.dgram import udp
from pysnmp.entity.rfc3413 import ntfrcv

class TrapReceiver:
    def start(self, port=1162):
        """Start trap receiver"""
        self.snmp_engine = engine.SnmpEngine()
        
        # Configure transport
        config.addTransport(
            self.snmp_engine,
            udp.domainName,
            udp.UdpTransport().openServerMode(('0.0.0.0', port))
        )
        
        # Register callback
        ntfrcv.NotificationReceiver(self.snmp_engine, self._trap_callback)
        
        # Start listening
        self.snmp_engine.transportDispatcher.jobStarted(1)
        self.snmp_engine.transportDispatcher.runDispatcher()
    
    def _trap_callback(self, snmpEngine, stateReference, contextEngineId,
                       contextName, varBinds, cbCtx):
        """Handle received trap"""
        trap_data = {
            'timestamp': datetime.now().isoformat(),
            'source': snmpEngine.msgAndPduDsp.getTransportInfo(stateReference)[1][0],
            'varbinds': [(str(name), str(val)) for name, val in varBinds]
        }
        self._store_trap(trap_data)
```

---

### 5. Data Flow

**SNMP Walk Flow:**
```
1. User enters target in Walker UI
2. Frontend sends POST /api/walker/walk
3. Backend validates request
4. SnmpWalker executes SNMP walk
5. MibService resolves OID names
6. Backend returns results
7. Frontend displays with resolved names
8. User exports to JSON/CSV
```

**Trap Send Flow:**
```
1. User selects trap in Trap Library
2. Frontend pre-fills Trap Sender
3. User enters target and clicks Send
4. Frontend sends POST /api/traps/send
5. TrapSender sends SNMP trap
6. Target receives trap
7. Backend returns success
8. Frontend shows confirmation
```

**Trap Receive Flow:**
```
1. User starts receiver
2. Frontend sends POST /api/traps/receiver/start
3. TrapReceiver binds to UDP 1162
4. External device sends trap
5. TrapReceiver callback triggered
6. MibService resolves OID names
7. Trap stored in memory
8. Frontend polls GET /api/traps/receiver/traps
9. Frontend displays trap in real-time
```

**MIB Browse Flow:**
```
1. User expands node in tree
2. Frontend sends GET /api/mibs/browse/tree/oid?root_oid=X&depth=1
3. MibService builds tree (lazy load)
4. Backend returns children nodes
5. Frontend renders children
6. User clicks OID
7. Frontend sends GET /api/mibs/browse/oid/X
8. Backend returns OID details
9. Frontend displays in details panel
```

---

### 6. Network Architecture

**Host Network Mode:**
```
# docker-compose.yml
services:
  backend:
    network_mode: "host"
    ports:
      - "8000:8000"   # API
      - "1061:1061/udp"  # Simulator
      - "1162:1162/udp"  # Trap receiver
```

**Why Host Mode?**
- SNMP uses dynamic UDP ports
- Traps can come from any source port
- Bridge mode would require port mapping for all possible ports
- Host mode gives direct network access

**Trade-offs:**
- ✅ Full SNMP protocol support
- ✅ No port mapping needed
- ❌ Less container isolation
- ❌ Port conflicts possible

---

### 7. Data Persistence

**Docker Volume:**
```
volumes:
  trishul-snmp-data:
    driver: local

services:
  backend:
    volumes:
      - trishul-snmp-data:/app/data
```

**Persisted Data:**
- `/app/data/mibs/` - MIB files
- `/app/data/mibs/.pysnmp/` - Compiled MIBs
- `/app/data/sessions.json` - Auth sessions
- `/app/data/settings.json` - User settings

**Backup/Restore:**
```
# Backup
docker run --rm -v trishul-snmp-data:/data -v $(pwd):/backup \
  alpine tar czf /backup/backup.tar.gz -C /data .

# Restore
docker run --rm -v trishul-snmp-data:/data -v $(pwd):/backup \
  alpine tar xzf /backup/backup.tar.gz -C /data
```

---

### 8. Performance Optimizations

**Backend Caching:**
- Trap list: 60s TTL
- MIB metadata: In-memory
- OID resolution: Cached per session

**Frontend Optimizations:**
- Lazy loading (MIB tree)
- Debounced search (500ms)
- SessionStorage for state
- Minimal DOM updates

**Database:**
- No database (file-based storage)
- JSON for simple data
- In-memory for temporary data

---

### 9. Security Model

**Authentication:**
- Session-based tokens
- Token expiry (24 hours)
- Secure password hashing (bcrypt)

**Authorization:**
- Single admin user (for now)
- Multi-user support planned

**Network Security:**
- SNMPv1/v2c: Plaintext (use in trusted networks only)
- SNMPv3: Coming in v1.3.0 (encrypted)
- HTTPS: Use reverse proxy (nginx, Caddy)

---

### 10. Scalability Considerations

**Current Limitations:**
- Single backend instance
- In-memory trap storage (not persistent)
- No horizontal scaling
- No load balancing

**Future Enhancements:**
- Redis for distributed caching
- PostgreSQL for persistent storage
- Multiple backend instances
- Load balancer (nginx, HAProxy)

---

## Design Decisions

### Why FastAPI?
- ✅ Modern async framework
- ✅ Automatic API docs
- ✅ Type hints and validation
- ✅ High performance
- ✅ Easy to learn

### Why Vanilla JS (No React/Vue)?
- ✅ No build step
- ✅ Faster load times
- ✅ Simpler deployment
- ✅ Easier to contribute
- ✅ Less complexity

### Why Docker Host Network?
- ✅ SNMP requires dynamic ports
- ✅ Traps from any source port
- ✅ Simpler configuration
- ❌ Less isolation (acceptable for dev/test)

### Why No Database?
- ✅ Simpler deployment
- ✅ No migration scripts
- ✅ Faster startup
- ✅ Sufficient for use case
- ❌ Limited scalability (acceptable for dev/test)

---

## Next Steps

- [API Reference](API-Reference) - REST API documentation
- [Development Setup](Development-Setup) - Local development guide
- [Contributing](../blob/main/CONTRIBUTING.md) - How to contribute
