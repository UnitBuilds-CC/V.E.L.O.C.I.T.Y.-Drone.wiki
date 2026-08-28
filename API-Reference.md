# API Reference

## MCP Tools

Connect via WebSocket to `ws://localhost:9100/mcp/` with bearer token authentication.

### Screen Tools

| Tool | Parameters | Returns | Description |
|------|-----------|---------|-------------|
| `capture_screen` | — | `{image, format}` | Capture full screen as base64 PNG |
| `capture_window` | `{title}` | `{image, format, title}` | Capture window by title |
| `get_pixel_color` | `{x, y}` | `{r, g, b}` | Get RGB color at coordinates |
| `get_screen_size` | — | `{width, height}` | Get screen resolution |

### Input Tools

| Tool | Parameters | Returns | Description |
|------|-----------|---------|-------------|
| `type_text` | `{text}` | `{success}` | Type text via keystrokes |
| `press_key` | `{key}` | `{success}` | Press a key (e.g., "Enter", "Escape") |
| `move_mouse` | `{x, y}` | `{success}` | Move mouse cursor |
| `click` | `{x, y, button?}` | `{success}` | Click at coordinates |
| `drag` | `{fromX, fromY, toX, toY}` | `{success}` | Drag from point to point |
| `scroll` | `{deltaX?, deltaY?}` | `{success}` | Scroll by delta |

### System Tools

| Tool | Parameters | Returns | Description |
|------|-----------|---------|-------------|
| `run_command` | `{command, args?, workingDir?}` | `{exitCode, stdout, stderr, durationMs}` | Execute shell command (60s timeout) |
| `list_processes` | — | `{count, top50}` | List top 50 processes by memory |
| `kill_process` | `{processId}` | `{success, processId}` | Kill process by PID |
| `get_system_info` | — | `{hostname, os, cpu, memoryMB, ...}` | Get system information |
| `get_drone_status` | — | Full status object | Comprehensive drone status |

### File Tools

| Tool | Parameters | Returns | Description |
|------|-----------|---------|-------------|
| `read_file` | `{path}` | `{content, path}` | Read file (path must be allowed) |
| `write_file` | `{path, content}` | `{success, path}` | Write file (creates directories) |
| `list_dir` | `{path?}` | `{path, count, entries}` | List directory |
| `find_file` | `{path?, pattern?}` | `{count, files}` | Find files by pattern |

### Clipboard Tools

| Tool | Parameters | Returns | Description |
|------|-----------|---------|-------------|
| `clipboard_get` | — | `{text, length}` | Get clipboard text |
| `clipboard_set` | `{text}` | `{success}` | Set clipboard text |

### Window Tools

| Tool | Parameters | Returns | Description |
|------|-----------|---------|-------------|
| `list_windows` | — | `{count, windows}` | List visible windows |
| `focus_window` | `{title}` | `{success, title}` | Focus window by title |
| `close_window` | `{title}` | `{success}` | Close window by title |

### Example: MCP Tool Call

```json
// Request
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"run_command","arguments":{"command":"hostname"}}}

// Response
{"jsonrpc":"2.0","id":1,"result":{"content":[{"type":"text","text":"{\"exitCode\":0,\"stdout\":\"my-host\",\"stderr\":\"\",\"durationMs\":15}"}]}}
```

## HTTP Endpoints

### Health Endpoints

#### GET /health/live
Liveness probe — is the process alive?

```bash
curl http://localhost:9100/health/live
```
```json
{"status":"alive"}
```

#### GET /health/ready
Readiness probe — can the server accept traffic?

```bash
curl http://localhost:9100/health/ready
```
```json
{"status":"ready","tools":13}
```

#### GET /health
Full health status.

```bash
curl http://localhost:9100/health
```
```json
{
  "status": "healthy",
  "uptimeSec": 3600,
  "connectedClients": 2,
  "totalRequests": 1500,
  "totalErrors": 3,
  "totalRejected": 0,
  "toolsAvailable": 13,
  "tls": false,
  "maxConnections": 16,
  "custodySequence": 42,
  "custodyHash": "a1b2c3d4...",
  "messengerConnected": true,
  "uplinkConnected": true,
  "remoteConnected": true
}
```

### CustodyServer Endpoints

#### GET /custody
Query custody records.

```bash
curl "http://custody-server:5010/custody?drone=Drone&from=2024-01-01&to=2024-12-31&eventType=tool_call"
```

Query parameters:
- `drone` — Filter by drone ID
- `from` — Start time (ISO 8601)
- `to` — End time (ISO 8601)
- `correlation` — Filter by correlation ID
- `eventType` — Filter by event type

Response:
```json
{
  "count": 42,
  "records": [
    {
      "droneId": "Drone",
      "eventId": "Drone:1",
      "sequence": 1,
      "timestamp": "2024-01-01T00:00:00Z",
      "eventType": "tool_call",
      "action": "run_command",
      "success": true,
      "hash": "abc123...",
      "prevHash": ""
    }
  ]
}
```

#### GET /health (CustodyServer)
CustodyServer health status.

```bash
curl http://custody-server:5010/health
```
```json
{
  "status": "healthy",
  "totalRecords": 1000,
  "droneCount": 5,
  "streamClients": 2,
  "droneIds": ["drone-1", "drone-2"]
}
```

## WebSocket Protocol

### MCP WebSocket

Connect to `ws://localhost:9100/mcp/` with bearer token:

```
Authorization: Bearer your-secret-token
```

#### JSON-RPC 2.0 Methods

**initialize**
```json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"client","version":"1.0"}}}
```

**tools/list**
```json
{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}
```

**tools/call**
```json
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"tool_name","arguments":{...}}}
```

### CustodyServer WebSocket

Connect to `ws://custody-server:5010/ws` to receive real-time custody events.

Events are broadcast as JSON arrays of `CustodyRecord` objects.

### Relay WebSocket

Connect to `ws://localhost:9200/relay/messenger/` for messenger relay.

Headers:
```
X-Api-Key: your-relay-key
```

Query parameters:
```
?username=drone-1
```

## Rate Limits

| Endpoint | Limit | Scope |
|----------|-------|-------|
| MCP WebSocket | 20 req/s | Per client |
| File server | 30 req/s | Per IP |
| Relay messenger | 30 msg/s | Per drone |
| Relay total | 64 concurrent | Global |

## Error Responses

All errors follow JSON-RPC 2.0 format:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32600,
    "message": "Invalid Request"
  }
}
```

Standard error codes:
- `-32700` — Parse error
- `-32600` — Invalid request
- `-32601` — Method not found
- `-32602` — Invalid params
- `-32603` — Internal error
- `-32000` — Rate limit exceeded

---

*See the [NMCP protocol specification](https://github.com/UnitBuilds-CC/V.E.L.O.C.I.T.Y.-Drone/blob/main/docs/nmcp-protocol.md) for binary protocol details.*
