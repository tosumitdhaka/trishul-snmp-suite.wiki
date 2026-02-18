# Changelog

All notable changes to Trishul-SNMP are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Planned
- SNMPv3 authentication (MD5, SHA, AES encryption)
- Scheduled SNMP walks with cron-like syntax
- Bulk device management (import/export CSV)
- Dark mode theme
- Multi-language support (i18n)

---

> 📄 Full version-by-version release notes are maintained in
> [`CHANGELOG.md`](https://github.com/tosumitdhaka/trishul-snmp/blob/main/CHANGELOG.md)
> in the repository.

## Version History Summary

---

## Version History Summary

| Version | Release Date | Highlights |
|---------|--------------|------------|
| **1.2.2** | 2026-02-18 | UI consistency, JS visibility bug fixes, Walk empty state |
| **1.2.1** | 2026-02-11 | Simulator metrics, Walk history, Trap persistence, UX density |
| **1.2.0** | 2026-02-09 | MIB Browser, Trap Library, Performance |
| **1.1.7** | 2026-01-15 | Rebranding to Trishul-SNMP |
| **1.1.6** | 2025-12-20 | Data persistence, Backup/Restore |
| **1.1.5** | 2025-11-10 | One-command installer, Host network |
| **1.1.4** | 2025-10-05 | UI improvements |
| **1.1.3** | 2025-09-15 | Trap enhancements, Export features |
| **1.1.2** | 2025-08-20 | MIB browser, Trap enumeration |
| **1.1.1** | 2025-07-10 | Simulator fixes |
| **1.0.0** | 2025-06-01 | Initial release |

---

## Upgrade Guide

### From 1.1.x to 1.2.0

**No breaking changes.** Simply pull the latest version:

```
# Stop current version
./install-trishul-snmp.sh down

# Pull latest
docker-compose pull

# Start new version
./install-trishul-snmp.sh up
```

**New features available immediately:**
- MIB Browser in sidebar
- Trap Library in Trap Manager
- Enhanced search and filtering

**Data migration:** Not required. All existing data (MIBs, settings) preserved.

---

### From 1.0.x to 1.1.x

**Breaking changes:**
- Environment variable names changed (see `.env.example`)
- Docker volume structure updated

**Migration steps:**

```
# Backup data
./install-trishul-snmp.sh backup

# Stop old version
docker-compose down -v

# Update docker-compose.yml and .env

# Start new version
./install-trishul-snmp.sh up

# Restore data if needed
./install-trishul-snmp.sh restore backup.tar.gz
```

---

## Deprecation Notices

### Deprecated in 1.2.0
- None

### Deprecated in 1.1.x
- Old environment variable names (replaced with `APP_*` prefix)

### Removed in 1.2.0
- None

---

## Known Issues

### Current (v1.2.2)
- SNMPv3 not yet supported (planned for v1.3.0)
- SNMP SET operations not available (planned for v1.4.0)
- IPv6 not supported (planned for v1.5.0)
- Single user only (multi-user planned for v2.0.0)

### Workarounds
- **SNMPv3:** Use SNMPv2c in trusted networks only
- **SNMP SET:** Use Net-SNMP CLI tools for SET operations
- **IPv6:** Use IPv4 addresses
- **Multi-user:** Deploy separate instances per user

---

## Contributing to Changelog

When contributing, please update this changelog following these guidelines:

**Format:**
```
## [Version] - YYYY-MM-DD

### Added
- New features

### Changed
- Changes to existing features

### Deprecated
- Features marked for removal

### Removed
- Removed features

### Fixed
- Bug fixes

### Security
- Security fixes
```

**Categories:**
- **Added:** New features
- **Changed:** Changes to existing functionality
- **Deprecated:** Soon-to-be removed features
- **Removed:** Removed features
- **Fixed:** Bug fixes
- **Security:** Security vulnerabilities

**Example:**
```
### Added
- MIB Browser with tree navigation (#42)
- Search functionality for OIDs (#45)

### Fixed
- Trap receiver port conflict (#38)
- Memory leak in trap display (#40)
```

---

## Semantic Versioning

Trishul-SNMP follows [Semantic Versioning](https://semver.org/):

**Format:** MAJOR.MINOR.PATCH

- **MAJOR:** Incompatible API changes
- **MINOR:** New features (backward-compatible)
- **PATCH:** Bug fixes (backward-compatible)

**Examples:**
- `1.2.0` → `1.3.0`: New features (SNMPv3 support)
- `1.2.0` → `1.2.1`: Bug fixes only
- `1.2.0` → `2.0.0`: Breaking changes (API redesign)

---

## Support

**Questions about a specific version?**
- [GitHub Discussions](https://github.com/tosumitdhaka/trishul-snmp/discussions)
- [GitHub Issues](https://github.com/tosumitdhaka/trishul-snmp/issues)
- Email: [sumitdhaka@zohomail.in](mailto:sumitdhaka@zohomail.in)

**Need help upgrading?**
- See [Upgrade Guide](#upgrade-guide) above
- Check [Troubleshooting](Troubleshooting) wiki
- Ask in [Discussions](https://github.com/tosumitdhaka/trishul-snmp/discussions)
