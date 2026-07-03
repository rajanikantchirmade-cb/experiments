# DCP Server Architecture

This document describes the server-side architecture of the Database Change Protocol (DCP) as implemented in `kv_engine`. It covers the major components, their relationships, threading model, locking hierarchy, and the end-to-end data flows for the key operational scenarios.

---

## Table of Contents

1. [Component Overview](#1-component-overview)
2. [Connection Layer](#2-connection-layer)
3. [Stream Layer](#3-stream-layer)
4. [Backfill Layer](#4-backfill-layer)
5. [Checkpoint Layer](#5-checkpoint-layer)
6. [Flow Control](#6-flow-control)
7. [Threading Model](#7-threading-model)
8. [Locking Hierarchy](#8-locking-hierarchy)
9. [Key Data Flows](#9-key-data-flows)

---

## 1. Component Overview

The DCP server implementation is split across two roles — **Producer** and **Consumer** — each composed of a connection object, per-VBucket stream objects, and shared infrastructure components.

```
┌─────────────────────────────────────────────────────────────────┐
│                        DCP Producer Side                        │
│                                                                 │
│  DcpProducer ──── streams[] (AtomicHashArray, one per VBucket)  │
│       │                │                                        │
│       │         ActiveStream ── CheckpointCursor                │
│       │                │              │                         │
│       │         BackfillManager  CheckpointManager              │
│       │                │                                        │
│       │      DCPBackfill (BySeqno | ById/OSO)                   │
│       │                                                         │
│  BufferLog (flow control)                                       │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                        DCP Consumer Side                        │
│                                                                 │
│  DcpConsumer ──── streams[] (one PassiveStream per VBucket)     │
│       │                │                                        │
│       │         PassiveStream ── unackedBytes (flow control)    │
│       │                │                                        │
│       │           VBucket (applies mutations, prepares, etc.)   │
│                                                                 │
│  readyStreamsVBQueue  pendingControls  pendingAddStreams         │
└─────────────────────────────────────────────────────────────────┘
```

### Key Source Files

| Component | File |
|---|---|
| DcpProducer | `engines/ep/src/dcp/producer.cc` / `.h` |
| DcpConsumer | `engines/ep/src/dcp/consumer.cc` / `.h` |
| ActiveStream | `engines/ep/src/dcp/active_stream.cc` / `.h` |
| PassiveStream | `engines/ep/src/dcp/passive_stream.cc` / `.h` |
| Stream (base) | `engines/ep/src/dcp/stream.cc` / `.h` |
| BackfillManager | `engines/ep/src/dcp/backfill_manager.cc` / `.h` |
| DCPBackfill | `engines/ep/src/dcp/dcpbackfill*.cc` / `.h` |
| FlowControl | `engines/ep/src/dcp/flow_control.cc` / `.h` |
| Connection (base) | `engines/ep/src/dcp/connection.cc` / `.h` |
| Protocol types | `engines/ep/src/dcp/dcp_types.h` |

---

## 2. Connection Layer

### DcpProducer

A `DcpProducer` represents a single outbound DCP connection from the server to a downstream consumer (replica, indexer, XDCR, backup tool, etc.). One `DcpProducer` instance handles all VBucket streams on that connection.

**Key responsibilities:**

- Owns an `AtomicHashArray` of `StreamContainer` objects, keyed by VBucket ID. Each container holds an `ActiveStream` shared pointer.
- Drives message delivery through the `step()` loop, which dequeues one item per call from the per-VBucket ready queues and writes it to the network.
- Manages a `BufferLog` that tracks unacknowledged bytes in flight and enforces flow control by pausing `step()` when the buffer is full.
- Owns a `BackfillManager` (held via `folly::Synchronized<shared_ptr<BackfillManager>>`) that schedules disk backfills across all streams on the connection.
- Handles `streamRequest`, `closeStream`, `getFailoverLog`, and control negotiation from the remote consumer.

**Stream delivery loop (`step()`):**

1. Dequeue the next ready VBucket ID from the per-connection `VBReadyQueue`.
2. Acquire the corresponding `ActiveStream`.
3. Call `stream->next()` to get the next `DcpResponse` item.
4. Check `BufferLog` — if the buffer is full, re-enqueue and return `cb::engine_errc::would_block`.
5. Write the item to the connection's send buffer.
6. If the stream has more items, re-enqueue the VBucket ID.

### DcpConsumer

A `DcpConsumer` represents an inbound DCP connection from an upstream producer (typically an active node during rebalance). One `DcpConsumer` manages all passive VBucket streams on that connection.

**Key responsibilities:**

- Owns a map of `PassiveStream` objects, keyed by VBucket ID.
- Manages a `pendingControls` queue for DCP control negotiation messages to be sent to the upstream producer.
- Maintains a `pendingAddStreams` queue for Add Stream requests to be issued.
- Tracks a `readyStreamsVBQueue` of VBuckets whose PassiveStreams have pending operations to process.
- Tracks per-connection unacked bytes for flow control, ACKing the producer when the drain threshold is met.

---

## 3. Stream Layer

### ActiveStream

`ActiveStream` is the producer-side stream for one VBucket. It implements a state machine that drives data delivery from disk (backfill) through in-memory checkpoints to the consumer.

**State machine:**

```
          streamRequest
               │
               ▼
         ┌──────────┐
         │  Pending  │
         └──────────┘
               │ (cursor registered or backfill needed)
       ┌───────┴──────────┐
       │                  │
       ▼                  ▼
┌───────────┐      ┌─────────────┐
│Backfilling│      │  InMemory   │◄──────────────────┐
└───────────┘      └─────────────┘                   │
       │                  │                          │
       │           ┌──────┴──────┐                   │
       │           │             │                   │
       │     (takeover    (slow stream —          (backfill
       │      requested)  cursor dropped)         complete)
       │           │             │                   │
       │           ▼             └──► Backfilling ───┘
       │    ┌─────────────┐
       │    │TakeoverSend │
       │    └─────────────┘
       │           │
       │           ▼
       │    ┌─────────────┐
       │    │TakeoverWait │
       │    └─────────────┘
       │           │
       └─────────► ▼
              ┌──────┐
              │ Dead │
              └──────┘
```

**Backfilling state:** `BackfillManager` is scheduled to perform a disk scan. Items are pushed to `readyQ` as the backfill progresses. The stream remains in this state until the backfill signals completion.

**InMemory state:** A checkpoint cursor is registered in the `CheckpointManager`. `next()` reads items from the cursor's current checkpoint position, pushing them to `readyQ`. If the cursor falls too far behind (checkpoint is about to be expelled), the checkpoint remover marks the stream as slow, the cursor is dropped, and the stream transitions back to Backfilling.

**TakeoverSend / TakeoverWait:** Used during VBucket takeover (rebalance). The stream sends all remaining items, then sets the VBucket state to `pending` on the consumer and waits for acknowledgement before the active declares the takeover complete.

**readyQ:** The queue of `DcpResponse` items ready to be sent. Protected by `streamMutex`. Memory tracked atomically by `readyQueueMemory`.

### PassiveStream

`PassiveStream` is the consumer-side stream for one VBucket. It receives items from the upstream producer and applies them to the local VBucket.

**Key responsibilities:**

- Receives Mutation, Deletion, Expiration, Prepare, Commit, Abort, and SystemEvent messages.
- Validates snapshot marker boundaries; ensures seqno monotonicity.
- Tracks unacked bytes and signals the `DcpConsumer` to send a `BufferAcknowledgement` when the drain ratio or timeout threshold is met.
- On snapshot end, triggers `checkpointManager->createSnapshot()` to close the current in-memory checkpoint and open a new one.
- Manages the `MARKER_FLAG_DISK` / `MARKER_FLAG_MEMORY` distinction to correctly classify flushed vs. in-memory data.

**State machine:**

```
  Pending ──► Reading ──► Dead
```

---

## 4. Backfill Layer

### BackfillManager

`BackfillManager` orchestrates disk backfills for all streams on a single `DcpProducer`. It maintains four queues:

| Queue | Description |
|---|---|
| `initializingBackfills` | Backfills being set up (cursor not yet registered) |
| `activeBackfills` | Backfills currently scanning disk |
| `snoozingBackfills` | Backfills paused due to full stream buffer; re-activated on ACK |
| `pendingBackfills` | Backfills waiting for an active slot (enforces `maxActive` cap) |

All four queues are protected by a single `std::mutex lock`. The lock is always released before any thread pool call or task wake-up to prevent circular waits.

**Scan limits:**

- `maxActive`: maximum number of simultaneously active disk backfills per connection (default 1; configurable up to 64 as of 7.6).
- `scanBuffer`: per-scan item and byte limits that cause a backfill to yield cooperatively within a single task execution.
- `buffer`: per-connection byte limit on unacknowledged backfill data (`dcp_backfill_byte_limit`).

**Stall detection (7.6+):** If an active backfill makes no seqno progress for `dcp_backfill_idle_time` seconds, or if disk space is critically low, the backfill is terminated and its stream set to Dead.

### Backfill Types

```
DCPBackfill (abstract)
    │
    ├── DCPBackfillBySeqno          — sequential seqno range scan
    │       │
    │       ├── DCPBackfillBySeqnoDisk     — disk (KVStore BySeqno cursor)
    │       └── DCPBackfillBySeqnoEphemeral — ephemeral bucket range scan
    │
    └── DCPBackfillById             — collection-ID ordered scan (OSO)
            │
            └── DCPBackfillByIdDisk       — disk (KVStore ById cursor)
```

**BySeqno backfill:** Scans the KVStore in sequence number order across the entire VBucket range (or a seqno sub-range). Produces an ordered snapshot. Used when collection filtering is absent or when OSO is not selected by auto mode.

**ById (OSO) backfill:** Scans the KVStore by collection ID, visiting only documents in the requested collection. Items are not in seqno order; the stream emits an OSO snapshot begin/end markers to inform the consumer. Significantly faster for sparse collections.

---

## 5. Checkpoint Layer

The `CheckpointManager` is the in-memory mutation log for a VBucket. DCP reads from it using a registered cursor.

### Cursor Lifecycle

```
  streamRequest
       │
       ▼
  registerCursorBySeqno()  ← acquires CheckpointManager lock
       │                     (streamMutex must NOT be held — lock-order rule)
       │
       ▼
  CursorRegResult {cursor, tryBackfill}
       │
       ├─ tryBackfill=true  ── transition to Backfilling
       └─ tryBackfill=false ── transition to InMemory; begin cursor reads
```

**Reading from the cursor:** `ActiveStream::next()` (under `streamMutex`) calls `checkpointManager->getItemsForCursor()` which advances the cursor through queued checkpoint items and returns a batch. Items include mutations, deletions, system events, and snapshot marker boundaries.

**Slow stream / cursor drop:** When the checkpoint remover detects that a DCP cursor is blocking checkpoint expulsion, it calls `DcpProducer::handleSlowStream()`. This drops the cursor (`removeCursor()`) and sets `pendingBackfill = true`. On the next `step()` cycle, the stream schedules a new backfill from the dropped position.

### Checkpoint Processor Task

`ActiveStreamCheckpointProcessorTask` is an auxiliary task that wakes up when a checkpoint is created or when a stream transitions to InMemory state. It calls `stream->nextCheckpointItem()` to push items from the new checkpoint into `readyQ` ahead of the `step()` loop, reducing latency for in-memory streaming.

---

## 6. Flow Control

DCP uses an application-level flow control layer (independent of TCP) to prevent a producer from overwhelming a slow consumer.

### Producer Side — BufferLog

`BufferLog` tracks the total bytes of DCP messages that have been sent but not yet acknowledged by the consumer.

```
  BufferLog::write(bytes)   — called when a message is sent
  BufferLog::acknowledge(bytes) — called when BufferAck received
  BufferLog::isFull()       — checked in step(); if true, step() returns would_block
```

`BufferLog` is wrapped in `folly::Synchronized` and accessed under its internal lock.

### Consumer Side — Unacked Bytes

`PassiveStream` tracks `unackedBytes` — the total bytes of received messages not yet acknowledged to the producer.

ACK policy (8.0+):
- Send a `BufferAcknowledgement` when `unackedBytes ≥ (connectionBufferSize × ack_ratio)`, or after `ack_seconds` have elapsed since the last ACK, whichever comes first.
- The connection buffer size is always `dcp_conn_buffer_ratio × bucketQuota`, dynamically reconfigurable.

### Control Negotiation

Flow control is negotiated at connection open time via `DCP_CONTROL` messages:

| Control Key | Effect |
|---|---|
| `connection_buffer_size` | Consumer declares its receive buffer in bytes |
| `dcp_conn_buffer_ratio` | Server-side ratio for buffer sizing |
| `dcp_consumer_flow_control_ack_seconds` | ACK interval by time |
| `dcp_consumer_flow_control_ack_ratio` | ACK interval by fill fraction |

---

## 7. Threading Model

DCP operations are distributed across two thread pools.

### Frontend Threads

Handle all network I/O, connection management, and message dispatch.

| Operation | Thread |
|---|---|
| `streamRequest` | Frontend |
| `step()` — message delivery loop | Frontend |
| Flow control check / BufferLog update | Frontend |
| `closeStream` | Frontend |
| `DcpConsumer::processMessage()` | Frontend |

### AuxIO Threads

Handle disk I/O — primarily backfill execution — and checkpoint cursor operations.

| Operation | Thread |
|---|---|
| Backfill disk scan (KVStore cursor) | AuxIO |
| Cursor registration / removal | AuxIO |
| `ActiveStreamCheckpointProcessorTask` | AuxIO (NonIO pool) |
| ConnManager (NoOp timer, connection cleanup) | AuxIO |

### Thread Interaction

```
Frontend thread                     AuxIO thread
──────────────                      ────────────
step() → stream->next()             backfill scan → pushToReadyQ()
  reads readyQ                        writes readyQ
  (under streamMutex)                 (under streamMutex)

flow control pause                  bytesSent() → wakeUpTask()
  (BufferLog full)                    (releases BackfillManager::lock
                                       before waking thread pool)
```

---

## 8. Locking Hierarchy

DCP uses a strict lock ordering to prevent deadlocks. All lock acquisitions must follow this hierarchy from outermost to innermost:

```
epVbSetMutex                   (KVBucket::vbSetMutex)
  └─► VBucket::stateLock       (folly::SharedMutex; shared for reads, exclusive for writes)
        └─► streamMutex        (std::mutex per stream)
              └─► CheckpointManager internal lock
                    (acquired via registerCursorBySeqno / removeCursor)

BackfillManager::lock          (independent; never nested inside streamMutex)
closeAllStreamsLock             (outermost shutdown lock; nothing nested above it)
BufferLog internal lock        (independent; never nested with streamMutex)
```

**Critical rules:**

- `streamMutex` must **not** be held when calling `registerCursorBySeqno()` or `removeCursor()` — CheckpointManager lock is acquired inside those calls, and holding `streamMutex` first would invert the order.
- `BackfillManager::lock` must be **released** before calling `ExecutorPool::get()->wake()` to avoid a circular wait with the thread pool scheduler.
- When `closeStreamDueToVbStateChange()` is called with a `vbstateLock` already held by the caller, it must call `setDeadWithLock()` rather than `setDead()` to avoid re-acquiring the same lock (MB-36637).
- `StreamContainer::rlock()` must be **released** before calling `stream->setDead()` during `closeAllStreams()` to avoid lock inversion (MB-35073).

**Atomic / lock-free fields:**

| Field | Type | Purpose |
|---|---|---|
| `itemsReady` | `std::atomic<bool>` | Whether stream readyQ is non-empty — checked without `streamMutex` |
| `readyQueueMemory` | `std::atomic<size_t>` | Byte count of readyQ — updated atomically in `pushToReadyQ` |
| `VBReadyQueue` | lock-free MPSC queue | Per-connection queue of VBIDs with ready streams |

---

## 9. Key Data Flows

### 9.1 Stream Request

```
Client sends STREAM_REQUEST
       │
       ▼
DcpProducer::streamRequest()
  1. Acquire VBucket::stateLock (shared)         [held for entire call — MB-67263]
  2. checkConditionsForStreamRequest()
     - validate start/end seqno, vbucket state, rollback check
  3. Create ActiveStream
  4. Insert into streams[] AtomicHashArray
  5. Attempt cursor registration in CheckpointManager
     └─ If cursor registered from requested seqno → InMemory state
     └─ If behind checkpoint → Backfilling state → schedule backfill
  6. Release VBucket::stateLock
  7. Notify stream ready → add VBid to VBReadyQueue
```

### 9.2 Disk Backfill

```
BackfillManager::schedule()
  1. Acquire BackfillManager::lock
  2. Enqueue DCPBackfill in initializingBackfills
  3. Release lock
  4. Wake BackfillTask in AuxIO pool

BackfillTask::run()  [AuxIO thread]
  1. Acquire BackfillManager::lock → pop from initializingBackfills → activeBackfills
  2. DCPBackfill::run()
     a. Open KVStore cursor (BySeqno or ById)
     b. For each item batch:
        i.  Check BackfillManager::bytesCheckAndRead() — pause if buffer full
        ii. Call ActiveStream::backfillReceived() → pushToReadyQ()
            [acquires streamMutex]
        iii. Yield cooperatively after scanBuffer limit
  3. On completion: DCPBackfill::complete()
     - Push snapshot marker + final seqno to readyQ
     - Transition ActiveStream to InMemory
     - Register CheckpointManager cursor from backfill end seqno
```

### 9.3 In-Memory Checkpoint Streaming

```
ActiveStreamCheckpointProcessorTask::run()  [AuxIO thread]
  1. stream->nextCheckpointItem()
     a. Acquire streamMutex
     b. Call checkpointManager->getItemsForCursor()
        [acquires CheckpointManager lock internally]
     c. Push items to readyQ
     d. Release streamMutex
  2. Notify producer → add VBid to VBReadyQueue

DcpProducer::step()  [Frontend thread]
  1. Pop VBid from VBReadyQueue
  2. Acquire stream from streams[]
  3. stream->next() → dequeue one item from readyQ [acquires streamMutex]
  4. Check BufferLog::isFull() → pause if full
  5. Write item to network send buffer
  6. Re-enqueue VBid if stream has more items
```

### 9.4 VBucket Takeover (Rebalance)

```
ns_server sends ADD_STREAM with TAKEOVER flag to consumer node
       │
       ▼
DcpConsumer → upstream producer opens stream with TAKEOVER flag
       │
       ▼
ActiveStream (TakeoverSend state)
  1. Send all remaining in-memory items
  2. Send SET_VBUCKET_STATE(pending) to consumer
       │
       ▼
ActiveStream (TakeoverWait state)
  Acquire: epVbSetMutex → VBucket::stateLock → streamMutex   [MB-36637 lock order]
  3. Set local VBucket state to dead
  4. Wait for SET_VBUCKET_STATE ACK from consumer
       │
       ▼
Consumer receives SET_VBUCKET_STATE(pending)
  PassiveStream applies state change → VBucket becomes pending
  Sends SET_VBUCKET_STATE ACK upstream
       │
       ▼
ActiveStream receives ACK → stream transitions to Dead
ns_server promotes consumer VBucket to active
```

### 9.5 Slow Stream Recovery

```
CheckpointRemover detects DCP cursor blocking checkpoint expulsion
       │
       ▼
DcpProducer::handleSlowStream()
  1. ActiveStream::dropCheckpointCursor_UNLOCKED()
     - acquires VBucket::stateLock → streamMutex
     - calls checkpointManager->removeCursor()
     - sets pendingBackfill = true
  2. scheduleBackfill_UNLOCKED()
     - creates new DCPBackfill from dropped cursor position
     - enqueues in BackfillManager
       │
       ▼
  Stream re-enters Backfilling state
  Backfill scans disk from the last acknowledged seqno
  On completion → registers new cursor → InMemory state
```

---

## See Also

- [Protocol](protocol.md) — full list of DCP commands
- [Concepts](concepts.md) — order, restartability, consistency, performance
- [Flow Control](flow-control.md) — consumer buffer policies in detail
- [Cache Transfer](cache_transfer.md) — File-Based Rebalance pre-stream phase
- [Change Log](changelog.md) — major changes per release
