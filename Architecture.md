# Architecture

## Overview

Velocity Drone follows a modular architecture with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Drone.Agent / Drone.Agent.Headless                 │
│  Entry point · DI wiring · RunDroneAsync                             │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌──────────────────┐ │
│  │ Messenger  │ │  Remote    │ │  Uplink    │ │  Custody         │ │
│  │ Connector  │ │  Connector │ │ (Velocity) │ │  Reporter        │ │
│  └─────┬──────┘ └─────┬──────┘ └─────┬──────┘ └───────┬──────────┘ │
│        │              │              │                  │            │
│  ┌─────┴──────────────┴──────────────┴──────────────────┴────────┐  │
│  │                       McpServer                                │  │
│  │  Tool registration · JSON-RPC 2.0 · NMCP framing               │  │
│  └───────────────────────────┬────────────────────────────────────┘  │
│                              │                                       │
│  ┌────────────┐ ┌────────────┴───┐ ┌────────────┐ ┌──────────────┐ │
│  │  Autonomy  │ │SystemToolReg   │ │   Share    │ │ CustodyAudit │ │
│  │  Engine    │ │(screen, input, │ │  Connector │ │  Logger      │ │
│  │            │ │ clipboard...)  │ │            │ │              │ │
│  └────────────┘ └────────────────┘ └────────────┘ └──────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
```

## Module Map

| Module | Responsibility | Dependencies |
|--------|---------------|--------------|
| **Drone.Agent** | Windows tray app entry point, DI wiring | Core, Services, MCP, System, Autonomy, Native |
| **Drone.Agent.Headless** | Cross-platform headless entry point | Core, Services, MCP, System, Autonomy, Native |
| **Drone.Core** | Shared types, NMCP protocol, custody primitives | — |
| **Drone.Services** | Connectors, relay server, background services | Core, System, Native |
| **Drone.MCP** | MCP server, tool registration, JSON-RPC | Core, Native, System, Services |
| **Drone.System** | Platform abstractions (screen, input, window, process) | Core |
| **Drone.Autonomy** | Rule engine, event bus, behavior rules | Core |
| **Drone.Native** | Rust FFI (delta frames, WebP, Merkle trees) | Core |
| **Drone.Custody** | Standalone custody server | Core, Native |

## Dependency Graph

```
Drone.Agent / Drone.Agent.Headless
├── Drone.Core
├── Drone.Services
│   ├── Drone.Core
│   └── Drone.System
├── Drone.MCP
│   ├── Drone.Core
│   └── Drone.System
├── Drone.Autonomy
│   └── Drone.Core
├── Drone.System
│   └── Drone.Core
└── Drone.Native
    └── Drone.Core

Drone.Custody (standalone server)
└── Drone.Core
```

## Data Flow

### MCP Tool Call Flow

```
MCP Client
    │
    ▼
WebSocket /mcp/
    │
    ▼
McpServer.RunWebSocketAsync()
    │
    ├─► JSON-RPC 2.0 parsing
    │
    ├─► Tool lookup in registry
    │
    └─► Tool handler execution
         │
         ├─► SystemToolRegistrar (screen, input, file, shell)
         │
         └─► Response serialization → WebSocket
```

### Custody Trail Flow

```
Agent Action
    │
    ▼
CustodyAuditLogger.LogToolCall()
    │
    ├─► CustodyChain.NextRecord()
    │   └─► SHA-256 hash chain
    │
    ├─► Ring buffer (in-memory, 1000 records)
    │
    ├─► Local JSON-lines file (offline resilience)
    │
    └─► CustodyReporter (background)
         │
         └─► CustodyServer (central)
              ├─► Hash chain validation
              ├─► Per-drone storage
              └─► WebSocket broadcast
```

### Relay Server Flow

```
Drone A ──► RelayServer ──► Drone B
              │
              ├─► MessengerRelay (message routing)
              ├─► EmbeddedRelayFileServer (file sharing)
              └─► RemoteBridge (screen/input forwarding)
```

## Threading Model

| Component | Threading | Synchronization |
|-----------|-----------|-----------------|
| McpServer | Async WebSocket loop | Per-client `SemaphoreSlim` write locks |
| CustodyAuditLogger | Sync writes under lock | `object _lock` for file I/O |
| CustodyChain | Thread-safe sequence | `lock` for chain operations |
| EventBus | Async publish | Snapshot pattern (copy under lock) |
| CircuitBreaker | Thread-safe state | `Interlocked` operations |
| RelayServer | Async request handling | `SemaphoreSlim` concurrency limit |

## Transport Protocols

### NMCP (Native Message Control Protocol)

Binary protocol for high-performance communication:
- 16-byte header: magic (4) + frame type (4) + payload length (4) + sequence ID (4)
- Frame types: Handshake, JsonRpcRequest, JsonRpcResponse, CustodyReport, etc.
- Merkle tree integrity for custody batches

### JSON-RPC 2.0 (MCP)

Standard MCP protocol over WebSocket:
- `initialize` — Handshake
- `tools/list` — Enumerate available tools
- `tools/call` — Invoke a tool
- `notifications/initialized` — Client ready

### WebSocket (Relay)

Drone-to-drone communication:
- Messenger relay: message routing with rate limiting
- File share: upload/download with quota enforcement
- Remote bridge: screen/input forwarding

## Security Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Security Layers                            │
├─────────────────────────────────────────────────────────────┤
│ 1. Network: TLS enforcement, CORS restrictions              │
│ 2. Auth: Bearer tokens, constant-time comparison            │
│ 3. Rate Limiting: Per-client/per-IP token buckets           │
│ 4. Input Validation: Command blocklist, path traversal      │
│ 5. Concurrency: Send locks, message size limits             │
│ 6. Integrity: Hash chains, Merkle trees, checksums          │
│ 7. Audit: Custody trail, security event logging             │
└─────────────────────────────────────────────────────────────┘
```

## Build System

- **Solution:** `VelocityDrone.slnx` (12 projects)
- **SDK:** .NET 10 preview (`global.json`)
- **Rust:** Native FFI via `Drone.Native/Cargo.toml`
- **Tests:** xUnit (181 tests)
- **CI:** GitHub Actions (SHA-pinned)
- **Docker:** Multi-stage build (Rust + .NET)

---

*See the [architecture documentation](https://github.com/UnitBuilds-CC/V.E.L.O.C.I.T.Y.-Drone/blob/main/docs/architecture.md) for more details.*
