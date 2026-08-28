# Getting Started

## Prerequisites

- .NET 10 preview SDK (for local development)
- Docker (recommended for deployment)
- Windows 10/11 (for tray app) or any OS (for Docker)

## Installation

### Docker (Recommended)

```bash
# Clone the repository
git clone https://github.com/UnitBuilds-CC/V.E.L.O.C.I.T.Y.-Drone.git
cd V.E.L.O.C.I.T.Y.-Drone

# Build the Docker image
docker build -t velocity-drone:latest .

# Run the container
docker run -d --name drone \
  -e DRONE_MCP_TOKEN=your-secret-token \
  -e DRONE_ALLOW_INSECURE_HTTP=1 \
  -p 9100:9100 \
  velocity-drone:latest
```

### Windows Tray App

```bash
# Build the project
dotnet publish Drone.Agent/Drone.Agent.csproj -c Release -o ./publish

# Run the tray app
cd publish
.\velocity-drone.exe
```

The agent appears in the system tray. Right-click for status and options.

## First Configuration

### Minimum Setup (MCP Server Only)

```bash
# Set the MCP authentication token
export DRONE_MCP_TOKEN=my-secret-token

# For Docker, also allow non-TLS connections
export DRONE_ALLOW_INSECURE_HTTP=1
```

### Full Setup (All Services)

```bash
# Core settings
export DRONE_ID=my-drone
export DRONE_MCP_TOKEN=my-secret-token

# Uplink connection (optional)
export DRONE_WS_URL=wss://uplink.example.com/ws/drone

# Relay server (optional)
export DRONE_ROLE=standalone
export DRONE_RELAY_PORT=9200
export DRONE_RELAY_KEY=my-relay-key

# File access restriction
export DRONE_ALLOWED_PATHS=/data
```

## Verify Installation

### Check Health

```bash
# Liveness probe
curl http://localhost:9100/health/live
# Expected: {"status":"alive"}

# Full health check
curl http://localhost:9100/health
# Expected: {"status":"healthy","toolsAvailable":13,...}
```

### Connect an MCP Client

Use any MCP-compatible client to connect:

```bash
# Using wscat for testing
wscat -c ws://localhost:9100/mcp/ -H "Authorization: Bearer your-secret-token"

# Send an initialize request
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}
```

### List Available Tools

```json
{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}
```

## Next Steps

- [Architecture](Architecture) — Understand the system design
- [Configuration](Configuration) — Explore all settings
- [API Reference](API-Reference) — Learn about MCP tools
- [Security](Security) — Review hardening measures
- [Deployment](Deployment) — Production deployment guide

## Troubleshooting

### Container Won't Start

```bash
# Check logs
docker logs drone

# Verify health endpoint
docker exec drone wget -qO- http://localhost:9100/health/live
```

### Can't Connect to MCP

- Ensure `DRONE_MCP_TOKEN` is set
- Check port 9100 is exposed: `docker port drone`
- Verify TLS settings: set `DRONE_ALLOW_INSECURE_HTTP=1` for HTTP

### Build Fails

- Ensure .NET 10 preview SDK is installed
- Run `dotnet restore` before building
- Check `global.json` matches your SDK version

---

*See the [main documentation](https://github.com/UnitBuilds-CC/V.E.L.O.C.I.T.Y.-Drone/blob/main/docs/user-guide.md) for more details.*
