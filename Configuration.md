# Configuration

## Overview

Configuration is resolved in priority order (highest first):

1. **Environment variables** — Override any setting at runtime
2. **appsettings.json** — Persistent configuration file
3. **Defaults** — Hardcoded in `DroneConfig`

## Core Settings

| Setting | Env Variable | Default | Description |
|---------|-------------|---------|-------------|
| `DroneId` | `DRONE_ID` | `"Drone"` | Unique identity for this agent |
| `Mode` | `DRONE_MODE` | `"Full"` | `Full` (tray app) or `Headless` (Docker/VMs) |
| `Role` | `DRONE_ROLE` | `"Standalone"` | `Standalone`, `Server`, or `Client` |

## MCP Server

| Setting | Env Variable | Default | Description |
|---------|-------------|---------|-------------|
| — | `DRONE_MCP_URL` | `http://+:9100` | MCP WebSocket listen URL |
| — | `DRONE_MCP_TOKEN` | `""` | MCP authentication token |
| — | `DRONE_ALLOW_INSECURE_HTTP` | _(not set)_ | Set to `1` to allow non-TLS MCP |
| `Mcp.BufferPath` | — | `"nmcp_mcp.bin"` | NMCP buffer file path |
| `Mcp.BufferSize` | — | `1048576` (1 MB) | NMCP buffer size |

## Relay Server

| Setting | Env Variable | Default | Description |
|---------|-------------|---------|-------------|
| `Relay.Enabled` | — | auto (by role) | Enable relay server |
| `Relay.Port` | `DRONE_RELAY_PORT` | `9200` | Relay listen port |
| `Relay.ApiKey` | `DRONE_RELAY_KEY` | `""` | API key for drone authentication |
| `Relay.RelayUrl` | `DRONE_RELAY_URL` | `""` | External relay URL (client role) |
| `Relay.MaxConnections` | — | `32` | Max concurrent connections |
| `Relay.MaxMessagesPerSecond` | `DRONE_RELAY_RATE_LIMIT` | `30` | Per-drone rate limit |
| `Relay.MaxUploadSize` | — | `104857600` (100 MB) | Max upload size |
| `Relay.StorageQuotaBytes` | — | `1073741824` (1 GB) | Total storage quota |
| `Relay.TlsCertificatePath` | `DRONE_RELAY_TLS_CERT` | `""` | PFX certificate path |
| `Relay.TlsCertificatePassword` | `DRONE_RELAY_TLS_PASS` | `""` | PFX password (env var only) |

## Uplink (Velocity Connection)

| Setting | Env Variable | Default | Description |
|---------|-------------|---------|-------------|
| `Uplink.Transport` | — | `"auto"` | `auto`, `websocket`, or `shmem` |
| `Uplink.WebSocketUrl` | `DRONE_WS_URL` | `""` | Uplink WebSocket URL |
| `Uplink.BufferPath` | — | `"nmcp_drone.bin"` | NMCP buffer path |
| `Uplink.BufferSize` | — | `4194304` (4 MB) | Buffer size |
| `Uplink.AutoReconnect` | — | `true` | Auto-reconnect on disconnect |
| `Uplink.MaxReconnectAttempts` | — | `10` | Max reconnection attempts |

## Messenger

| Setting | Env Variable | Default | Description |
|---------|-------------|---------|-------------|
| `Messenger.ServerUrl` | — | `""` | Messenger server URL |
| `Messenger.ConnectionSecret` | — | `""` | Authentication secret |
| `Messenger.AutoReconnect` | — | `true` | Auto-reconnect |

## Share

| Setting | Env Variable | Default | Description |
|---------|-------------|---------|-------------|
| `Share.Enabled` | — | `false` | Enable share connector |
| `Share.ServerUrl` | — | `""` | Share server URL |
| `Share.AdminApiKey` | — | `""` | Admin API key |
| `Share.WebSocketToken` | — | `""` | WebSocket auth token |

## Remote

| Setting | Env Variable | Default | Description |
|---------|-------------|---------|-------------|
| `Remote.ServerUrl` | — | `""` | Remote server URL |
| `Remote.ApiKey` | — | `""` | API key |

## Autonomy

| Setting | Env Variable | Default | Description |
|---------|-------------|---------|-------------|
| `Autonomy.Enabled` | — | `true` | Enable autonomy engine |
| `Autonomy.RulesPath` | — | `"rules.json"` | Behavior rules file |
| `Autonomy.ScreenMonitorIntervalSec` | — | `0` | Screen monitor interval (0=disabled) |
| `Autonomy.SystemMetricsIntervalSec` | — | `30` | System metrics interval |
| `Autonomy.ProcessMonitorIntervalSec` | — | `10` | Process monitor interval |
| `Autonomy.ScheduledTaskPollSec` | — | `60` | Scheduled task poll interval |

## Custody Trail

| Setting | Env Variable | Default | Description |
|---------|-------------|---------|-------------|
| — | `DRONE_CUSTODY_PATH` | `./custody/drone-custody.jsonl` | Local custody log path |
| — | `DRONE_CUSTODY_SERVER` | _(none)_ | CustodyServer URL for streaming |

## CustodyServer (Standalone)

| Setting | Env Variable | Default | Description |
|---------|-------------|---------|-------------|
| — | `CUSTODY_STORAGE_PATH` | `./custody-data` | Storage directory |
| — | `CUSTODY_LISTEN_URL` | `http://+:5010/` | Listen URL |

## Miscellaneous

| Setting | Env Variable | Default | Description |
|---------|-------------|---------|-------------|
| — | `DRONE_ALLOWED_PATHS` | _(all)_ | Comma-separated allowed paths |
| — | `DRONE_SHARE_PATH` | _(none)_ | Shared files storage path |
| — | `DRONE_SHUTDOWN_TIMEOUT` | `15` | Graceful shutdown timeout (seconds) |
| — | `DRONE_INSTALL_DIR` | AppContext.BaseDirectory | Base directory for updates |
| — | `DRONE_UPDATE_SCRIPT` | `update-drone.bat` | Update script path |

## Docker Environment

Default environment variables in Dockerfile:

```dockerfile
ENV DRONE_MODE=headless
ENV DRONE_MCP_URL=http://0.0.0.0:9100
ENV DRONE_ALLOW_INSECURE_HTTP=1
```

Override at runtime:
```bash
docker run -d \
  -e DRONE_MCP_TOKEN=your-secret-token \
  -e DRONE_RELAY_KEY=your-relay-key \
  -e DRONE_ALLOWED_PATHS=/data \
  -p 9100:9100 \
  velocity-drone:latest
```

## Configuration Validation

`DroneConfig.Validate()` checks:
- `DroneId` must not be empty
- `Mode` must be `Full` or `Headless`
- `Uplink.BufferSize` must be > 0 and ≤ 64MB
- `Mcp.BufferSize` must be > 0 and ≤ 64MB
- `Relay.Port` must be 1-65535
- `Relay.MaxConnections` must be 1-1000
- URLs must be valid if provided

Invalid configuration throws at startup — the agent will not start with bad config.

## Example appsettings.json

```json
{
  "Drone": {
    "DroneId": "workstation-1",
    "Mode": "Full",
    "Role": "Standalone",
    "Uplink": {
      "Transport": "auto",
      "WebSocketUrl": "wss://uplink.example.com/ws/drone"
    },
    "Messenger": {
      "ServerUrl": "wss://messenger.example.com/ws",
      "ConnectionSecret": "your-secret"
    },
    "Share": {
      "Enabled": true,
      "ServerUrl": "http://share.example.com:5003",
      "AdminApiKey": "your-api-key"
    },
    "Remote": {
      "ServerUrl": "wss://remote.example.com/nmcp",
      "ApiKey": "your-api-key"
    },
    "Relay": {
      "Enabled": true,
      "Port": 9200,
      "ApiKey": "relay-key"
    },
    "Autonomy": {
      "Enabled": true,
      "RulesPath": "rules.json"
    },
    "Mcp": {
      "BufferPath": "nmcp_mcp.bin",
      "BufferSize": 1048576
    }
  }
}
```

---

*See the [configuration reference](https://github.com/UnitBuilds-CC/V.E.L.O.C.I.T.Y.-Drone/blob/main/docs/configuration.md) for complete details.*
