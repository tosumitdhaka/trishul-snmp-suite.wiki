# Changelog

All notable changes to Trishul-SNMP are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Planned
- SNMPv3 authentication (MD5, SHA, AES encryption)
- Scheduled SNMP walks with cron-like syntax
- Email/Slack/Webhook notifications for traps
- Custom dashboard widgets with drag-and-drop
- Bulk device management (import/export CSV)
- Dark mode theme
- Multi-language support (i18n)

---

## [1.2.0] - 2026-02-09

### Added - MIB Browser Release 🌳

**MIB Browser (NEW Component):**
- Interactive tree explorer with dual view modes (module/OID hierarchy)
- Real-time search by name, numeric OID, or description
- Smart filtering by module and object type (scalars, tables, notifications)
- Expandable tree navigation with configurable depth (1-5 levels)
- Detailed metadata panel with breadcrumb navigation
- Seamless integration with Walker and Trap Sender (pre-filled data)
- State persistence across page switches (filters, search, expanded nodes)
- System MIB detection with visual distinction (loaded vs built-in)

**Trap Enhancements:**
- Trap Library
- Browse available traps from all loaded MIBs
- Auto-populate trap sender from library
- Filter traps by module
- Search traps by name

**Performance:**
- Lazy loading for MIB tree (on-demand children)
- Debounced search
- Optimized tree rendering for large MIBs (5000+ objects)

**UI/UX:**
- Consistent purple theme for MIB Browser
- Dashboard card for MIB Browser
- Improved navigation between components
- Better error messages and validation

### Fixed
- MIB delete function error handling
- Trap count consistency across dashboard, manager, and browser
- OID resolution for system MIBs
- Tree expansion performance issues
- State persistence bugs

### Changed
- Updated dashboard to show 6 components (added Browser)
- Improved MIB Manager statistics display
- Enhanced trap manager with library integration
- Better mobile responsiveness

### Technical
- Added `/api/mibs/browse/*` endpoints
- Added `/api/traps/library` endpoint
- Implemented in-memory caching layer
- Added SessionStorage for UI state
- Optimized Docker image size

---

## [1.1.7] - 2026-01-15

### Changed - Rebranding
- Renamed project to **Trishul-SNMP** (from SNMP Studio)
- Updated all branding, logos, and documentation
- New project icon (🔱 Trishul)
- Updated README with new name and description

### Added
- Contributing guidelines (CONTRIBUTING.md)
- Code of Conduct (CODE_OF_CONDUCT.md)
- Issue templates
- Pull request template

### Improved
- Documentation structure
- README clarity and organization
- Installation instructions

---

## [1.1.6] - 2025-12-20

### Added - Data Persistence
- Docker volume support for persistent data
- Backup functionality (`./install-trishul-snmp.sh backup`)
- Restore functionality (`./install-trishul-snmp.sh restore`)
- Data stored in `/app/data/` (MIBs, sessions, settings)

### Changed
- Smart GHCR authentication (auto-detects public/private images)
- Improved installer script with better error handling
- Updated docker-compose.yml for volume management

### Fixed
- Data loss on container restart
- MIB files not persisting
- Session timeout issues

---

## [1.1.5] - 2025-11-10

### Added - Easy Installation
- One-command installer script (`install-trishul-snmp.sh`)
- Customizable backend and frontend ports via environment variables
- Host network mode for dynamic SNMP port handling
- Improved UI with better navigation
- Updated app icon

### Changed
- Simplified installation process
- Better port configuration
- Enhanced error messages

### Fixed
- Port conflict issues
- Network connectivity problems
- Docker networking for SNMP

---

## [1.1.4] - 2025-10-05

### Changed - UI Improvements
- Updated visual design
- Improved color scheme
- Better button styling
- Enhanced form layouts
- Mobile responsiveness improvements

### Fixed
- UI rendering issues on small screens
- Button alignment problems
- Form validation display

---

## [1.1.3] - 2025-09-15

### Added - Trap Enhancements
- Real-time trap display with auto-refresh
- JSON/CSV export for walk results
- Trap history with timestamps
- Source IP display for received traps

### Improved
- Error handling and logging
- API response times
- Trap receiver performance

### Fixed
- Trap receiver memory leak
- Walk export formatting issues
- OID resolution errors

---

## [1.1.2] - 2025-08-20

### Added - MIB Features
- MIB browser with trap enumeration
- Trap count per MIB
- MIB statistics (objects, imports, traps)
- Dependency validation

### Fixed
- Trap sender varbind issues
- SNMP walker timeout handling
- MIB upload validation errors

---

## [1.1.1] - 2025-07-10

### Fixed - Simulator Issues
- SNMP walk simulator response errors
- OID value type handling
- Community string validation
- Port binding conflicts

---

## [1.0.0] - 2025-06-01

### Added - Initial Release 🎉

**Core Components:**
- **SNMP Simulator** - Run SNMP agent on UDP 1061 with custom OIDs
- **Walker** - Execute SNMP walks with MIB resolution
- **Trap Manager** - Send and receive SNMP traps
- **MIB Manager** - Upload and validate MIB files
- **Settings** - User authentication and preferences

**Features:**
- Web-based interface (Bootstrap 5)
- FastAPI backend with automatic API docs
- Docker containerization
- Session-based authentication
- SNMPv1/v2c support
- MIB parsing with pysmi
- OID name resolution
- JSON export for walk results

**Supported Operations:**
- SNMP GET, GETNEXT, GETBULK
- SNMP v1/v2c traps
- MIB upload and validation
- Custom OID configuration

**Infrastructure:**
- Docker Compose deployment
- Nginx frontend server
- Python 3.11 backend
- Volume-based data storage

---

## Version History Summary

| Version | Release Date | Highlights |
|---------|--------------|------------|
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

### Current (v1.2.0)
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

## Release Notes Links

- [v1.2.0 Release Notes](https://github.com/tosumitdhaka/trishul-snmp/releases/tag/v1.2.0)
- [v1.1.7 Release Notes](https://github.com/tosumitdhaka/trishul-snmp/releases/tag/v1.1.7)
- [v1.1.6 Release Notes](https://github.com/tosumitdhaka/trishul-snmp/releases/tag/v1.1.6)
- [All Releases](https://github.com/tosumitdhaka/trishul-snmp/releases)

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
