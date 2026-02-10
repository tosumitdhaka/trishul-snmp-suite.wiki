# Development Setup

Complete guide for local development.

## Prerequisites

- **Git** - Version control
- **Docker** 20.10+ and Docker Compose 2.0+
- **Code Editor** - VS Code (recommended), PyCharm, or any editor
- **Python 3.11+** (optional, for local backend dev without Docker)
- **Node.js 18+** (optional, for frontend tooling)

## Quick Start

```
# Clone repository
git clone https://github.com/tosumitdhaka/trishul-snmp.git
cd trishul-snmp

# Start development environment
docker-compose up -d

# View logs
docker-compose logs -f

# Access application
# Frontend: http://localhost:8080
# Backend API: http://localhost:8000
# API Docs: http://localhost:8000/docs
```

## Project Structure

```
trishul-snmp/
├── backend/                    # Python FastAPI backend
│   ├── main.py                # Entry point
│   ├── routers/               # API endpoints
│   │   ├── simulator.py
│   │   ├── walker.py
│   │   ├── traps.py
│   │   ├── mibs.py
│   │   ├── browser.py
│   │   └── auth.py
│   ├── services/              # Business logic
│   │   ├── mib_service.py
│   │   ├── snmp_service.py
│   │   └── auth_service.py
│   ├── models/                # Pydantic models
│   ├── utils/                 # Utilities
│   ├── data/                  # Persistent data (volume)
│   │   ├── mibs/             # MIB files
│   │   ├── sessions.json     # Auth sessions
│   │   └── settings.json     # Settings
│   ├── requirements.txt       # Python dependencies
│   └── Dockerfile            # Backend container
├── frontend/                  # Nginx + static files
│   ├── html/                 # HTML pages
│   │   ├── index.html        # Dashboard
│   │   ├── simulator.html
│   │   ├── walker.html
│   │   ├── traps.html
│   │   ├── mibs.html
│   │   ├── browser.html
│   │   └── settings.html
│   ├── css/
│   │   └── style.css         # Custom styles
│   ├── js/                   # JavaScript
│   │   ├── common.js
│   │   ├── simulator.js
│   │   ├── walker.js
│   │   ├── traps.js
│   │   ├── mibs.js
│   │   └── browser.js
│   ├── nginx.conf            # Nginx config
│   └── Dockerfile            # Frontend container
├── docker-compose.yml         # Development compose file
├── .env                      # Environment variables
├── README.md
├── CONTRIBUTING.md
└── LICENSE
```

## Docker Compose Configuration

**File:** `docker-compose.yml`

```
version: '3.8'

services:
  # Backend Service
  backend:
    build: ./backend
    container_name: trishul-snmp-backend
    env_file:
      - .env
    ports:
      - "8000:8000"                              # API
      - "${SNMP_PORT:-1061}:${SNMP_PORT:-1061}/udp"  # Simulator
      - "${TRAP_PORT:-1162}:${TRAP_PORT:-1162}/udp"  # Trap receiver
    volumes:
      - ./backend/data:/app/data                 # Persistent data
      - ./backend/data/mibs:/usr/share/snmp/mibs/custom  # MIB files
    environment:
      - PYTHONUNBUFFERED=1
      # Application Metadata
      - APP_NAME=${APP_NAME:-Trishul SNMP Studio}
      - APP_VERSION=${APP_VERSION:-1.2.0}
      - APP_AUTHOR=${APP_AUTHOR:-Sumit Dhaka}
      - APP_DESCRIPTION=${APP_DESCRIPTION:-Network Management & SNMP Monitoring Platform}
      # SNMP Settings
      - SNMP_PORT=${SNMP_PORT:-1061}
      - SNMP_COMMUNITY=${SNMP_COMMUNITY:-public}
      - TRAP_PORT=${TRAP_PORT:-1162}
      # Other Settings
      - LOG_LEVEL=${LOG_LEVEL:-INFO}
      - SESSION_TIMEOUT=${SESSION_TIMEOUT:-3600}
    restart: always

  # Frontend Service
  frontend:
    build: ./frontend
    container_name: trishul-snmp-frontend
    ports:
      - "8080:80"                                # Web UI
    depends_on:
      - backend
    restart: always
```

## Environment Variables

**File:** `.env`

```
# Application Metadata
APP_NAME=Trishul SNMP Studio
APP_VERSION=1.2.0
APP_AUTHOR=Sumit Dhaka
APP_DESCRIPTION=Network Management & SNMP Monitoring Platform

# SNMP Configuration
SNMP_PORT=1061
SNMP_COMMUNITY=public
TRAP_PORT=1162

# Logging
LOG_LEVEL=DEBUG

# Session
SESSION_TIMEOUT=3600

# Development
DEBUG=true
```

## Development Workflow

### 1. Start Development Environment

```
# Start all services
docker-compose up -d

# Start with logs
docker-compose up

# Start specific service
docker-compose up backend
```

### 2. View Logs

```
# All services
docker-compose logs -f

# Backend only
docker-compose logs -f backend

# Frontend only
docker-compose logs -f frontend

# Last 100 lines
docker-compose logs --tail=100 backend
```

### 3. Restart Services

```
# Restart all
docker-compose restart

# Restart backend only
docker-compose restart backend

# Rebuild and restart
docker-compose up -d --build
```

### 4. Stop Services

```
# Stop all
docker-compose down

# Stop and remove volumes
docker-compose down -v

# Stop without removing containers
docker-compose stop
```

## Backend Development

### Local Development (Without Docker)

**Setup:**
```
cd backend

# Create virtual environment
python3.11 -m venv venv
source venv/bin/activate  # Linux/Mac
# or
venv\Scripts\activate  # Windows

# Install dependencies
pip install -r requirements.txt

# Create data directory
mkdir -p data/mibs

# Run development server
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

**Access:**
- API: http://localhost:8000
- Docs: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

### Hot Reload

**With Docker:**
```
# Mount source code as volume (add to docker-compose.yml)
volumes:
  - ./backend:/app
  - ./backend/data:/app/data

# Restart with --reload flag in Dockerfile CMD
CMD ["uvicorn", "main:app", "--reload", "--host", "0.0.0.0", "--port", "8000"]
```

**Without Docker:**
- Uvicorn auto-reloads on file changes
- No restart needed

### Adding New Endpoint

**1. Create router file:**
```
# backend/routers/example.py
from fastapi import APIRouter

router = APIRouter(prefix="/api/example", tags=["example"])

@router.get("/")
async def get_example():
    return {"message": "Hello from example"}
```

**2. Register in main.py:**
```
# backend/main.py
from routers import example

app.include_router(example.router)
```

**3. Test:**
```
curl http://localhost:8000/api/example/
```

### Running Tests

```
# Install test dependencies
pip install pytest pytest-asyncio httpx

# Run tests
pytest

# With coverage
pytest --cov=. --cov-report=html

# Specific test file
pytest tests/test_simulator.py
```

### Debugging

**VS Code launch.json:**
```
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Python: FastAPI",
      "type": "python",
      "request": "launch",
      "module": "uvicorn",
      "args": [
        "main:app",
        "--reload",
        "--host", "0.0.0.0",
        "--port", "8000"
      ],
      "jinja": true,
      "justMyCode": true,
      "cwd": "${workspaceFolder}/backend"
    }
  ]
}
```

**PyCharm:**
1. Run → Edit Configurations
2. Add → Python
3. Script path: `uvicorn`
4. Parameters: `main:app --reload`
5. Working directory: `backend/`

## Frontend Development

### Local Development

**Setup:**
```
cd frontend

# Install live server (optional)
npm install -g live-server

# Serve files
live-server html/ --port=8080 --proxy=/api:http://localhost:8000
```

**Or use Python:**
```
cd frontend/html
python -m http.server 8080
```

### Hot Reload

**With Docker:**
```
# Mount source as volume (add to docker-compose.yml)
volumes:
  - ./frontend/html:/usr/share/nginx/html
  - ./frontend/css:/usr/share/nginx/html/css
  - ./frontend/js:/usr/share/nginx/html/js
```

**Without Docker:**
- Use live-server for auto-reload
- Or manually refresh browser

### Adding New Page

**1. Create HTML file:**
```
<!-- frontend/html/example.html -->
<!DOCTYPE html>
<html>
<head>
    <title>Example - Trishul-SNMP</title>
    <link rel="stylesheet" href="../css/style.css">
</head>
<body>
    <div id="content">
        <h1>Example Page</h1>
    </div>
    <script src="../js/common.js"></script>
    <script src="../js/example.js"></script>
</body>
</html>
```

**2. Create JS file:**
```
// frontend/js/example.js
document.addEventListener('DOMContentLoaded', () => {
    console.log('Example page loaded');
});
```

**3. Add to navigation:**
```
<!-- Update sidebar in all pages -->
<li><a href="example.html">Example</a></li>
```

### Browser DevTools

**Debugging:**
- F12 → Console for errors
- Network tab for API calls
- Application tab for SessionStorage
- Sources tab for breakpoints

## Database/Storage

**No traditional database used. Data stored in:**

**1. JSON Files:**
```
# backend/data/sessions.json
{
  "sessions": {
    "token123": {
      "username": "admin",
      "expires": "2026-02-10T12:00:00Z"
    }
  }
}

# backend/data/settings.json
{
  "theme": "light",
  "timeout": 10
}
```

**2. MIB Files:**
```
backend/data/mibs/
├── IF-MIB.txt
├── SNMPv2-MIB.txt
└── .pysnmp/          # Compiled MIBs (auto-generated)
```

**3. In-Memory:**
- Trap receiver buffer
- Cache (60s TTL)
- Active sessions

## Common Development Tasks

### Add New MIB for Testing

```
# Download MIB
curl -o backend/data/mibs/IF-MIB.txt \
  http://www.net-snmp.org/docs/mibs/IF-MIB.txt

# Restart backend
docker-compose restart backend

# Or reload via API
curl -X POST http://localhost:8000/api/mibs/reload
```

### Clear All Data

```
# Stop services
docker-compose down

# Remove data
rm -rf backend/data/mibs/*
rm -f backend/data/sessions.json
rm -f backend/data/settings.json

# Restart
docker-compose up -d
```

### Reset to Default State

```
# Stop services
docker-compose down -v

# Remove containers and volumes
docker-compose rm -f

# Rebuild and start
docker-compose up -d --build
```

### Update Dependencies

**Backend:**
```
# Update requirements.txt
pip install --upgrade fastapi pysnmp pysmi

# Freeze new versions
pip freeze > requirements.txt

# Rebuild
docker-compose build backend
```

**Frontend:**
```
# Update CDN links in HTML files
# Bootstrap, Font Awesome, etc.
```

## Code Style

### Python (Backend)

**Follow PEP 8:**
```
# Install linter
pip install flake8 black

# Check style
flake8 backend/

# Auto-format
black backend/
```

**Type hints:**
```
from typing import List, Dict, Optional

def get_mibs() -> List[Dict[str, str]]:
    return [{"name": "IF-MIB"}]
```

### JavaScript (Frontend)

**Follow Standard JS:**
```
# Install linter
npm install -g standard

# Check style
standard frontend/js/*.js

# Auto-fix
standard --fix frontend/js/*.js
```

**Conventions:**
- Use `const` and `let`, not `var`
- Use async/await, not callbacks
- Use template literals: `` `Hello ${name}` ``
- Use arrow functions: `() => {}`

## Git Workflow

### Branch Strategy

```
main              # Production-ready code
├── develop       # Development branch
│   ├── feature/mib-browser
│   ├── feature/snmpv3
│   └── bugfix/trap-receiver
```

### Commit Messages

**Format:**
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Formatting
- `refactor`: Code restructuring
- `test`: Tests
- `chore`: Maintenance

**Examples:**
```
feat(browser): add OID search functionality

- Add search input to MIB Browser
- Implement real-time filtering
- Add debounce (500ms)

Closes #42

---

fix(trap): resolve receiver port conflict

- Check port availability before binding
- Show error if port in use
- Add retry logic

Fixes #38
```

### Pull Request Process

1. Create feature branch
2. Make changes
3. Test locally
4. Commit with clear messages
5. Push to GitHub
6. Open PR with description
7. Wait for review
8. Address feedback
9. Merge when approved

## Testing

### Manual Testing

**Checklist:**
- [ ] All pages load without errors
- [ ] Simulator starts/stops correctly
- [ ] Walker queries devices successfully
- [ ] Traps send/receive properly
- [ ] MIBs upload and validate
- [ ] Browser tree expands correctly
- [ ] Export JSON/CSV works
- [ ] Login/logout functions
- [ ] Settings save correctly

### Automated Testing

**Backend tests:**
```
# backend/tests/test_simulator.py
import pytest
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

def test_start_simulator():
    response = client.post("/api/simulator/start", json={
        "port": 1061,
        "oids": {"1.3.6.1.2.1.1.1.0": "Test"}
    })
    assert response.status_code == 200
    assert response.json()["status"] == "running"
```

**Run tests:**
```
pytest backend/tests/
```

## Troubleshooting

**Port conflicts:**
```
# Check ports
sudo lsof -i :8000
sudo lsof -i :8080
sudo lsof -i :1061
sudo lsof -i :1162

# Kill process
sudo kill -9 <PID>
```

**Docker issues:**
```
# Rebuild from scratch
docker-compose down -v
docker-compose build --no-cache
docker-compose up -d

# Check logs
docker-compose logs -f backend
```

**Python import errors:**
```
# Verify Python version
python --version  # Should be 3.11+

# Reinstall dependencies
pip install -r requirements.txt --force-reinstall
```

## Resources

**Documentation:**
- [FastAPI Docs](https://fastapi.tiangolo.com/)
- [pysnmp Docs](https://pysnmp.readthedocs.io/)
- [Docker Compose Docs](https://docs.docker.com/compose/)

**Tools:**
- [Postman](https://www.postman.com/) - API testing
- [VS Code](https://code.visualstudio.com/) - Code editor
- [Docker Desktop](https://www.docker.com/products/docker-desktop) - Container management

## Next Steps

- [Contributing Guide](../blob/main/CONTRIBUTING.md) - Contribution guidelines
- [Architecture Overview](Architecture-Overview) - System design
- [API Reference](API-Reference) - REST API docs
