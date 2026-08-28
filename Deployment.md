# Deployment

## Deployment Options

| Option | Use Case | Platform |
|--------|----------|----------|
| **Docker (Headless)** | Cloud VMs, servers, CI/CD | Linux |
| **Windows Tray App** | Desktop machines, workstations | Windows 10/11 |
| **CustodyServer** | Central audit trail collection | Any (cross-platform) |

## Docker Deployment

### Build

```bash
docker build -t velocity-drone:latest .
```

Multi-stage build:
1. **Rust build** — Compiles native FFI library
2. **.NET build** — Compiles all projects
3. **Runtime** — Minimal .NET runtime image with wget for health checks

### Run

```bash
docker run -d --name drone \
  -e DRONE_MODE=headless \
  -e DRONE_MCP_URL=http://0.0.0.0:9100 \
  -e DRONE_MCP_TOKEN=your-secret-token \
  -e DRONE_ALLOW_INSECURE_HTTP=1 \
  -e DRONE_WS_URL=wss://your-host/ws/drone \
  -e DRONE_ALLOWED_PATHS=/data \
  -p 9100:9100 \
  -v /data:/data \
  velocity-drone:latest
```

> **Note:** The Docker image runs `Drone.Agent.Headless` — a cross-platform entry point with no WinForms dependency.

### Docker Compose

```yaml
version: "3.8"
services:
  drone:
    image: velocity-drone:latest
    environment:
      - DRONE_MODE=headless
      - DRONE_MCP_URL=http://0.0.0.0:9100
      - DRONE_MCP_TOKEN=${MCP_TOKEN}
      - DRONE_ALLOW_INSECURE_HTTP=1
      - DRONE_WS_URL=${WS_URL}
      - DRONE_ALLOWED_PATHS=/data
    ports:
      - "9100:9100"
    volumes:
      - drone-data:/data
    restart: unless-stopped

  custody:
    image: velocity-drone:latest
    entrypoint: ["dotnet", "Drone.Custody.dll"]
    environment:
      - CUSTODY_STORAGE_PATH=/custody-data
      - CUSTODY_LISTEN_URL=http://+:5010/
    ports:
      - "5010:5010"
    volumes:
      - custody-data:/custody-data
    restart: unless-stopped

volumes:
  drone-data:
  custody-data:
```

### Health Check

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget -q --spider http://localhost:9100/health/live || exit 1
```

Three health endpoints:
- `/health/live` — Liveness probe (process is alive)
- `/health/ready` — Readiness probe (server can accept traffic)
- `/health` — Full health status (connections, custody chain, tool count)

### Graceful Shutdown

```dockerfile
STOPSIGNAL SIGTERM
ENV DRONE_SHUTDOWN_TIMEOUT=15
```

Shutdown sequence (reverse creation order):
1. CustodyAuditLogger (final flush)
2. McpServer (close WebSocket clients)
3. RelayServer
4. AutonomyEngine
5. All connectors (Messenger, Share, Remote, Uplink)

### Volumes

| Path | Purpose |
|------|---------|
| `/data` | Shared files storage |
| `/app/custody/` | Custody trail logs |

## Windows Tray App

### Prerequisites

- Windows 10/11
- .NET 10 preview runtime (or publish as self-contained)

### Publish

```bash
dotnet publish Drone.Agent/Drone.Agent.csproj -c Release -o ./publish
```

Self-contained (no .NET runtime required):
```bash
dotnet publish Drone.Agent/Drone.Agent.csproj -c Release -r win-x64 --self-contained -o ./publish
```

### Run

Double-click `velocity-drone.exe` or run from command line. The agent appears in the system tray.

### Auto-Start

1. Create a shortcut to `velocity-drone.exe`
2. Place it in `shell:startup` (Win+R → `shell:startup` → Enter)

### Environment Variables

Set via System Properties → Environment Variables:
```cmd
set DRONE_ID=workstation-1
set DRONE_WS_URL=wss://server:9000/ws/drone
set DRONE_MCP_TOKEN=secret
set DRONE_CUSTODY_PATH=C:\drone-data\custody.jsonl
velocity-drone.exe
```

## CustodyServer

### Standalone

```bash
dotnet run --project Drone.Custody/Drone.Custody.csproj
```

### With Custom Configuration

```bash
CUSTODY_STORAGE_PATH=/var/custody-data \
CUSTODY_LISTEN_URL=http://0.0.0.0:5010/ \
dotnet run --project Drone.Custody/Drone.Custody.csproj
```

### Systemd Service

```ini
[Unit]
Description=Velocity Custody Server
After=network.target

[Service]
Type=simple
User=velocity
WorkingDirectory=/opt/velocity-custody
ExecStart=/usr/bin/dotnet Drone.Custody.dll
Environment=CUSTODY_STORAGE_PATH=/var/lib/custody
Environment=CUSTODY_LISTEN_URL=http://+:5010/
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

## CI/CD

### GitHub Actions

Build workflow (`.github/workflows/build.yml`):
- Triggers on push/PR to main
- Matrix: Ubuntu, Windows, macOS
- Steps: restore, build, test, E2E test
- Docker build verification

Deploy workflow (`.github/workflows/deploy.yml`):
- Triggers on push to main (code paths)
- Requires build job to pass
- Builds Docker image
- Pushes to Azure Container Registry
- SSH deploy to VM

### Required Secrets

| Secret | Description |
|--------|-------------|
| `AZURE_CREDENTIALS` | Azure service principal |
| `ACR_SERVER` | Container registry URL |
| `ACR_USERNAME` | Registry username |
| `ACR_PASSWORD` | Registry password |
| `VM_HOST` | Target VM hostname |
| `VM_USER` | SSH username |
| `VM_SSH_KEY` | SSH private key |

## Network Requirements

### Drone Agent

| Direction | Port | Protocol | Purpose |
|-----------|------|----------|---------|
| Outbound | 443/9000 | WebSocket | Uplink |
| Outbound | 443 | HTTPS | Messenger |
| Inbound | 9100 | WebSocket | MCP server |
| Inbound | 9200 | HTTP/WS | Relay server |
| Outbound | 5010 | WebSocket | CustodyServer |

### CustodyServer

| Direction | Port | Protocol | Purpose |
|-----------|------|----------|---------|
| Inbound | 5010 | HTTP/WebSocket | Query API + streaming |

---

*See the [deployment guide](https://github.com/UnitBuilds-CC/V.E.L.O.C.I.T.Y.-Drone/blob/main/docs/deployment.md) for more details.*
