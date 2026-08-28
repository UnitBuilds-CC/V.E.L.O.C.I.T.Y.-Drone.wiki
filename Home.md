# Velocity Drone Wiki

Welcome to the Velocity Drone wiki — your comprehensive guide to the autonomous agent for remote system management.

## Quick Links

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Installation, first run, basic configuration |
| [Architecture](Architecture) | System design, module map, data flow |
| [Security](Security) | Hardening measures, authentication, rate limiting |
| [Configuration](Configuration) | Every setting, environment variables, defaults |
| [Deployment](Deployment) | Docker, Windows, cloud, CI/CD |
| [API Reference](API-Reference) | MCP tools, HTTP endpoints, WebSocket protocol |
| [Custody Trail](Custody-Trail) | Tamper-evident audit trail system |

## What is Velocity Drone?

Velocity Drone is a production-ready autonomous agent that:

- Runs as a **Windows tray app** or **headless Docker container**
- Exposes **13+ MCP tools** for screen capture, input simulation, file management, and shell commands
- Maintains a **tamper-evident custody trail** for every action
- Supports **relay server architecture** for drone-to-drone communication
- Provides **autonomous behavior** via configurable rules

## Key Features

- **181 tests passing** — unit, integration, concurrency stress, E2E
- **Zero warnings** — clean build on .NET 10 preview
- **Security hardened** — constant-time auth, rate limiting, send locks, TLS enforcement
- **Docker-ready** — health checks, non-root container, multi-stage build
- **Fully documented** — 9 docs + wiki covering every aspect

## Quick Start

```bash
# Docker (recommended)
docker build -t velocity-drone:latest .
docker run -d --name drone \
  -e DRONE_MCP_TOKEN=your-secret-token \
  -e DRONE_ALLOW_INSECURE_HTTP=1 \
  -p 9100:9100 \
  velocity-drone:latest

# Check health
curl http://localhost:9100/health/live
```

## Project Status

**Version:** 1.0.0
**Build:** 0 errors, 0 warnings
**Tests:** 181 passed, 0 failed
**Docker:** Builds, runs, healthy
**Security:** All audit findings closed

---

*Last updated: 2026-08-28*
