# Trap Manager Guide

Complete guide to sending and receiving SNMP traps.

## Overview

Trap Manager has 3 components:
1. **Trap Sender** (Client) - Send test traps
2. **Trap Receiver** (Server) - Receive traps on UDP 1162
3. **Trap Library** - Browse 24+ available traps

**Use cases:**
- Test NMS trap receivers
- Validate trap format/syntax
- Simulate device alarms
- Integration testing

## Trap Sender

### Quick Send

1. Go to **Traps** → **Trap Sender** tab
2. Enter:
   - Target: `192.168.1.100`
   - Port: `162`
   - Community: `public`
   - Trap OID: `1.3.6.1.6.3.1.1.5.3` (linkDown)
3. Add varbinds (optional)
4. Click **Send Trap**

### Trap Versions

**SNMPv1 Trap:**
- Generic trap type (0-6)
- Specific trap type
- Enterprise OID
- Agent address
- Timestamp

**SNMPv2c Trap (Recommended):**
- Trap OID (notification type)
- Varbinds (additional data)
- Simpler format

### Common Traps

**linkDown (Interface down):**
```
Trap OID: 1.3.6.1.6.3.1.1.5.3
Varbinds:
  - ifIndex: 1
  - ifAdminStatus: 2
  - ifOperStatus: 2
```

**linkUp (Interface up):**
```
Trap OID: 1.3.6.1.6.3.1.1.5.4
Varbinds:
  - ifIndex: 1
  - ifAdminStatus: 1
  - ifOperStatus: 1
```

**coldStart (Device reboot):**
```
Trap OID: 1.3.6.1.6.3.1.1.5.1
Varbinds: (none required)
```

**authenticationFailure:**
```
Trap OID: 1.3.6.1.6.3.1.1.5.5
Varbinds: (none required)
```

### Adding Varbinds

**Varbind = OID + Value**

**Example: Interface index**
```
OID: 1.3.6.1.2.1.2.2.1.1
Value: 1
Type: Integer
```

**Example: Interface description**
```
OID: 1.3.6.1.2.1.2.2.1.2
Value: eth0
Type: OctetString
```

**Add multiple varbinds:**
- Click **Add Varbind**
- Enter OID, value, type
- Repeat for each varbind

### Testing Trap Sender

**Send to local receiver:**
```
Target: 127.0.0.1
Port: 1162
```

**Send to external NMS:**
```
Target: 192.168.1.100
Port: 162
```

**Verify delivery:**
- Check receiver logs
- Check NMS console
- Use tcpdump: `sudo tcpdump -i any port 162 -vv`

## Trap Receiver

### Start Receiver

1. Go to **Traps** → **Trap Receiver** tab
2. Click **Start Receiver**
3. Status: "Listening on UDP 1162"
4. Traps appear in real-time

### Received Trap Display

**Shows:**
- Timestamp
- Source IP:Port
- Trap OID (resolved name)
- Varbinds (with resolved names)
- Raw data (expandable)

**Example:**
```
[2026-02-10 10:30:45] From 192.168.1.1:54321
IF-MIB::linkDown
  IF-MIB::ifIndex = 1
  IF-MIB::ifAdminStatus = down(2)
  IF-MIB::ifOperStatus = down(2)
```

### Auto-Scroll

- New traps appear at top
- Auto-scrolls to latest
- Pause auto-scroll: Click trap

### Clear Traps

- Click **Clear Traps**
- Removes all displayed traps
- Receiver keeps running

### Stop Receiver

- Click **Stop Receiver**
- Unbinds from UDP 1162
- Clears displayed traps

## Trap Library

### Browse Available Traps

1. Go to **Traps** → **Trap Library** tab
2. See 24+ traps from loaded MIBs
3. Filter by module
4. Search by name

### Trap Details

**Click any trap to see:**
- Full name (IF-MIB::linkDown)
- Numeric OID (1.3.6.1.6.3.1.1.5.3)
- Description
- Required varbinds
- Module (IF-MIB, SNMPv2-MIB, etc.)

### Send from Library

1. Click trap in library
2. Click **Send this Trap**
3. Trap Sender opens with:
   - Trap OID pre-filled
   - Varbinds auto-populated
4. Enter target and send

### System vs Loaded MIBs

**System MIBs** (gray badge):
- Built into pysnmp
- SNMPv2-MIB, RMON-MIB, etc.
- Always available

**Loaded MIBs** (blue badge):
- Uploaded via MIB Manager
- Custom/vendor MIBs
- Can be deleted

## Integration with MIB Browser

**From Browser to Trap Sender:**
1. Browse to notification in MIB Browser
2. Filter by type: **Notifications**
3. Click notification
4. Click **Send this Trap**
5. Trap Sender opens with trap pre-filled

## Advanced Usage

### Custom Trap OIDs

**Send vendor-specific trap:**
```
Trap OID: 1.3.6.1.4.1.9.9.41.2.0.1  # Cisco example
Varbinds: (vendor-specific)
```

**Note:** Upload vendor MIB for name resolution

### Multiple Varbinds

**Example: Interface trap with details**
```
Trap OID: 1.3.6.1.6.3.1.1.5.3 (linkDown)

Varbind 1:
  OID: 1.3.6.1.2.1.2.2.1.1  # ifIndex
  Value: 2
  Type: Integer

Varbind 2:
  OID: 1.3.6.1.2.1.2.2.1.2  # ifDescr
  Value: eth1
  Type: OctetString

Varbind 3:
  OID: 1.3.6.1.2.1.2.2.1.8  # ifOperStatus
  Value: 2  # down
  Type: Integer
```

### Trap Flooding (Testing)

**Send multiple traps:**
1. Configure trap
2. Click **Send Trap** repeatedly
3. Or use script:

```
for i in {1..100}; do
  curl -X POST http://localhost:8000/api/traps/send \
    -H "Content-Type: application/json" \
    -d '{"target":"127.0.0.1","port":1162,"trap_oid":"1.3.6.1.6.3.1.1.5.1"}'
  sleep 1
done
```

## Troubleshooting

**Traps not received:**
- Verify receiver running (status: "Listening")
- Check port 1162 free: `sudo lsof -i :1162`
- Check firewall: `sudo ufw allow 1162/udp`
- Verify target IP:port correct
- Test locally first: `127.0.0.1:1162`

**Traps show numeric OIDs:**
- Upload required MIBs
- Check MIB Manager for loaded MIBs
- System traps always resolved (SNMPv2-MIB)

**Receiver won't start:**
- Check port 1162 not in use
- Check logs: `docker logs trishul-snmp-backend`
- Restart backend: `docker restart trishul-snmp-backend`

**Wrong trap format:**
- Verify trap OID correct
- Check varbind OIDs match trap definition
- Use Trap Library for correct format

## Security Notes

⚠️ **Community strings in plaintext**
⚠️ **No authentication in v1/v2c**
⚠️ **SNMPv3 recommended for production** (coming in v1.3.0)

## Next Steps

- [MIB Browser Guide](MIB-Browser-Guide) - Find trap OIDs
- [Walker Guide](Walker-Guide) - Query devices
- [MIB Manager Guide](MIB-Manager-Guide) - Upload trap MIBs
