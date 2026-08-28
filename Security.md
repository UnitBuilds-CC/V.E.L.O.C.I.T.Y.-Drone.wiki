# Security

Velocity Drone has undergone three dedicated security audit passes. Every finding has been addressed and verified.

## Authentication & Authorization

### MCP Authentication
- Bearer token authentication via `DRONE_MCP_TOKEN`
- Constant-time comparison using `CryptographicOperations.FixedTimeEquals`
- Temporary token generation (written to stderr, not logs) if no token configured

### API Key Authentication
- All API keys use constant-time comparison
- Keys accepted via headers only (not query strings)
- Empty keys rejected

### TLS Enforcement
- MCP server refuses to start without TLS unless `DRONE_ALLOW_INSECURE_HTTP=1`
- Production deployments should use HTTPS or terminate TLS at reverse proxy

## Rate Limiting

| Component | Limit | Scope | Algorithm |
|-----------|-------|-------|-----------|
| MCP WebSocket | 20 req/s | Per client | Token bucket |
| EmbeddedFileServer | 30 req/s | Per IP | Token bucket |
| MessengerRelay | 30 msg/s (configurable) | Per drone | Token bucket |
| RelayServer | 64 concurrent | Global | Semaphore |

## WebSocket Safety

### Send Locks
Every WebSocket connection uses per-client `SemaphoreSlim` write locks:

| Component | Lock Type |
|-----------|-----------|
| McpServer | `_clientWriteLocks` (per-client) |
| MessengerRelay | `_clientSendLocks` (per-client) |
| RemoteBridge | `_sendLocks` (per-connection) |
| EmbeddedRelayFileServer | `_notificationSendLocks` (per-client) |
| VelocityConnection | `_wsSendLock` (instance) |
| MessengerConnector | `_sendLock` (instance) |
| RemoteConnector | `_sendLock` (instance) |

### Message Size Limits

| Component | Limit | Purpose |
|-----------|-------|---------|
| McpServer | 10 MB | Prevent OOM |
| VelocityConnection | 10 MB | Prevent OOM |
| MessengerConnector | 10 MB | Prevent OOM |
| RemoteConnector | 64 MB | Large screen frames |
| CustodyServerHost | 50 MB | Batch custody reports |
| MessengerRelay | 256 KB | Message routing |

### Connection Limits

| Component | Max Connections |
|-----------|----------------|
| MCP WebSocket | 16 |
| CustodyServer | 256 |
| RelayServer | Configurable (default 32) |

## Input Validation

### Shell Commands
- Blocked characters: `| & ; \` $ ( ) > < ^ % ! \n \r`
- Null bytes rejected
- Length limit: 8192 characters
- Blocked commands: `format`, `del /s`, `rm -rf /`, `mkfs`, `dd if=/dev/zero`, `diskpart`, `reg delete`, `powershell -enc`, `fdisk`, `parted`

### File Paths
- Path traversal protection (`..` resolution)
- Symlink/reparse point detection
- Null byte rejection
- Tilde expansion blocked

### Upload Size
- 100MB maximum
- Bounded read loop (prevents OOM even with lying Content-Length)

### Click Coordinates
- Bounds: -10000 to 10000

## Constant-Time Comparisons

All security-critical comparisons use `CryptographicOperations.FixedTimeEquals`:

- MCP auth tokens
- Relay API keys
- File server API keys
- Custody record hash verification
- Custody binary Merkle root verification
- Custody chain Merkle root verification

## CORS & Security Headers

### CORS
- No wildcard CORS on any endpoint
- No origin reflection
- Native clients (no Origin header) allowed

### Security Headers
All HTTP endpoints include:
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `Cache-Control: no-store`

## Supply Chain Security

### CI Actions
All GitHub Actions pinned to commit SHAs:
- `actions/checkout@f548e57e544e1ff5a4c46bf1e1b8685f8e4a348a`
- `actions/setup-dotnet@bbbb8c9ab609f9ab643834ffe948a0f577bc4c0c`
- `azure/login@d90bae5347f733e8026acdee0e5e0f3b5ae6fca6`
- `appleboy/ssh-action@c4f70287fc37c43b14b30b407224bbbc8e8c6327`

### DLL Integrity
`Drone.Native/checksums.sha256` contains SHA-256 hashes:
```
475c906a248398cfd5c7acb87315fa54842a5a684d02b98a188cfb20676759c6  velocity_delta.dll
8cdb96279aa9f7d5a0f749b641b336be99335242432113a76f4d20200f7a4b4b  velocity_v2_ffi.dll
```

### Dependabot
Automated dependency updates for:
- NuGet packages
- GitHub Actions
- Cargo (Rust)

### Deploy Gate
CI deploy workflow requires build+test job to pass first.

## Error Handling

### No Silent Catches
Zero silent `catch {}` blocks in production code. All exception handlers log the failure.

### Audit Failure Tracking
`AuditLogger` tracks failed write count via `FailedWrites` property.

### Error Sanitization
Error responses never expose internal details:
- `UnauthorizedAccessException` → "Access denied"
- `FileNotFoundException` → "File not found"
- `OperationCanceledException` → "Operation cancelled"
- All others → "Internal error"

## Custody Trail Integrity

### Hash Encoding
Length-prefixed binary encoding prevents field boundary ambiguity:
```csharp
void WriteField(string? value) {
    var bytes = Encoding.UTF8.GetBytes(value ?? "");
    writer.Write(bytes.Length);  // Length prefix
    writer.Write(bytes);          // Field value
}
```

### Constant-Time Merkle Verification
All Merkle root comparisons use `FixedTimeEquals`:
- `CustodyBinarySerializer.DeserializeBatch()`
- `CustodyChain.VerifyBatchMerkleRoot()`
- `CustodyLogStore.VerifyBatchMerkleRoot()`

### TOCTOU Guards
Shared memory state transitions re-verify state before committing:
```csharp
// Client side
if (_view.ReadByte(ReqStateOffset) != StateIdle) return; // Re-verify
_view.Write(ReqStateOffset, StateReqReady);

// Server side
if (view.ReadByte(ReqStateOffset) != StateReqReady) continue; // Re-verify
view.Write(ReqStateOffset, StateProcessing);
```

## Self-Update Integrity

- Requires `.sha256` sidecar file alongside new binary
- SHA-256 checksum verified before applying update
- Rejects update if checksum file missing or mismatched

## Security Checklist

Before deploying to production:

- [ ] Set `DRONE_MCP_TOKEN` to a strong random value
- [ ] Set `DRONE_ALLOWED_PATHS` to restrict file access
- [ ] Use TLS for WebSocket connections or terminate at reverse proxy
- [ ] Set `DRONE_ALLOW_INSECURE_HTTP=1` only when TLS is terminated at reverse proxy
- [ ] Store custody logs in a directory with restricted permissions
- [ ] Rotate `ConnectionSecret` and `AdminApiKey` regularly
- [ ] Monitor custody trail for chain breaks (indicates tampering)
- [ ] Keep .NET runtime updated
- [ ] Verify DLL checksums after clone
- [ ] Configure Dependabot for automated dependency updates

---

*See the [production hardening documentation](https://github.com/UnitBuilds-CC/V.E.L.O.C.I.T.Y.-Drone/blob/main/docs/production-hardening.md) for implementation details.*
