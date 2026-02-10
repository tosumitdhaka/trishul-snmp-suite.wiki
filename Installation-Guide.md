# Installation Guide

## Prerequisites

- Docker 20.10+
- Docker Compose 2.0+
- 2GB RAM minimum
- Ports available: 8000, 8080, 1061, 1162

## Quick Install (Recommended)

### One-Command Install

```
curl -fsSL https://raw.githubusercontent.com/tosumitdhaka/trishul-snmp/main/install-trishul-snmp.sh | bash
```

**What it does:**
1. Downloads installer script
2. Checks Docker installation
3. Pulls images from GHCR
4. Starts containers
5. Shows access URLs

### Custom Ports

```
BACKEND_PORT=9000 FRONTEND_PORT=3000 ./install-trishul-snmp.sh up
```

## Manual Install

### 1. Clone Repository

```
git clone https://github.com/tosumitdhaka/trishul-snmp.git
cd trishul-snmp
```

### 2. Start Services

```
docker-compose up -d
```

### 3. Verify

```
docker-compose ps
```

Should show:
- `trishul-snmp-backend` (running)
- `trishul-snmp-frontend` (running)

## Access

- **Frontend:** http://localhost:8080
- **Backend API:** http://localhost:8000
- **API Docs:** http://localhost:8000/docs

**Default credentials:**
- Username: `admin`
- Password: `admin123`

⚠️ **Change password immediately in Settings!**

## Verify Installation

1. Open http://localhost:8080
2. Login with default credentials
3. Check Dashboard shows all components
4. Go to Settings → Change password

## Next Steps

→ [First Steps Guide](First-Steps) - Start using Trishul-SNMP

## Troubleshooting

**Port already in use:**
```
# Check what's using port 8080
sudo lsof -i :8080

# Use custom ports
FRONTEND_PORT=3000 ./install-trishul-snmp.sh up
```

**Docker not running:**
```
sudo systemctl start docker
```

**Permission denied:**
```
sudo usermod -aG docker $USER
# Logout and login again
```

More issues? See [Troubleshooting](Troubleshooting)
