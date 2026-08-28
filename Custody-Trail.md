# Custody Trail

## Overview

Every action the Velocity Drone agent takes is recorded in a **tamper-evident, hash-chained audit trail**. Records are produced locally (offline-resilient) and streamed in real-time to a central CustodyServer.

```
Drone (local)                              CustodyServer (central)
┌──────────────────────┐                   ┌─────────────────────────┐
│ CustodyAuditLogger    │   NMCP frame 40   │ Per-drone timelines     │
│  ├─ SHA-256 hash chain│──────────────────▶│  ├─ chain validation    │
│  ├─ monotonic sequence│   CustodyReport   │  └─ sequence ordering   │
│  └─ correlation ID    │                   │                         │
│                       │                   │ Merged global timeline  │
│ CustodyReporter       │◀─────────────────│  ├─ by timestamp        │
│  └─ batch (5s / 50)   │   HTTP + WS      │  └─ query API           │
│                       │   query/stream    │                         │
│ Local JSON-lines file │                   │ WebSocket broadcast     │
│  └─ offline resilience│                   │  └─ real-time events    │
└──────────────────────┘                   └─────────────────────────┘
```

## Components

| Component | Module | Purpose |
|-----------|--------|---------|
| `CustodyRecord` | Core | Hash-chained record with SHA-256 content hash |
| `CustodyChain` | Core | Thread-safe chain manager with monotonic sequence |
| `CorrelationTracker` | Core | Cross-machine correlation IDs |
| `CustodyAuditLogger` | Core | Produces records, writes local JSON-lines, ring buffer |
| `CustodyBinarySerializer` | Core | Binary serialization with Merkle batch roots |
| `CustodyReporter` | Services | Background batch+stream to CustodyServer |
| `CustodyLogStore` | Custody | Server-side append-only storage |
| `CustodyServerHost` | Custody | WebSocket ingestion, HTTP query, stream broadcast |
| `CustodyQueryEngine` | Custody | Query by drone, time, correlation, event type |

## Record Structure

```csharp
public class CustodyRecord
{
    public string DroneId { get; set; }           // Agent identity
    public string EventId { get; set; }           // DroneId:Sequence
    public long Sequence { get; set; }            // Monotonic counter
    public DateTime Timestamp { get; set; }       // UTC timestamp
    public string EventType { get; set; }         // tool_call, connection, security, cross_machine
    public string TargetSystem { get; set; }      // local, drone:xyz, share-server
    public string Action { get; set; }            // run_command, read_file, send_message
    public string? Arguments { get; set; }        // Sanitized arguments
    public string? Result { get; set; }           // Success/failure summary
    public bool Success { get; set; }             // Action outcome
    public string? CorrelationId { get; set; }    // Cross-machine correlation
    public string PrevHash { get; set; }          // Previous record's hash
    public string Hash { get; set; }              // This record's content hash
    public string MerkleRoot { get; set; }        // Batch Merkle root
}
```

## Hash Chain

Each record's hash is computed from its content using length-prefixed binary encoding:

```csharp
public string ComputeHash()
{
    using var ms = new MemoryStream();
    using var writer = new BinaryWriter(ms);
    
    void WriteField(string? value) {
        var bytes = Encoding.UTF8.GetBytes(value ?? "");
        writer.Write(bytes.Length);  // Length prefix
        writer.Write(bytes);          // Field value
    }
    
    WriteField(DroneId);
    WriteField(EventId);
    writer.Write(Sequence);
    writer.Write(Timestamp.Ticks);
    WriteField(EventType);
    WriteField(TargetSystem);
    WriteField(Action);
    WriteField(Arguments);
    WriteField(Result);
    writer.Write(Success);
    WriteField(CorrelationId);
    
    writer.Flush();
    return Convert.ToHexString(SHA256.HashData(ms.ToArray()));
}
```

The `PrevHash` field links each record to the previous one, creating an immutable chain.

## Merkle Batch Verification

Records are batched (5 seconds or 50 records) and assigned a Merkle root for O(log N) verification:

```
Records: [R1, R2, R3, R4]
Hashes:  [H1, H2, H3, H4]

Level 0: [H1, H2, H3, H4]
Level 1: [Hash(H1+H2), Hash(H3+H4)]
Level 2: [Hash(Hash(H1+H2) + Hash(H3+H4))] = Merkle Root
```

The Merkle root is stored in each record's `MerkleRoot` field.

## Constant-Time Verification

All hash comparisons use `CryptographicOperations.FixedTimeEquals` to prevent timing side-channels:

- `CustodyRecord.VerifyHash()` — Record integrity
- `CustodyRecord.VerifyChain()` — Chain continuity
- `CustodyBinarySerializer.DeserializeBatch()` — Merkle root verification
- `CustodyChain.VerifyBatchMerkleRoot()` — Batch integrity
- `CustodyLogStore.VerifyBatchMerkleRoot()` — Server-side verification

## Local Storage

Records are written to local JSON-lines files for offline resilience:

```
custody/
├── drone-custody-2024-01-01.jsonl
├── drone-custody-2024-01-02.jsonl
└── drone-custody-2024-01-03.jsonl
```

Each line is a complete JSON record:
```json
{"droneId":"Drone","eventId":"Drone:1","sequence":1,"timestamp":"2024-01-01T00:00:00Z","eventType":"tool_call","action":"run_command","success":true,"hash":"abc123...","prevHash":""}
```

Files rotate daily and when they exceed 50MB.

## Ring Buffer

In-memory ring buffer (1000 records) for fast streaming:

```csharp
private readonly CustodyRecord?[] _ringBuffer = new CustodyRecord[1000];
private int _ringWritePos;
private int _ringCount;
```

Used by `CustodyReporter` to stream records to CustodyServer.

## CustodyServer

### Storage

Server-side storage with per-drone files and merged timeline:

```
custody-data/
├── drones/
│   ├── drone-1-custody-2024-01-01.jsonl
│   └── drone-2-custody-2024-01-01.jsonl
└── custody-merged-2024-01-01.jsonl
```

### Validation

On receipt, CustodyServer validates:
1. Hash chain continuity (PrevHash matches previous record)
2. Record hash integrity (ComputeHash matches Hash field)
3. Merkle root (if batch has MerkleRoot assigned)

Invalid records are rejected and logged.

### Query API

```bash
# Query by drone
curl "http://custody-server:5010/custody?drone=Drone"

# Query by time range
curl "http://custody-server:5010/custody?from=2024-01-01&to=2024-12-31"

# Query by correlation ID
curl "http://custody-server:5010/custody?correlation=corr-abc123"

# Query by event type
curl "http://custody-server:5010/custody?eventType=security"
```

### Real-Time Streaming

Connect via WebSocket to receive real-time custody events:

```bash
wscat -c ws://custody-server:5010/ws
```

Events are broadcast as JSON arrays of `CustodyRecord` objects.

## Correlation Tracking

Cross-machine actions are linked via correlation IDs:

```csharp
var correlationId = _correlations.Create(DroneId, "cross_machine_action", "Description");
_correlations.RecordStep(correlationId, DroneId, "action");
```

Correlation IDs follow the format: `corr-{droneId}-{timestamp}-{random}`

## Security

### Tamper Evidence

Any modification to a record breaks the hash chain:
- Changing a field changes the Hash
- Changing the Hash breaks the next record's PrevHash
- Changing any record in a batch invalidates the Merkle root

### Constant-Time Comparisons

All hash comparisons use `FixedTimeEquals` to prevent timing attacks that could allow iterative hash guessing.

### Length-Prefixed Encoding

Field boundaries are unambiguous (no delimiter collisions):
```
[4 bytes: length][N bytes: value][4 bytes: length][N bytes: value]...
```

## NMCP Frame Types

| Type | Code | Direction | Purpose |
|------|------|-----------|---------|
| `CustodyReport` | 40 | Drone → Server | Batch of hash-chained records |
| `CustodyQuery` | 41 | Drone → Server | Query request |
| `CustodyTimeline` | 42 | Server → Client | Query response |
| `CustodyStream` | 43 | Server → Clients | Real-time broadcast |
| `CustodyBinary` | 44 | Drone → Server | Binary Merkle frame |

## Binary Custody Frames

NMCP Merkle frame format for high-performance batch transfer:

```
[4 bytes: magic "NMCP"]
[32 bytes: Merkle root]
[N × 256 bytes: records]
```

Each record is fixed-width 256 bytes:
- Content hash: 32 bytes
- Prev hash: 32 bytes
- Merkle root: 32 bytes
- Timestamp: 8 bytes (UTC ticks)
- Sequence: 8 bytes
- Event type: 2 bytes
- Success: 1 byte
- Drone ID: 48 bytes (UTF-8, null-padded)
- Action: 48 bytes (UTF-8, null-padded)
- Correlation ID: 40 bytes (UTF-8, null-padded)
- Target system: 4 bytes

---

*See the [custody trail documentation](https://github.com/UnitBuilds-CC/V.E.L.O.C.I.T.Y.-Drone/blob/main/docs/custody-trail.md) for complete details.*
