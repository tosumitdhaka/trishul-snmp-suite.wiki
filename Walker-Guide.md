# Walker Guide

Complete guide to querying SNMP devices.

## Overview

Walker queries SNMP devices using GET/GETNEXT/GETBULK operations with automatic MIB resolution.

**Use cases:**
- Query routers, switches, servers
- Bulk data collection
- Test SNMP agent responses
- Export data for analysis

## Quick Start

1. Go to **Walker** page
2. Enter target device details
3. Click **Walk**
4. View results with resolved names
5. Export to JSON/CSV

## Basic Walk

**Example: Walk system group**

```
Host: 192.168.1.1
Port: 161
Community: public
Version: 2c
OID: 1.3.6.1.2.1.1
```

Click **Walk** → See results:
```
SNMPv2-MIB::sysDescr.0 = "Cisco IOS Software"
SNMPv2-MIB::sysObjectID.0 = 1.3.6.1.4.1.9.1.1
SNMPv2-MIB::sysUpTime.0 = 123456789
...
```

## Parameters

### Host
- **IP address:** `192.168.1.1`
- **Hostname:** `router.example.com`
- **Localhost:** `127.0.0.1` (for simulator)

### Port
- **Default:** `161`
- **Simulator:** `1061`
- **Custom:** Any UDP port

### Community
- **Default:** `public`
- **Read-only:** `public`
- **Read-write:** `private` (not used for walks)

### Version
- **v1:** SNMPv1 (older devices)
- **v2c:** SNMPv2c (recommended, supports GETBULK)

### OID
- **Full tree:** `1.3.6.1.2.1` (entire MIB-II)
- **System:** `1.3.6.1.2.1.1`
- **Interfaces:** `1.3.6.1.2.1.2`
- **Specific:** `1.3.6.1.2.1.2.2.1.2` (ifDescr)

## Common OIDs to Walk

### System Information
```
# System group
1.3.6.1.2.1.1

# Includes: sysDescr, sysUpTime, sysContact, sysName, sysLocation
```

### Interface Statistics
```
# All interfaces
1.3.6.1.2.1.2

# Interface descriptions
1.3.6.1.2.1.2.2.1.2

# Interface speeds
1.3.6.1.2.1.2.2.1.5

# Interface status
1.3.6.1.2.1.2.2.1.8
```

### IP Information
```
# IP group
1.3.6.1.2.1.4

# IP addresses
1.3.6.1.2.1.4.20.1.1

# Routing table
1.3.6.1.2.1.4.21
```

### SNMP Statistics
```
# SNMP group
1.3.6.1.2.1.11
```

## Results

### Resolved Names
OIDs automatically resolved using loaded MIBs:
- `1.3.6.1.2.1.1.1.0` → `SNMPv2-MIB::sysDescr.0`

### Raw OIDs
If MIB not loaded, shows numeric:
- `1.3.6.1.4.1.9.2.1.1.0` (Cisco-specific)

**Solution:** Upload vendor MIB (e.g., CISCO-SMI)

## Export Data

### JSON Export
```
{
  "walk_results": [
    {
      "oid": "1.3.6.1.2.1.1.1.0",
      "name": "SNMPv2-MIB::sysDescr.0",
      "value": "Linux 5.10.0",
      "type": "OctetString"
    },
    ...
  ],
  "metadata": {
    "host": "192.168.1.1",
    "timestamp": "2026-02-10T10:30:00Z",
    "total_oids": 42
  }
}
```

**Use cases:**
- API integration
- Automated processing
- Database import

### CSV Export
```
OID,Name,Value,Type
1.3.6.1.2.1.1.1.0,SNMPv2-MIB::sysDescr.0,Linux 5.10.0,OctetString
1.3.6.1.2.1.1.3.0,SNMPv2-MIB::sysUpTime.0,123456,TimeTicks
...
```

**Use cases:**
- Excel analysis
- Reporting
- Bulk processing

## Walk History

**Automatic history:**
- Last 10 walks saved
- Click to re-run
- Shows timestamp, host, OID count

**Clear history:**
- Click **Clear History**
- Removes all saved walks

## Advanced Usage

### Walk Specific Table Column

**Example: Get all interface descriptions**
```
OID: 1.3.6.1.2.1.2.2.1.2
```

Result:
```
IF-MIB::ifDescr.1 = "eth0"
IF-MIB::ifDescr.2 = "eth1"
IF-MIB::ifDescr.3 = "lo"
```

### Walk Vendor-Specific OIDs

**Example: Cisco CPU**
```
OID: 1.3.6.1.4.1.9.2.1
```

**Note:** Upload CISCO-SMI MIB for name resolution

### Compare Multiple Devices

1. Walk device 1 → Export JSON
2. Walk device 2 → Export JSON
3. Compare files externally

## Integration with MIB Browser

**From Browser to Walker:**
1. Browse to OID in MIB Browser
2. Click **Walk this OID**
3. Walker opens with OID pre-filled
4. Enter target and walk

## Performance Tips

**Large walks:**
- Use specific OID (not `1.3.6.1`)
- Use v2c (GETBULK faster than v1)
- Increase timeout for slow devices

**Timeout issues:**
- Start with small OID (e.g., `1.3.6.1.2.1.1`)
- Check network connectivity
- Verify SNMP enabled on device

## Troubleshooting

**Timeout errors:**
- Verify device reachable: `ping <host>`
- Check SNMP enabled on device
- Verify community string
- Try v1 instead of v2c
- Check firewall (UDP 161)

**Empty results:**
- Verify OID exists on device
- Try walking `1.3.6.1.2.1.1` (always exists)
- Check community string (case-sensitive)

**No name resolution:**
- Upload required MIBs
- Check MIB Manager for loaded MIBs
- Use numeric OIDs if MIB unavailable

**Partial results:**
- Device may not implement full MIB
- Some OIDs may be access-denied
- Check device documentation

## Security Notes

⚠️ **Community strings:**
- Transmitted in plaintext
- Use read-only community
- Don't use on untrusted networks

⚠️ **SNMPv3 recommended for production** (coming in v1.3.0)

## Next Steps

- [MIB Browser Guide](MIB-Browser-Guide) - Find OIDs to walk
- [SNMP Simulator Guide](SNMP-Simulator-Guide) - Test without devices
- [Trap Manager Guide](Trap-Manager-Guide) - Work with traps
