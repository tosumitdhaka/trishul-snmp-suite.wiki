# MIB Browser Guide

Interactive guide to exploring MIB structures.

## Overview

MIB Browser lets you:
- ✅ Explore OID hierarchies visually
- ✅ Search across all loaded MIBs
- ✅ Filter by module and type
- ✅ View detailed metadata
- ✅ Jump to Walker/Trap Sender

## View Modes

### Module View
Browse by MIB module (IF-MIB, SNMPv2-MIB, etc.)

**Use when:**
- You know which MIB contains the OID
- Exploring a specific MIB's structure

### OID Hierarchy View
Browse standard OID tree (iso → org → dod → internet...)

**Use when:**
- Learning SNMP OID structure
- Finding OIDs across multiple MIBs

## Search

**Search by:**
- **Name:** `ifDescr`, `sysUpTime`
- **OID:** `1.3.6.1.2.1.2.2.1.2`
- **Description:** `interface description`

**Tips:**
- Search is case-insensitive
- Partial matches work
- 500ms debounce (wait before searching)

## Filters

**By Module:**
Select specific MIB (IF-MIB, SNMPv2-MIB, etc.)

**By Type:**
- **Scalars:** Single-value objects
- **Tables:** Tabular data
- **Columns:** Table columns
- **Notifications:** Traps/informs

## Tree Navigation

**Expand/Collapse:**
- Click ▶ to expand node
- Click ▼ to collapse node

**Depth Control:**
- Select 1-5 levels (default: 3)
- Click **Expand All** to expand tree
- Click **Collapse All** to reset

**Performance tip:** Use depth 1-2 for large MIBs (5000+ objects)

## Details Panel

Click any OID to see:
- **Full name:** IF-MIB::ifDescr
- **Numeric OID:** 1.3.6.1.2.1.2.2.1.2
- **Type:** DisplayString
- **Access:** read-only
- **Status:** current
- **Description:** Full text
- **Breadcrumb:** Navigation path

**Actions:**
- 📋 **Copy OID** - Copy numeric OID
- 📋 **Copy Name** - Copy full name
- 🚶 **Walk this OID** - Open Walker
- 📡 **Send as Trap** - Open Trap Sender (if notification)

## Integration

### Jump to Walker
1. Browse to OID (e.g., ifDescr)
2. Click **Walk this OID**
3. Walker opens with OID pre-filled
4. Enter target device and walk

### Jump to Trap Sender
1. Browse to notification (e.g., linkDown)
2. Click **Send this Trap**
3. Trap Sender opens with trap pre-filled
4. Varbinds auto-populated

## State Persistence

Browser remembers:
- ✅ Selected view mode
- ✅ Selected module
- ✅ Search term
- ✅ Active filters
- ✅ Expanded nodes
- ✅ Selected OID

**Benefit:** Switch to Walker → return to Browser → same position!

## Tips & Tricks

**Find all traps in a MIB:**
1. Select MIB from dropdown
2. Filter by type: **Notifications**
3. See all traps

**Understand table structure:**
1. Expand table node (e.g., ifTable)
2. See ifEntry (row template)
3. See columns (ifIndex, ifDescr, ifSpeed...)

**Compare OIDs across MIBs:**
1. Switch to OID Hierarchy view
2. Expand to see all MIBs under same branch

**Quick OID lookup:**
1. Type OID in search: `1.3.6.1.2.1.2.2.1.2`
2. See resolved name: IF-MIB::ifDescr

## Keyboard Shortcuts

- **Ctrl+F / Cmd+F:** Focus search
- **Esc:** Clear search
- **Arrow keys:** Navigate tree (when focused)

## Troubleshooting

**Tree not loading:**
- Check MIBs are uploaded (MIB Manager)
- Refresh page
- Check browser console for errors

**Search not working:**
- Wait 500ms after typing
- Check spelling
- Try partial match

**Slow performance:**
- Reduce expansion depth (1-2 levels)
- Filter by module
- Use search instead of expanding all

## Next Steps

- [Walker Guide](Walker-Guide) - Query devices
- [Trap Manager Guide](Trap-Manager-Guide) - Work with traps
- [MIB Manager Guide](MIB-Manager-Guide) - Upload more MIBs
