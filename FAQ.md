# Frequently Asked Questions

## General

**Q: What is Trishul-SNMP?**
A: A free, open-source web-based SNMP management platform for testing, development, and learning.

**Q: Is it free?**
A: Yes, 100% free and open source (MIT License). No hidden costs, no paywalls.

**Q: Can I use it in production?**
A: It's designed for dev/test environments. For 24/7 production monitoring, use dedicated NMS platforms (Zabbix, PRTG, LibreNMS).

**Q: What does "Trishul" mean?**
A: Trishul (🔱) is a trident in Hindu mythology, symbolizing three powers. Here it represents the three core functions: simulate, query, and monitor.

## Installation

**Q: What are the requirements?**
A: Docker 20.10+, Docker Compose 2.0+, 2GB RAM, ports 8000/8080/1061/1162 available.

**Q: Can I run without Docker?**
A: Yes, but Docker is recommended. Manual setup requires Python 3.11, Node.js, and manual dependency installation.

**Q: Which OS is supported?**
A: Linux (recommended), macOS, Windows (with WSL2 or Docker Desktop).

**Q: Can I change the ports?**
A: Yes: `BACKEND_PORT=9000 FRONTEND_PORT=3000 ./install-trishul-snmp.sh up`

## Features

**Q: Does it support SNMPv3?**
A: Not yet. v1/v2c only. SNMPv3 coming in v1.3.0.

**Q: Can I use SNMP SET?**
A: Not yet. Read-only operations (GET/GETNEXT/GETBULK). SET coming in future release.

**Q: How many MIBs can I upload?**
A: No hard limit. Tested with 50+ MIBs. Performance depends on MIB size and system resources.

**Q: Does it support IPv6?**
A: Not yet. IPv4 only. IPv6 support planned.

**Q: Can I schedule SNMP walks?**
A: Not yet. Manual walks only. Scheduled walks coming in v1.3.0.

## Usage

**Q: How do I test without real devices?**
A: Use the built-in Simulator. It responds to SNMP queries on UDP 1061.

**Q: Can I export walk results?**
A: Yes, JSON and CSV formats available.

**Q: How do I find OIDs?**
A: Use MIB Browser to explore tree, search by name, or filter by type.

**Q: Can I send traps to multiple targets?**
A: One target at a time via UI. Use API for multiple targets.

**Q: How do I validate custom MIBs?**
A: Upload via MIB Manager. It automatically validates syntax and dependencies.

## Troubleshooting

**Q: Simulator won't start - port in use?**
A: Check: `sudo lsof -i :1061`. Kill process or use custom port.

**Q: Walker times out?**
A: Verify device reachable, SNMP enabled, correct community string, firewall allows UDP 161.

**Q: MIB upload fails - missing dependency?**
A: Upload dependencies first (check error message). Common: SNMPv2-SMI, SNMPv2-TC.

**Q: Traps not received?**
A: Verify receiver running, port 1162 free, firewall allows UDP 1162, correct target IP.

**Q: Lost data after restart?**
A: Check Docker volume exists: `docker volume ls | grep trishul`. Use backup/restore.

## Security

**Q: Is it secure?**
A: SNMPv1/v2c use plaintext community strings. Use only in trusted networks. SNMPv3 (encrypted) coming in v1.3.0.

**Q: Should I change default password?**
A: YES! Immediately after first login. Go to Settings → Change Password.

**Q: Can I use HTTPS?**
A: Not built-in. Use reverse proxy (nginx, Caddy) for HTTPS.

**Q: Is there authentication?**
A: Yes, session-based authentication with tokens.

## Performance

**Q: How many devices can I monitor?**
A: Not designed for continuous monitoring. For testing/dev, no hard limit. For production monitoring, use dedicated NMS.

**Q: MIB Browser is slow?**
A: Reduce expansion depth (1-2 levels), use search, filter by module.

**Q: Can I increase timeout?**
A: Yes, in Walker settings (default: 5 seconds).

## Development

**Q: Can I contribute?**
A: Yes! See [CONTRIBUTING.md](../blob/main/CONTRIBUTING.md).

**Q: How do I report bugs?**
A: Open issue: https://github.com/tosumitdhaka/trishul-snmp/issues

**Q: Can I request features?**
A: Yes! Open issue or vote on existing: https://github.com/tosumitdhaka/trishul-snmp/issues

**Q: Is there a roadmap?**
A: Yes, see [README](../blob/main/README.md#roadmap).

## Comparison

**Q: Trishul-SNMP vs Net-SNMP?**
A: Net-SNMP is CLI-only, powerful but complex. Trishul-SNMP is web-based, easier to use, focused on testing/dev.

**Q: Trishul-SNMP vs iReasoning?**
A: iReasoning costs $500+, desktop app. Trishul-SNMP is free, web-based, includes trap receiver and simulator.

**Q: Trishul-SNMP vs Zabbix?**
A: Zabbix is enterprise monitoring (24/7, alerting, dashboards). Trishul-SNMP is for testing/dev (SNMP operations, MIB exploration).

## Support

**Q: Where do I get help?**
A: GitHub Discussions, Issues, or email sumitdhaka@zohomail.in.

**Q: Is there commercial support?**
A: Yes, contact sumitdhaka@zohomail.in for consulting.

**Q: Can I sponsor the project?**
A: Yes! https://github.com/sponsors/tosumitdhaka

## More Questions?

Ask in [GitHub Discussions](https://github.com/tosumitdhaka/trishul-snmp/discussions)!
