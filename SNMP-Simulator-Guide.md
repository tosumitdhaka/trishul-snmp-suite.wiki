# SNMP Simulator Guide

Complete guide to testing SNMP agents.

## Overview

Simulator runs an SNMP agent on **UDP 1061** that responds to GET/GETNEXT/GETBULK queries.

**Use cases:**
- Test SNMP clients without real hardware
- Simulate device responses for NMS development
- Create test scenarios with custom OID values
- Integration testing

## Quick Start

1. Go to **Simulator** page
2. Click **Add OID**
3. Enter OID, value, type
4. Click **Start Simulator**
5. Query from client: `snmpget -v2c -c public 127.0.0.1:1061 1.3.6.1.2.1.1.1.0`

## Adding OIDs

### Basic OID

**Example: System Description**
- OID: `1.3.6.1.2.1.1.1.0`
- Value: `Linux Router v2.4`
- Type: `OctetString`

### Common System OIDs

```
# sysDescr
1.3.6.1.2.1.1.1.0 = "Test Device v1.0"

# sysObjectID
1.3.6.1.2.1.1.2.0 = "1.3.6.1.4.1.8072.3.2.10"

# sysUpTime (hundredths of seconds)
1.3.6.1.2.1.1.3.0 = 123456

# sysContact
1.3.6.1.2.1.1.4.0 = "admin@example.com"

# sysName
1.3.6.1.2.1.1.5.0 = "test-router-01"

# sysLocation
1.3.6.1.2.1.1.6.0 = "Data Center 1"
```

### Data Types

| Type | Description | Example |
|------|-------------|---------|
| **Integer** | 32-bit integer | `42`, `-100` |
| **OctetString** | Text string | `"Hello World"` |
| **ObjectIdentifier** | OID | `1.3.6.1.2.1.1` |
| **IpAddress** | IPv4 address | `192.168.1.1` |
| **Counter32** | 32-bit counter | `1234567` |
| **Gauge32** | 32-bit gauge | `85` |
| **TimeTicks** | Time (1/100s) | `12345` |
| **Counter64** | 64-bit counter | `9876543210` |

## Simulator Controls

### Start Simulator
- Binds to UDP 1061
- Loads all configured OIDs
- Status: "Running"

### Stop Simulator
- Unbinds from port
- Keeps OID configuration
- Status: "Stopped"

### Clear OIDs
- Removes all OIDs
- Stops simulator if running
- Resets to empty state

## Testing the Simulator

### Using Net-SNMP Tools

**GET single OID:**
```
snmpget -v2c -c public 127.0.0.1:1061 1.3.6.1.2.1.1.1.0
```

**WALK subtree:**
```
snmpwalk -v2c -c public 127.0.0.1:1061 1.3.6.1.2.1.1
```

**GETBULK (v2c only):**
```
snmpbulkget -v2c -c public 127.0.0.1:1061 1.3.6.1.2.1.1
```

### Using Trishul Walker

1. Go to **Walker** page
2. Enter:
   - Host: `127.0.0.1`
   - Port: `1061`
   - Community: `public`
   - OID: `1.3.6.1.2.1.1`
3. Click **Walk**

### Using Python

```
from pysnmp.hlapi import *

result = getCmd(
    SnmpEngine(),
    CommunityData('public'),
    UdpTransportTarget(('127.0.0.1', 1061)),
    ContextData(),
    ObjectType(ObjectIdentity('1.3.6.1.2.1.1.1.0'))
)

errorIndication, errorStatus, errorIndex, varBinds = next(result)

if not errorIndication and not errorStatus:
    for varBind in varBinds:
        print(f'{varBind[0]} = {varBind[1]}')
```

## Advanced Scenarios

### Simulate Interface Table

```
# ifNumber
1.3.6.1.2.1.2.1.0 = 2

# Interface 1
1.3.6.1.2.1.2.2.1.1.1 = 1  # ifIndex
1.3.6.1.2.1.2.2.1.2.1 = "eth0"  # ifDescr
1.3.6.1.2.1.2.2.1.5.1 = 1000000000  # ifSpeed (1Gbps)
1.3.6.1.2.1.2.2.1.8.1 = 1  # ifOperStatus (up)

# Interface 2
1.3.6.1.2.1.2.2.1.1.2 = 2
1.3.6.1.2.1.2.2.1.2.2 = "eth1"
1.3.6.1.2.1.2.2.1.5.2 = 100000000  # 100Mbps
1.3.6.1.2.1.2.2.1.8.2 = 2  # ifOperStatus (down)
```

### Simulate CPU/Memory

```
# CPU usage (percentage)
1.3.6.1.4.1.2021.11.9.0 = 45

# Memory total (KB)
1.3.6.1.4.1.2021.4.5.0 = 8388608

# Memory available (KB)
1.3.6.1.4.1.2021.4.6.0 = 4194304
```

### Simulate Errors

**Return no data:**
- Don't add OID to simulator
- Query returns "No Such Object"

**Simulate timeout:**
- Stop simulator
- Query times out

## Persistence

**OID configuration persists:**
- ✅ Across simulator start/stop
- ✅ Across page refreshes
- ❌ NOT across container restarts (use volumes)

**To save permanently:**
1. Export OID list (future feature)
2. Or use Docker volume for `/app/data`

## Limitations

- **SNMPv1/v2c only** (v3 coming in v1.3.0)
- **Single community:** `public` (hardcoded)
- **Read-only:** No SET support
- **No traps:** Use Trap Sender separately
- **Single instance:** One simulator per backend

## Troubleshooting

**Simulator won't start:**
- Check port 1061 free: `sudo lsof -i :1061`
- Check logs: `docker logs trishul-snmp-backend`

**Queries timeout:**
- Verify simulator status: "Running"
- Check firewall: `sudo ufw allow 1061/udp`
- Test locally first: `127.0.0.1:1061`

**OIDs not responding:**
- Verify OID added correctly
- Check OID syntax (no trailing spaces)
- Try GET before WALK

**Wrong data type:**
- Check type matches expected (Integer vs OctetString)
- Some clients strict about types

## Next Steps

- [Walker Guide](Walker-Guide) - Query the simulator
- [Trap Manager Guide](Trap-Manager-Guide) - Send traps
- [MIB Browser Guide](MIB-Browser-Guide) - Find OIDs to simulate
