# First Steps Guide

Complete walkthrough for new users (15 minutes).

## Step 1: Login (1 min)

1. Open http://localhost:8080
2. Login: `admin` / `admin123`
3. You'll see the Dashboard

## Step 2: Upload a MIB (2 min)

1. Click **MIB Manager** in sidebar
2. Click **Upload MIB**
3. Download IF-MIB: [IF-MIB.txt](http://www.net-snmp.org/docs/mibs/IF-MIB.txt)
4. Drag and drop or select file
5. Wait for validation ✅
6. See stats: objects, imports, traps

## Step 3: Browse MIB Tree (3 min)

1. Click **MIB Browser** in sidebar
2. Select **IF-MIB** from dropdown
3. Expand tree: `interfaces` → `ifTable` → `ifEntry`
4. Click **ifDescr** (1.3.6.1.2.1.2.2.1.2)
5. View details panel on right
6. Try search: type "ifSpeed"

## Step 4: Start Simulator (2 min)

1. Click **Simulator** in sidebar
2. Click **Add OID**
3. Enter:
   - OID: `1.3.6.1.2.1.1.1.0` (sysDescr)
   - Value: `Test Device v1.0`
   - Type: `OctetString`
4. Click **Start Simulator**
5. Status shows "Running on UDP 1061"

## Step 5: Walk the Simulator (3 min)

1. Click **Walker** in sidebar
2. Enter:
   - Host: `127.0.0.1`
   - Port: `1061`
   - Community: `public`
   - OID: `1.3.6.1.2.1.1`
3. Click **Walk**
4. See results with resolved names
5. Click **Export JSON** to download

## Step 6: Send a Trap (2 min)

1. Click **Traps** in sidebar
2. Go to **Trap Library** tab
3. Click any trap (e.g., "linkDown")
4. Click **Send this Trap**
5. Enter target: `127.0.0.1:1162`
6. Click **Send Trap**

## Step 7: Receive Trap (2 min)

1. Stay on **Traps** page
2. Go to **Trap Receiver** tab
3. Click **Start Receiver**
4. Send trap again (Step 6)
5. See trap appear in real-time with resolved OIDs

## Next Steps

**Learn more:**
- [SNMP Simulator Guide](SNMP-Simulator-Guide) - Advanced simulator usage
- [MIB Browser Guide](MIB-Browser-Guide) - Tree navigation tips
- [Walker Guide](Walker-Guide) - Query real devices

**Real-world usage:**
- Walk your router/switch
- Test your NMS trap receiver
- Validate custom MIBs
