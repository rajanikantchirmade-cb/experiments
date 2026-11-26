# KV-Engine Operations Dashboards

The KV-Engine Operations dashboards provide a centralized framework for
monitoring and diagnosing performance characteristics across Couchbase Data
Service instances. Designed for database administrators, they give real-time
visibility into vital key-value storage metrics, helping isolate latency
bottlenecks and resource constraints.

By aggregating signals across core engine operations, including reads, writes,
DCP replication, compaction, rebalance and node warmup, the dashboards
streamline triage from high-level cluster health down to specific thread pools
and disk subsystems. With predefined threshold bands and targeted panel
layouts, operators can rapidly distinguish between front-end CPU saturation,
memory resident ratio drops, Reader pool queuing and slow disk reads, ensuring
proactive issue resolution and sustained operational stability.

| Dashboard | File |
| :- | :- |
| Health Overview | [health-overview.json](health-overview.json) |
| Read Operations | [read-operations.json](read-operations.json) |
| Write Operations | [write-operations.json](write-operations.json) |
| DCP Operations | [dcp-operations.json](dcp-operations.json) |
| Rebalance (DCP-based) | [rebalance-dcp-operations.json](rebalance-dcp-operations.json) |
| Rebalance (File-based) | [rebalance-file-based-operations.json](rebalance-file-based-operations.json) |
| Compaction Operations | [compaction-operations.json](compaction-operations.json) |
| Warmup Operations | [warmup-operations.json](warmup-operations.json) |

All are Grafana dashboards that query the Data Service Prometheus metrics.
They use `cluster`, `bucket` and `node` template variables; DCP Operations also
has a `conn_type` (Consumer type) variable. Start at Health Overview; it
routes you to the drill-down dashboard for the first check that is not green.

In the drill-down dashboards, each Level 1 and Level 2 metric is a pair of
panels. The left panel is **overall**: every node in the cluster for the
selected bucket, ignoring the Node selector. The right panel is **per node**
and follows the Node selector, so you can pick out one node or compare a few.

## Health Overview

### Purpose

The Health Overview dashboard is the starting point for any Data Service
problem. It puts the "First 5 minutes" health check and the "Is it really the
Data Service?" external-cause check from the Data Service Diagnostic Guide on
one page, each metric shaded against its threshold. Use it to decide whether
the cluster is healthy and, if not, which drill-down dashboard to open: Read,
Write, DCP, Rebalance, Compaction or Warmup.

### Layout

The dashboard has four sections, read top to bottom.

1. **Health check → where to go:** each health check, its attention and
   critical values, and a link to the dashboard that covers it.
2. **At a glance:** twenty-six tiles with the current worst value, coloured by
   band and ordered from most to least severe. Each tile links to its
   drill-down dashboard with the same time range, cluster, bucket and nodes.
3. **External-cause check:** eight host tiles: CPU steal, sys and irq time,
   swap, kernel allocation stalls, disk read and write await, and memcached
   uptime.
4. **Level 1, per-node trends:** memcached CPU, memory used / quota, GET and
   mutation p99, rejected operations and errors, disk write queue, disk usage,
   replication items remaining, operations per second, host CPU breakdown and
   host disk await.

The trend panels are per node only and follow the Node selector. A single node
that diverges from its peers is itself a diagnostic, so compare nodes before
opening a drill-down dashboard. Host metrics (`sys_*`, `sysproc_*`) come from
ns_server and ignore the Bucket selector.

### At-a-glance tiles

Twenty-six tiles show the current worst value across the selected bucket and
nodes. A yellow or red tile tells you which dashboard to open next.

| Tile | Metric | Normal | Attention | Critical | Go to |
| :- | :- | :- | :- | :- | :- |
| Hard OOM /s | `kv_ep_oom_errors` | 0 | None | > 0 | Write |
| Storage failures | `kv_ep_item_flush_failed` + `kv_ep_data_write_failed` + `kv_ep_data_read_failed` | 0 | None | > 0 | Write |
| Compaction failures | `kv_ep_compaction_failed` | 0 | None | > 0 | Compaction |
| Max fragmentation | 1 − `kv_ep_db_data_size_bytes` ÷ `kv_ep_db_file_size_bytes` | < 30% | ≥ 30% | ≥ 50% | Compaction |
| Max disk usage | `sys_disk_usage_ratio` | < 80% | ≥ 80% | ≥ 90% | Compaction |
| memcached RSS / quotas | `sysproc_mem_resident` ÷ sum of `kv_ep_max_size` per node | < 1.0× | ≥ 1.0× | ≥ 1.2× | Write |
| memcached CPU max | `sysproc_cpu_utilization`, proc=memcached | < 75% | > 80% | > 90% | Write |
| TMPFAIL /s | `kv_ep_tmp_oom_errors` | 0 | > 0 | ≥ 1/s | Write |
| Max mem used / quota | `kv_mem_used_bytes` ÷ `kv_ep_max_size` | < 85% | ≥ 85% | ≥ 93% (100% = hard OOM) | Write |
| Max disk write queue | `kv_ep_diskqueue_items` | < 500k | > 500k | > 1M | Write |
| SyncWrite commit p99 | `kv_sync_write_commit_duration_seconds` | < 50 ms | > 50 ms | > 500 ms | Write |
| Mutation p99 | `kv_cmd_duration_seconds`, write opcodes | < 10 ms | > 10 ms | > 50 ms | Write |
| GET p99 | `kv_cmd_duration_seconds`, GET opcodes | < 10 ms | > 10 ms | > 50 ms | Read |
| Min active resident ratio | `kv_vb_perc_mem_resident_ratio`, active | ≈ 100% | < 20% | < 2% | Read |
| bg-fetches/s | `kv_ep_bg_fetched` | Workload baseline | Climbing fast | Not coloured | Read |
| Rebalance stuck alert | `cm_rebalance_stuck` | 0 | None | 1 | Rebalance |
| Rebalance running | `cm_rebalance_in_progress` | 0 / 1 | Not coloured | Not coloured | Rebalance |
| Buckets in degraded mode | `kv_ep_degraded_mode` | 0 | ≥ 1 | Stuck at 1 (not coloured) | Warmup |
| Max replication backlog | `kv_dcp_items_remaining`, replication | Drains to ≈ 0 | Rising | Not coloured | DCP |
| Min replication connections | `kv_dcp_connection_count`, replication | ≥ 1 | None | 0 | DCP |
| Max checkpoint mem / ckpt quota | `kv_ep_checkpoint_memory_bytes` ÷ `kv_ep_checkpoint_memory_quota_bytes` | < 90% | ≥ 90% | ≥ 100% | DCP |
| Auth errors /s | `kv_auth_errors` | 0 | > 0 | Sustained (not coloured) | memcached.log |
| Audit events dropped | `kv_audit_dropped_events` | 0 | None | > 0 | Audit log |
| Max user connections | `kv_user_connections` | Workload baseline | ≥ 50k or steep climb | ~65k | memcached.log |
| Error responses /s | `kv_total_resp_errors` | Workload baseline | Rising | Not coloured | By error type |
| Ops /s | `kv_ops` | Workload baseline | ±50% change | Not coloured | None |

The memcached RSS bands (1.0× / 1.2×), the disk usage bands (80% / 90%) and
the 50k connection attention value are not in the threshold guide; they are
working defaults. RSS above the sum of the bucket quotas risks a kernel
OOM-kill (exit status 137), and compaction needs free space for a second copy
of each file.

### External-cause tiles

| Tile | Metric | Normal | Attention | Critical |
| :- | :- | :- | :- | :- |
| Max CPU steal | `sys_cpu_stolen_rate` | 0 | > 0 | ≥ 10% |
| Max host CPU sys | `sys_cpu_sys_rate` | Low next to user | High with modest user | Not coloured |
| Max host CPU irq | `sys_cpu_irq_rate` | Low | High | Not coloured |
| Max swap used | `sys_swap_used` | 0 | > 0 | Not coloured |
| Alloc stalls /s | `sys_allocstall` | 0 | > 0 | Not coloured |
| Max host write await | `sys_disk_write_time_seconds` ÷ `sys_disk_writes` | < 10 ms | > 10 ms | > 20 ms |
| Max host read await | `sys_disk_read_time_seconds` ÷ `sys_disk_reads` | < 10 ms | > 10 ms | > 20 ms |
| Min memcached uptime | `kv_uptime_seconds` | Longer than the window | Shorter (restart) | Not coloured |

### How to triage with it

Work through the tiles from the top left; they follow the health check order,
most severe first. The first tile that is not green tells you where to go.

1. **Critical first.** Hard OOM, storage failures or compaction failures above
   0 need action now: the bucket is over quota, writes are not being
   persisted, or the disk will fill. Open Write (Memory pressure, Flusher) or
   Compaction.
2. **Rule out the host.** Before deep-diving, check the external-cause row.
   CPU steal above 0, swap in use, kernel allocation stalls or slow disk await
   on every node point at the hypervisor, the OS or the storage, not the Data
   Service. On versions before 7.6.8 confirm memcached CPU with `top`
   (MB-67572).
3. **Memory.** TMPFAIL above 0, memory at 85% of quota or more, or memcached
   RSS above the bucket quotas: open Write and its Memory pressure section.
4. **Latency.** Slow GETs or a falling resident ratio: open Read. Slow
   mutations, slow SyncWrites or a growing disk write queue: open Write.
5. **Cluster operations.** The stuck alert, or rebalance running with flat
   progress: open Rebalance (DCP-based or File-based). Buckets in degraded
   mode or a recent drop in uptime: open Warmup. Replication backlog rising,
   no replication connections or checkpoint memory at 90%: open DCP.
6. **Connections and security.** Auth errors, dropped audit events or a climb
   in user connections have no drill-down dashboard; check memcached.log, the
   audit log and the SDK connection settings.
7. **Find the node.** Use the per-node trends. One node diverging usually
   means its disk, host or network. All nodes together usually means the
   workload or sizing.

## Read Operations

### Purpose

The Read Operations dashboard shows where a slow Couchbase KV GET spends its
time, with each metric shaded against the Level 1 / Level 2 thresholds. Use it
to decide whether slow reads come from the front-end CPU, a low
resident ratio, the Reader thread pool or the disk.

### Layout

The dashboard has four sections, read top to bottom.

1. **GET path → thresholds:** the four stages of a GET and their normal,
   attention and critical values.
2. **At a glance:** eight tiles with the current worst value, coloured by band.
3. **Level 1, triage signals:** GET latency, resident ratio, bg-fetch ratio.
4. **Level 2, drill-down:** memcached CPU, bg_wait, bg_load, KV disk read rate.

### At-a-glance tiles

Eight tiles show the current worst value across the selected bucket and nodes.
A yellow or red tile tells you which panel pair below to open first.

| Tile | Metric | Normal | Attention | Critical |
| :- | :- | :- | :- | :- |
| GET p99 | `kv_cmd_duration_seconds`, GET opcodes | < 10 ms | > 10 ms | > 50 ms |
| memcached CPU max | `sysproc_cpu_utilization` | < 75% | > 80% | > 90% |
| Min active resident ratio | `kv_vb_perc_mem_resident_ratio`, active | ≈ 100% | < 20% | < 2% |
| GET ops/s | `kv_ops`, op=get | Workload baseline | ±50% change | Not coloured |
| bg-fetch per GET | `kv_ep_bg_fetched` ÷ GET ops | Flat | Rising | 10× spike (not coloured) |
| Temp OOM /s | `kv_ep_tmp_oom_errors` | 0 | > 0 | Sustained > 0 |
| bg_wait avg | `kv_bg_wait_seconds` | < 5 ms | > 5 ms | > 10 ms |
| bg_load avg | `kv_bg_load_seconds` | < 10 ms | > 10 ms | > 20 ms |

### Level 1 and Level 2 panels

Level 1 tells you whether reads are slow and whether they are going to disk.
Level 2 tells you which resource is the cause.

| Level | Panel pair | Bands | What it tells you |
| :- | :- | :- | :- |
| 1 | GET latency p99 / p999 | 10 ms / 50 ms | Server-side GET time end to end, including any disk fetch |
| 1 | Active resident ratio | 20% / 2% | Share of active values held in memory; below 20% many GETs go to disk |
| 1 | bg-fetch ratio | None | Share of GETs that needed a disk fetch (cache-miss ratio) |
| 2 | memcached CPU | 80% / 90% | Front-end thread pressure; the overall panel shows average and busiest node |
| 2 | bg_wait p99 / avg | 5 ms / 10 ms | Time a fetch queues for a Reader thread before the disk read starts |
| 2 | bg_load p99 / avg | 10 ms / 20 ms | Time spent in the storage read (Magma or couchstore) |
| 2 | KV disk read rate | None | Bytes/s read by the storage engine; compare with the device's rated throughput |

### How to triage with it

Start at the tiles, confirm in Level 1, then use Level 2 to find the cause. The
first stage that leaves green is usually the bottleneck.

1. **Confirm the slowness is server-side.** If GET p99 is green but the
   application sees slow reads, look at the network or the SDK, not the Data
   Service.
2. **Check whether reads go to disk.** A falling resident ratio together with a
   rising bg-fetch ratio means the working set no longer fits in memory.
3. **Compare bg_wait with bg_load.** Each points to a different fix:
   - **bg_wait high, bg_load normal:** the Reader pool is saturated. Usual
     causes are Reader tasks from other buckets or warmup, many busy vBuckets
     queued behind each other, or host CPU stealing.
   - **bg_load high:** the storage read is slow. Check the device, Magma block
     cache misses and read amplification.
   - **Both normal, GET p99 high:** the time is on the front-end thread. Check
     memcached CPU and connection counts.
4. **Use the per-node panels to isolate the node.** One slow node usually means
   its disk or host. All nodes slow usually means workload or working-set size.

## Write Operations

### Purpose

The Write Operations dashboard shows where a slow or failing Couchbase KV write
spends its time, for plain writes and for durable SyncWrites (Majority,
MajorityAndPersistOnMaster, PersistToMajority). Each metric is shaded against
the Level 1 / Level 2 thresholds. Use it to decide whether the
cause is memory pressure, the read-before-write bg-fetch, the flusher and disk,
DCP replication or the durability path.

### Layout

The dashboard has four sections, read top to bottom.

1. **Write path → thresholds:** the stages of a write and their normal,
   attention and critical values, with what each durability level waits for.
2. **At a glance:** eleven tiles with the current worst value, coloured by band.
3. **Level 1, triage signals:** mutation latency, SyncWrite commit latency by
   durability level, mutation and SyncWrite rate, disk write queue, and flush /
   write / read failures.
4. **Level 2, drill-down:** seven sections, collapsed by default: CPU usage,
   Front-end worker, Memory pressure, Read-before-write bg-fetch, Flusher → disk commit /
   fsync, DCP replication and SyncWrite durability. Each section opens with a
   table of its parameters, their bands and the symptom each one points to.

A plain write is acknowledged once it is in memory and queued, so persistence
and replication show up as backlog rather than as client latency. A SyncWrite is
acknowledged only after Commit: Majority waits for a majority of replicas to
hold the Prepare in memory, MajorityAndPersistOnMaster also waits for the active
node to persist it, and PersistToMajority waits for persistence on the active
and a majority of replicas. The bucket setting `durabilityMinLevel` turns plain
writes into SyncWrites.

### At-a-glance tiles

Eleven tiles show the current worst value across the selected bucket and nodes.
A yellow or red tile tells you which panel pair below to open first.

| Tile | Metric | Normal | Attention | Critical |
| :- | :- | :- | :- | :- |
| Mutation p99 | `kv_cmd_duration_seconds`, write opcodes | < 10 ms | > 10 ms | > 50 ms |
| SyncWrite commit p99 | `kv_sync_write_commit_duration_seconds` | < 50 ms | > 50 ms | > 500 ms |
| TMPFAIL / OOM /s | `kv_ep_tmp_oom_errors` + `kv_ep_oom_errors` | 0 | > 0 | ≥ 1/s |
| Storage failures | `kv_ep_item_flush_failed` + `kv_ep_data_write_failed` + `kv_ep_data_read_failed` | 0 | None | > 0 |
| Fetch per Write | `kv_cmd_lookup` ÷ `kv_cmd_mutation` | Workload baseline | Sudden change | Not coloured |
| Mutations/s | `kv_cmd_mutation` | Workload baseline | ±50% change | Not coloured |
| SyncWrites/s | `kv_vb_sync_write_accepted_count`, active | Workload baseline | ±50% change | Not coloured |
| Max mem used / quota | `kv_mem_used_bytes` ÷ `kv_ep_max_size` | < 85% | ≥ 85% | ≥ 93% (100% = hard OOM) |
| SyncWrite aborts/s | `kv_vb_sync_write_aborted_count`, active | 0 | > 0 | Sustained > 0 (not coloured) |
| Max disk write queue | `kv_ep_diskqueue_items` | < 500k | > 500k | > 1M |
| memcached CPU max | `sysproc_cpu_utilization`, proc=memcached | < 75% | > 80% | > 90% |

### Level 1 and Level 2 panels

Level 1 tells you whether writes are slow, rejected or backed up. Level 2 tells
you which stage is the cause.

| Level | Panel pair | Bands | What it tells you |
| :- | :- | :- | :- |
| 1 | Mutation latency p99 / p999 | 10 ms / 50 ms | Server-side write time; for a plain write it ends once the item is queued in memory |
| 1 | SyncWrite commit latency by level | 50 ms / 500 ms | Prepare-to-Commit time for each durability level |
| 1 | Mutation & SyncWrite rate | None | Write throughput; compare with the workload baseline |
| 1 | Disk write queue | 500k / 800k / 1M | Items waiting for the flusher to persist them |
| 1 | Flush / write / read failures | Any > 0 | Storage errors; affected writes are not persisted |
| 2 | CPU usage: memcached CPU, host CPU utilisation, host CPU user / sys / irq / steal | 80% / 90%; steal > 0 / 10% | Whether the node is CPU-bound, and whether memcached, another process, the kernel or the hypervisor is using the CPU |
| 2 | Front-end worker: connections, inbound bytes | ~65,000 connections | Connection storms or heavy payloads on the worker threads |
| 2 | Memory pressure: memory / quota, TMPFAIL / OOM, checkpoint memory, disk queue memory, eject failures | 85% / 93% / 100%; checkpoint 20% | Why writes are rejected and what is holding memory |
| 2 | Read-before-write bg-fetch: metadata fetches per mutation, bg_wait, bg_load | 5 / 10 ms wait; 10 / 20 ms load | Writes that must read metadata from disk first (full eviction, CAS, Add, xattrs) |
| 2 | Flusher → disk commit / fsync: fill vs drain, queue size and age by vBucket state, commit p99, flusher busy, disk write rate, host await, commit failures | Age 1 s / 5 s; await 10 / 20 ms | Whether persistence keeps up, and whether the Writer pool or the device is the limit |
| 2 | DCP replication: items remaining, items sent/s, backoffs, connections | Trend only; 0 connections is critical | Replica lag; every SyncWrite waits here for the majority ack |
| 2 | SyncWrite durability: tracked writes, Durability Monitor memory, committed / aborted / not durable, abort ratio, errors, rollbacks | Abort ratio > 0 / 1% | Whether durable writes complete, time out (ambiguous) or fall back |

### How to triage with it

Start at the tiles, confirm in Level 1, then open the Level 2 section for the
first stage that leaves green. That stage is usually the bottleneck.

1. **Confirm the slowness is server-side.** If Mutation p99 and SyncWrite commit
   p99 are green but the application sees slow writes, look at the network or
   the SDK, not the Data Service.
2. **Check for rejected writes.** TMPFAIL / OOM above 0 with memory at 85% of
   quota or more means writes are being refused. Open Memory pressure and check
   checkpoint memory, disk queue memory and eviction failures.
3. **Check that persistence keeps up.** A growing disk write queue, or queued
   items older than 1 s, means the flusher is behind. In Flusher → disk commit /
   fsync:
   1. **Flusher busy close to 1.0, host write await normal:** the Writer pool is
      saturated.
   2. **Host write await or disk commit p99 high:** the storage device is slow.
   3. **Any flush, data write or data read failure:** check disk space and the
      filesystem immediately; those writes are not being persisted.
4. **Match slow SyncWrites to their durability level.** Majority waits on DCP
   replication, MajorityAndPersistOnMaster adds the active node's flush, and
   PersistToMajority adds replica persistence. Aborts above 0 are durability
   timeouts, which clients see as `SyncWriteAmbiguous`.
5. **Check for read-before-write.** A rising Fetch per Write or metadata fetches
   per mutation, with high bg_wait or bg_load, means writes are waiting on disk
   reads (full eviction, CAS, Add, xattrs).
6. **Check CPU.** If memcached CPU max is above 80%, open CPU usage:
   1. **memcached CPU high:** the front-end workers or the Writer, NonIO and
      AuxIO threads are CPU-bound; check the write rate and connection counts.
   2. **Host CPU high, memcached CPU normal:** another process or service on
      the node is using the CPU.
   3. **sys or irq dominant, or steal above 0:** kernel, network interrupt or
      hypervisor load, not KV work. `sys_cpu_utilization_rate` is wrong before
      7.6.8 (MB-67572); on older versions confirm with `top`.
7. **Use the per-node panels to isolate the node.** One slow node usually means
   its disk or host. All nodes being slow usually means workload or memory
   sizing.

## DCP Operations

### Purpose

The DCP Operations dashboard shows where a lagging DCP stream is stuck, for
intra-cluster replication and for the services that consume DCP (GSI, XDCR,
FTS, Eventing, Analytics, backup). Each metric is shaded against the Level 1 /
Level 2 thresholds. Use it to decide whether the backlog comes
from the producer's send path, disk backfill, checkpoint memory and cursor
dropping, the consumer applying items, or broken and reconnecting streams.

### Layout

The dashboard has four sections, read top to bottom.

1. **DCP path → thresholds:** the six stages of a DCP stream and their normal,
   attention and critical values, with how backpressure travels between them.
2. **At a glance:** twelve tiles with the current worst value, coloured by band.
3. **Level 1, triage signals:** items remaining and items sent by consumer
   type (with the mutation rate for reference), DCP connections, memory used /
   quota, and checkpoint memory / checkpoint quota.
4. **Level 2, drill-down:** five sections, collapsed by default: Producer &
   send path, Backfill, Checkpoints & cursor dropping, Consumer apply, and
   Stream health, rollback & rebalance. Each section opens with a table of its
   parameters, their bands and the symptom each one points to.

Panels that aggregate by `connection_type` follow the **Consumer type**
selector (`replication`, `secidx`, `fts`, `eventing`, `cbas`, XDCR, backup and
so on). Replication-specific panels always use `connection_type="replication"`.

Some DCP signals are not exported to Prometheus: the producer's flow-control
state (`paused_reason=BufferLogFull`, `unacked_bytes`), per-stream backfill
state and the TCP window. The Level 2 tables name the `cbstats dcp`,
`cbstats checkpoint`, `ss -ti` and memcached.log checks to use instead.

### At-a-glance tiles

Twelve tiles show the current worst value across the selected bucket and nodes.
A yellow or red tile tells you which panel pair below to open first.

| Tile | Metric | Normal | Attention | Critical |
| :- | :- | :- | :- | :- |
| Max replication backlog | `kv_dcp_items_remaining`, replication | Drains to ≈ 0 | Rising | Not coloured |
| Max backlog (selected consumers) | `kv_dcp_items_remaining` by consumer type | Drains to ≈ 0 | Rising | Not coloured |
| DCP items sent/s | `kv_dcp_items_sent` | Tracks mutations × consumers | Drops | Not coloured |
| Min replication connections | `kv_dcp_connection_count`, replication | ≥ 1 | None | 0 |
| DCP backoffs/s | `kv_dcp_backoff` | 0 | > 0 | Sustained (not coloured) |
| Consumer apply p99 | `kv_cmd_duration_seconds`, DCP data opcodes | < 10 ms | > 10 ms | > 50 ms |
| Max mem used / quota | `kv_mem_used_bytes` ÷ `kv_ep_max_size` | < 85% | ≥ 85% / ≥ 93% | ≥ 96% (backfill paused) / 100% |
| Max checkpoint mem / ckpt quota | `kv_ep_checkpoint_memory_bytes` ÷ `kv_ep_checkpoint_memory_quota_bytes` | < 90% | ≥ 90% | ≥ 100% |
| Cursors dropped / interval | `kv_ep_cursors_dropped` | 0 | ≥ 1 | Repeated (not coloured) |
| Max running backfills / limit | `kv_dcp_num_running_backfills` ÷ `kv_dcp_max_running_backfills` | < 100% | 100% | Not coloured |
| Disk backfill items/s | `kv_dcp_items_backfilled{from="disk"}` | After reconnect / rebalance | Sustained | Not coloured |
| Rollbacks / interval | `kv_ep_rollback_count` | 0 | None | ≥ 1 |

### Level 1 and Level 2 panels

Level 1 tells you which consumer is behind and whether memory is holding the
producer back. Level 2 tells you which stage of the DCP path is the cause.

| Level | Panel pair | Bands | What it tells you |
| :- | :- | :- | :- |
| 1 | DCP items remaining by consumer type | None | Which consumer is behind |
| 1 | DCP items sent per second vs mutation rate | None | Whether the producer is still sending |
| 1 | DCP connections by consumer type | Below 1 critical | Broken or flapping streams |
| 1 | Memory used / bucket quota | 85% / 93% / 96% / 100% | Replica throttling (93%) and backfill pause (96%) |
| 1 | Checkpoint memory / checkpoint quota | 90% / 100% | Lagging cursors pinning checkpoints |
| 2 | Producer & send path: ready queue bytes, bytes sent, compression ratio, producer streams, memcached CPU, pauses | CPU 80% / 90% | Whether items are staged but not leaving the producer |
| 2 | Backfill: running vs limit, items backfilled disk vs memory, KV disk read rate, host read await | Await 10 / 20 ms | Whether consumers are reading history from disk and whether the disk keeps up |
| 2 | Checkpoints & cursor dropping: memory vs recovery marks, cursors dropped, expelled vs removed, checkpoints | Cursors dropped ≥ 1 | Whether a slow stream is pinning memory or being sent back to disk |
| 2 | Consumer apply: backoffs, apply p99 / p999, replica disk queue size and age, consumer streams | 10 / 50 ms; age 1 s / 5 s | Whether the replica is the bottleneck |
| 2 | Stream health, rollback & rebalance: replication producers / consumers, stream requests, rollbacks, SEQNO_PERSISTENCE p99 | Rollback ≥ 1; 30 s | Reconnect loops, rollbacks and rebalance persistence waits |

### How to triage with it

DCP stages are coupled by backpressure: a slow replica stops acknowledging,
the producer's flow-control window fills, the ready queue and backfill buffer
fill, and eventually the stream's cursor is dropped and it falls back to disk.
Work from the consumer end back to the producer.

1. **Find the lagging consumer.** Use items remaining by consumer type. Lag on
   one consumer type points at that service or its path; GSI streams run over
   loopback, so GSI keeping up while replication lags points at the network.
2. **Check the consumer.** DCP backoffs above 0, apply p99 above 10 ms, or a
   growing replica disk queue mean the replica is the bottleneck. Fix its
   memory or disk first.
3. **Check memory gates.** Memory at 96% of quota or more pauses backfills;
   checkpoint memory at 90% of its quota or more starts expelling and dropping
   cursors.
4. **Check the producer.** Ready queue growing while items sent/s falls, with
   no consumer backoff, means the flow-control window or the network is the
   limit. Confirm `paused_reason=BufferLogFull` with `cbstats dcp`, then check
   `ss -ti` on both ends (Level 2 Stream health table).
5. **Check backfill.** Running backfills at the limit, sustained disk backfill
   or high host read await mean consumers are reading from disk; look for
   cursor drops and reconnect churn behind them.
6. **Check stream health.** Stream requests outside a rebalance mean a
   reconnect loop; rollbacks above 0 mean failover divergence or a consumer
   behind the purge seqno. During rebalance, SEQNO_PERSISTENCE near 30 s on one
   node points at its persistence or the DCP transport.
7. **Use the per-node panels to isolate the node.** One node lagging usually
   means its disk, host or network path. All nodes lagging usually means
   workload or memory sizing.

## Rebalance (DCP-based)

### Purpose

The Rebalance (DCP-based) dashboard shows where a slow, stuck or failing
rebalance spends its time when vBuckets move over DCP. ns_server drives the
rebalance, but each vBucket move is a sequence of KV operations: create the
replica, back it up from the source's disk, stream it, apply and persist it on
the new node, wait for `SEQNO_PERSISTENCE`, then take it over. Each metric is
shaded against the Level 1 / Level 2 thresholds. Use it to decide whether the
move is limited by the source backfill, the send path and TCP transport, the
destination applying and persisting, or a stuck takeover.

### Layout

The dashboard has four sections, read top to bottom.

1. **DCP rebalance → thresholds:** the six stages of a DCP vBucket move and
   their normal, attention and critical values.
2. **At a glance:** twelve tiles with the current worst value, coloured by band.
3. **Level 1, triage signals:** rebalance progress, vBuckets by state,
   replication items remaining, replication items and bytes sent, memory
   used / quota, and `SEQNO_PERSISTENCE` p99.
4. **Level 2, drill-down:** four sections, collapsed by default: Source
   backfill, Send path & flow control, Destination apply & persistence, and
   Stream health & takeover. Each section opens with a table of its
   parameters, their bands and the symptom each one points to.

### At-a-glance tiles

Twelve tiles show the current worst value across the selected bucket and
nodes. A yellow or red tile tells you which panel pair below to open first.

| Tile | Metric | Normal | Attention | Critical |
| :- | :- | :- | :- | :- |
| Rebalance running | `cm_rebalance_in_progress` | 0 / 1 | Not coloured | Not coloured |
| KV rebalance progress | `cm_rebalance_progress{stage="kv"}` | Rising | Flat | Not coloured |
| Rebalance stuck alert | `cm_rebalance_stuck` | 0 | None | 1 |
| Replication backlog | `kv_dcp_items_remaining`, replication | Falling | Flat | Not coloured |
| Replication items/s | `kv_dcp_items_sent`, replication | Cluster baseline | Low | Not coloured |
| Max running backfills / limit | `kv_dcp_num_running_backfills` ÷ `kv_dcp_max_running_backfills` | < 100% | 100% | None |
| Max mem used / quota | `kv_mem_used_bytes` ÷ `kv_ep_max_size` | < 85% | ≥ 85% / ≥ 93% | ≥ 96% (backfills pause), 100% |
| SEQNO_PERSISTENCE p99 | `kv_cmd_duration_seconds`, SEQNO_PERSISTENCE | < 30 s | None | ≥ 30 s (timeout) |
| Replica apply p99 | `kv_cmd_duration_seconds`, incoming DCP opcodes | < 10 ms | > 10 ms | > 50 ms |
| Max memcached CPU | `sysproc_cpu_utilization` | < 80% | > 80% | > 90% |
| Max checkpoint mem / ckpt quota | `kv_ep_checkpoint_memory_bytes` ÷ `kv_ep_checkpoint_memory_quota_bytes` | < 90% | ≥ 90% | 100% |
| Rollbacks / interval | `kv_ep_rollback_count` | 0 | None | > 0 |

### Level 1 and Level 2 panels

Level 1 tells you whether the rebalance is moving and where the data stops.
Level 2 tells you which resource on the source or the destination is the cause.

| Level | Panel pair | Bands | What it tells you |
| :- | :- | :- | :- |
| 1 | Rebalance progress / vBuckets by state | None | Whether the KV stage is moving; pending vBuckets show takeovers in flight |
| 1 | Replication DCP items remaining | None | Backlog on the source; flat while items sent is low means the consumer or transport is stuck |
| 1 | Replication items and bytes sent | None | Data movement rate; compare with earlier rebalances |
| 1 | Memory used / bucket quota | 85 / 93 / 96 / 100% | Backfills pause at 96%; eject-node rebalances on value eviction can pin here |
| 1 | SEQNO_PERSISTENCE p99 | 30 s | Time waiting for new replicas to persist before takeover |
| 2 | Running backfills vs limit, items backfilled (disk vs memory), KV disk read rate, host read await, cursors dropped | Await 10 / 20 ms | Whether the source backfill is limited by AuxIO slots, disk or dropped cursors |
| 2 | Ready queue bytes, producer pauses, memcached CPU, checkpoint memory, outbound bytes | CPU 80 / 90%; checkpoint 90 / 100% | Whether the producer cannot send fast enough |
| 2 | DCP backoffs, replica apply latency, replica disk queue size and age, disk commit p99, host write await | Apply 10 / 50 ms; age 1 / 5 s; await 10 / 20 ms | Whether the destination is slow to apply or persist |
| 2 | Replication producers / consumers, stream and vBucket state commands, rollbacks, items by state | Rollbacks > 0 | Broken or reopening streams and takeovers |

### How to triage with it

1. **Confirm it is stuck.** KV progress flat or the stuck alert set while
   rebalance is running. Check vBuckets by state: pending that stays above 0
   points at a takeover (step 5).
2. **Check resource pressure first.** Memory used ≥ 96% means
   backfills are paused; CPU > 90% or disk await > 20 ms on the source or
   destination means fix that resource first.
3. **Source or destination?** Replication items remaining climbing on the
   source while items sent/s is low means the destination or the transport is
   slow. Items remaining flat and low with backfills at the limit means the
   source is not producing.
4. **SEQNO_PERSISTENCE at ~30 s on the incoming node** with no resource
   pressure points at the replication transport. Check the sockets with
   `ss -ti`.
5. **Takeover.** One vBucket returning TMPFAIL after an interrupted
   rebalance is a stuck takeover.

## Rebalance (File-based)

### Purpose

The Rebalance (File-based) dashboard covers vBucket moves where the new node
copies the vBucket's data files instead of streaming every item. The
destination's DownloadSnapshotTask sends `PREPARE_SNAPSHOT` to the source,
which clones the files (Magma) or hard-links them (Couchstore). The
destination then pulls the files with `GET_FILE_FRAGMENT`, loads the vBucket
from them with `SET_VBUCKET(use_snapshot=fbr)`, and catches up the mutations
made since the snapshot over DCP. On value-eviction buckets a cache transfer
also warms the new replica's hash table. The source then releases the
snapshot and the takeover runs as in a DCP rebalance.

Use it to decide whether a file-based move is limited by the source preparing
or serving files, the network, the destination's disk, the vBucket load, the
catch-up and cache transfer, or disk space.

Only nodes that are new to a vBucket's chain use file-based backfill. Nodes
that already hold a copy use DCP, so check the Rebalance (DCP-based) dashboard
for those moves.

### Layout

The dashboard has four sections, read top to bottom.

1. **File-based rebalance → thresholds:** the five stages of a file-based
   move and their normal, attention and critical values.
2. **At a glance:** twelve tiles with the current worst value, coloured by band.
3. **Level 1, triage signals:** rebalance progress, vBuckets by state,
   snapshot download throughput, snapshot command latency, catch-up items
   remaining and disk usage.
4. **Level 2, drill-down:** three sections, collapsed by default: Source
   (prepare and serve), Network & destination write, and vBucket load,
   catch-up & cache transfer.

### At-a-glance tiles

Twelve tiles show the current worst value across the selected bucket and
nodes. A yellow or red tile tells you which panel pair below to open first.

| Tile | Metric | Normal | Attention | Critical |
| :- | :- | :- | :- | :- |
| Rebalance running / KV progress / stuck alert | `cm_rebalance_*` | As in the DCP dashboard | | |
| Snapshot download rate | `kv_ep_snapshot_read_bytes` | Steady near disk / NIC rate | Falling | 0 while rebalancing (not coloured) |
| Cache transfer rate | `kv_ep_dcp_cache_transfer_read_bytes` | Burst per move | Long tail | Not coloured |
| Catch-up backlog | `kv_dcp_items_remaining`, replication | Small | Growing | Not coloured |
| Max disk usage | `sys_disk_usage_ratio` | < 80% | ≥ 80% | ≥ 90% |
| Max fragmentation (file / data) | `kv_ep_db_file_size_bytes` ÷ `kv_ep_db_data_size_bytes` | ≤ 1.4 | > 1.4 | > 2.0 |
| Max host write await | `sys_disk_write_time_seconds` ÷ `sys_disk_writes` | < 10 ms | > 10 ms | > 20 ms |
| PREPARE_SNAPSHOT p99 | `kv_cmd_duration_seconds` | Node baseline | Rising | Not coloured |
| GET_FILE_FRAGMENT p99 | `kv_cmd_duration_seconds` | Node baseline | Rising | Not coloured |
| Max mem used / quota | `kv_mem_used_bytes` ÷ `kv_ep_max_size` | < 85% | ≥ 85% / ≥ 93% | ≥ 96%, 100% |

The disk usage bands (80% / 90%) are not in the threshold guide; they are a
working default for space headroom, because snapshots pin space on the source
and land in full on the destination.

### Level 1 and Level 2 panels

Level 1 tells you which stage of the file-based move is slow. Level 2 tells
you whether the source, the network, the destination disk or memory is the
cause.

| Level | Panel pair | Bands | What it tells you |
| :- | :- | :- | :- |
| 1 | Rebalance progress / vBuckets by state | None | Whether the KV stage is moving |
| 1 | Snapshot download throughput | None | The main file-based throughput signal |
| 1 | Snapshot command latency p99 | None | Which step is slow: prepare, fragment serving, or vBucket load |
| 1 | Catch-up DCP items remaining | None | Mutations since the snapshot still to stream |
| 1 | Disk usage | 80 / 90% | Space for snapshots on the source and files on the destination |
| 2 | Snapshot command rates, host disk read rate and await, fragmentation, DB file size | Await 10 / 20 ms; fragmentation 1.4 / 2.0 | Whether the source is slow to prepare or serve, and how much it has to ship |
| 2 | Outbound bytes, host disk write rate and await, memcached CPU | Await 10 / 20 ms; CPU 80 / 90% | Whether the network or the destination's write and fsync is the limit |
| 2 | SET_VBUCKET p99 / p999, catch-up backfill (disk vs memory), cache transfer bytes, replica resident ratio, DCP backoffs, memory used | Memory 85 / 93 / 96 / 100% | Whether load, catch-up or cache transfer holds the move before takeover |

### How to triage with it

1. **Confirm the move is file-based.** ns_server debug.log prints
   `File based backfill nodes: ..., DCP backfill nodes: ...` per vBucket. If the
   slow nodes are DCP nodes, use the DCP-based dashboard.
2. **Download stage.** Low snapshot download rate with high source read await
   means the source disk is slow. High destination write await means its
   disk is slow. Neither, with a low rate, means the network is the limit.
   High fragmentation means stale data is being shipped too; compact first.
3. **Prepare stage.** High `PREPARE_SNAPSHOT` p99 usually means checksum
   generation re-reading every file on the source.
4. **Load and catch-up.** High `SET_VBUCKET` p99 means a slow vBucket load.
   Catch-up backfilling from disk or a large backlog means the snapshot is old
   or writes are heavy.
5. **Cache transfer.** On value-eviction buckets the move waits until
   `snapshot-move` reports `snapshot_rebalance_continue=true`. A long cache
   transfer with DCP backoffs or memory ≥ 96% means memory is the limit.
6. **Disk space.** Source disk usage that stays high after moves finish
   means snapshots were not released; check `snapshot-details` on the source.

## Compaction Operations

### Purpose

The Compaction Operations dashboard shows whether compaction keeps disk usage
under control and what it costs the rest of the Data Service, for Couchstore
and Magma buckets. Each metric is shaded against the Level 1 / Level 2
thresholds. Use it to decide whether growing disk usage comes
from compaction not running, compaction running too slowly, purges not
happening, or space that compaction freed but that is still held open, and
whether compaction is slowing persistence.

### Layout

The dashboard has four sections, read top to bottom.

1. **Compaction path → thresholds:** the six stages of a compaction (trigger,
   concurrency gate, rewrite, purge, catch-up and file switch, space reclaim)
   and their normal, attention and critical values.
2. **At a glance:** twelve tiles with the current worst value, coloured by
   band.
3. **Level 1, triage signals:** fragmentation, DB file size vs data size, DB
   file size growth per hour, compaction outcomes, pending vs running
   compactions, and the disk write queue.
4. **Level 2, drill-down:** six sections, collapsed by default: Scheduling &
   concurrency, Rewrite I/O, Flusher interlock, Purge & expiry, Space reclaim &
   failures, and Magma. Each section opens with a table of its parameters,
   their bands and the symptom each one points to.

Fragmentation is shown as the share of the files that is stale,
1 − `kv_ep_db_data_size_bytes` ÷ `kv_ep_db_file_size_bytes`, on the same scale
as `kv_ep_magma_fragmentation_ratio`. 30% equals a file/data ratio of 1.4 (the
Level 1 attention value and the default auto-compaction threshold); 50% equals
a file/data ratio of 2.0 (critical).

Some panels need Couchbase Server 8.5 or later: compaction outcomes
(`kv_ep_compaction_succeeded`), running compactions
(`kv_ep_running_compactions`) and items purged by reason
(`kv_ep_compaction_purged`). On-disk tombstones (`kv_ep_db_tombstones`) need
7.6.10 or later and Couchstore. The purge age
(`persistent_metadata_purge_age`), the compaction concurrency ratio and the
thread counts are not exported to Prometheus; the Level 2 tables name the
`cbstats` and log checks to use instead.

### At-a-glance tiles

Twelve tiles show the current worst value across the selected bucket and nodes.
A yellow or red tile tells you which panel pair below to open first.

| Tile | Metric | Normal | Attention | Critical |
| :- | :- | :- | :- | :- |
| Max fragmentation | 1 − `kv_ep_db_data_size_bytes` ÷ `kv_ep_db_file_size_bytes` | < 30% | ≥ 30% | ≥ 50% |
| Max Magma fragmentation | `kv_ep_magma_fragmentation_ratio` | < 30% | ≥ 30% | ≥ 50% |
| Compaction failures / interval | `kv_ep_compaction_failed` | 0 | None | > 0 |
| Compaction aborts / interval | `kv_ep_compaction_aborted` | 0 | > 0 | Sustained (not coloured) |
| Max pending compactions | `kv_ep_pending_compactions` | Drains to 0 | Stays > 0 | Not coloured |
| Running compactions | `kv_ep_running_compactions` (8.5+) | ≈ limit during a run | 0 with pending > 0 | Not coloured |
| Compactions completed/s | `kv_ep_compaction_succeeded` (8.5+) | Similar on every node | One node lower | Not coloured |
| Compaction disk write rate | `kv_ep_io_compaction_write_bytes_bytes` + `kv_ep_magma_write_bytes_compact_bytes` | Below device limit | Near device limit | Not coloured |
| Max disk write queue | `kv_ep_diskqueue_items` | < 500k | > 500k | > 1M |
| Host disk write await | `sys_disk_write_time_seconds` ÷ `sys_disk_writes` | < 10 ms | > 10 ms | > 20 ms |
| COMPACT_DB p99 | `kv_cmd_duration_seconds`, COMPACT_DB | Seconds to minutes | None | ≥ 30 min |
| Expired by compactor/s | `kv_ep_expired_compactor` | Low, steady | Heavy spikes | Not coloured |

### Level 1 and Level 2 panels

Level 1 tells you whether compaction is running, keeping up and freeing space.
Level 2 tells you which stage is the cause.

| Level | Panel pair | Bands | What it tells you |
| :- | :- | :- | :- |
| 1 | Fragmentation (file and Magma) | 30% / 50% | How much of the files is stale data |
| 1 | DB file size vs data size | None | Whether the gap between disk used and live data is growing |
| 1 | DB file size growth per hour | None | Which node's disk is growing; one node alone means compaction stopped there |
| 1 | Compaction outcomes per interval | Failed > 0 critical | Whether compactions finish, fail or abort |
| 1 | Pending vs running compactions | None | Backlog behind the concurrency limit, or a stuck task |
| 1 | Disk write queue | 500k / 800k / 1M | Whether compaction is holding up the flusher |
| 2 | Scheduling & concurrency: COMPACT_DB requests/s, COMPACT_DB p99 / p999, compactions completed/s | 30 min | Whether ns_server is still sending requests and how fast each node compacts |
| 2 | Rewrite I/O: compaction read / write rate, compaction share of KV writes, host write and read await | Await 10 / 20 ms | Whether storage limits compaction, and whether compaction starves flushes and reads |
| 2 | Flusher interlock: queue fill vs drain, queue item age, disk commit p99, flusher busy | Age 1 s / 5 s | Whether Couchstore's final catch-up is delaying persistence |
| 2 | Purge & expiry: items purged by reason, tombstones on disk, items expired by path, prepares on disk | None | Whether tombstones, prepares and TTL'd items are being removed |
| 2 | Space reclaim & failures: compaction and data write failures, running DCP backfills, history on disk | Failures > 0 | Why space is not freed: failures, files held open by backfill, history retention |
| 2 | Magma: compactions by index and by trigger, disk usage vs logical size | None | Whether Magma's own compactions keep up |

### How to triage with it

Start at the tiles, confirm in Level 1, then open the Level 2 section for the
first stage that leaves green. That stage is usually the bottleneck.

1. **Find the node.** Use DB file size growth per hour per node. Growth on one
   node while its peers are flat points at that node; growth everywhere points
   at workload or settings.
2. **Check that compaction runs.** Fragmentation at 30% or more with no
   COMPACT_DB requests, or pending compactions above 0 with nothing running,
   means compaction has stopped.
3. **Check outcomes.** Any failed compaction is critical: check free disk
   space first, because compaction needs room for a second copy of the file.
4. **Check throughput.** If compaction runs but fragmentation still grows,
   compare compaction write rate and host write await across nodes. One slow
   node usually means its storage hardware; on Couchstore 7.6.0–7.6.5 a
   read-heavy workload also limits compaction to one vBucket at a time.
5. **Check the cost to writes.** A growing disk write queue or queue item age
   above 1 s during compaction means the Couchstore catch-up is holding
   vBucket locks, or compaction is saturating the device.
6. **Check purges.** Tombstones that are not purged after a recent rebalance
   or failover are expected: the purge cutoff is anchored to that event.
7. **Check space reclaim.** If compaction succeeds but disk space is not
   freed, look for long-running DCP backfills and use `lsof` to find deleted
   `.couch` files that are still open.

## Warmup Operations

### Purpose

The Warmup Operations dashboard shows how far a bucket has got through warmup
after a restart, recovery or failover, and what is slowing it down. Each metric
is shaded against the Level 1 / Level 2 thresholds. Use it to decide whether a
bucket that is not ready is stuck loading metadata, waiting for traffic to be
enabled, loading keys or values, stopped by memory, or queued on the Reader
thread pool and the disk.

### Layout

The dashboard has four sections, read top to bottom.

1. **Warmup → thresholds:** the five stages of a warmup (metadata, KeyDump,
   primary done → traffic enabled, secondary value load, shared Reader pool
   and disk) and their normal, attention and critical values.
2. **At a glance:** eight tiles with the current worst value, coloured by band.
3. **Level 1, triage signals:** current warmup state per bucket and node,
   degraded mode, key load progress, value load progress and primary warmup
   time.
4. **Level 2, drill-down:** warmup load rate, memory used vs the low
   watermark, warmup OOM / duplicates, Reader pool wait (bg_wait), KV disk read
   rate, host disk read await, memcached uptime and the items on disk to load.

Warmup runs in two parts. Primary warmup loads the vBucket metadata (and, for
value eviction, every key) and ends when the vBucket map is populated; until
ns_server enables traffic the bucket is in degraded mode. From 8.0, secondary
warmup then loads values in the background after traffic is enabled; it stops
once memory used reaches the low watermark. All warmup tasks run on the Reader
pool, which is shared with bg-fetches and with every other bucket warming up
on the node.

The current warmup state comes from `kv_ep_warmup_status`. The phase timings
(`ep_warmup_keys_time`, `ep_warmup_estimate_time`,
`ep_secondary_warmup_time`), the secondary warmup state and the access log
statistics are not exported to Prometheus.

### At-a-glance tiles

Eight tiles show the current worst value across the selected bucket and nodes.
A yellow or red tile tells you which panel pair below to open first.

| Tile | Metric | Normal | Attention | Critical |
| :- | :- | :- | :- | :- |
| Buckets in degraded mode | `kv_ep_degraded_mode` | 0 | ≥ 1 | Stuck at 1 (not coloured) |
| Primary warmup time max | `kv_ep_warmup_time_seconds` | Node's own baseline | Longer than baseline | Not coloured |
| Min key load progress | `kv_ep_warmup_key_count` ÷ `kv_ep_warmup_estimated_key_count` | Rising to 100% | Flat | Not coloured |
| Min value load progress | `kv_ep_warmup_value_count` ÷ `kv_ep_warmup_estimated_value_count` | Rising | Flat below 100% | Not coloured |
| Warmup OOM | `kv_ep_warmup_oom` | 0 | None | ≥ 1 |
| Warmup duplicates | `kv_ep_warmup_dups` | 0 | ≥ 1 | Not coloured |
| mem_used / low watermark max | `kv_mem_used_bytes` ÷ `kv_ep_mem_low_wat` | < 90% | ≥ 90% | ≥ 100% (warmup stops loading) |
| bg_wait avg | `kv_bg_wait_seconds` | < 5 ms | > 5 ms | > 10 ms |

### Level 1 and Level 2 panels

Level 1 tells you which phase each bucket is in and how far loading has got.
Level 2 tells you what is slowing it down.

| Level | Panel pair | Bands | What it tells you |
| :- | :- | :- | :- |
| 1 | Current warmup state | None | Which phase each bucket is in on each node |
| 1 | Degraded mode | None | Whether traffic is still disabled, and for how long |
| 1 | Key load progress | None | Keys loaded against the estimate (KeyDump, value eviction) |
| 1 | Value load progress | None | Values loaded against the primary and secondary estimates |
| 1 | Primary warmup time | None | How long primary warmup took; compare with earlier restarts of the same node |
| 2 | Warmup load rate (keys/s, values/s) | None | Whether loading is progressing or has stalled |
| 2 | mem_used vs low watermark | 90% / 100% | Whether warmup stopped on memory rather than because loading finished |
| 2 | Warmup OOM / duplicates | OOM ≥ 1 critical; dups ≥ 1 | Items that could not be loaded, or were loaded twice |
| 2 | Reader pool wait: bg_wait p99 / avg | 5 ms / 10 ms | Whether warmup tasks queue behind other buckets or bg-fetches |
| 2 | KV disk read rate, host disk read await | None | Whether the device limits load speed |
| 2 | memcached uptime | None | Restarts, and when the current warmup began |
| 2 | Items on disk being warmed | None | How much data warmup has to load on each node |

### How to triage with it

Warmup has no absolute time threshold: its length depends on the data size, the
eviction policy and the disk. Compare with the same node's previous restarts,
then find the first stage that leaves green.

1. **Find the bucket and node.** Use the current warmup state table and
   degraded mode. One node behind its peers points at that node; all nodes
   slow points at data size or a shared cause.
2. **Check the metadata phases.** A state that stays in a metadata phase (often
   LoadPreparedSyncWrites) with no load progress means the bucket cannot
   accept DCP or setVbState yet, which ns_server sees as delta-recovery or
   rebalance timeouts. Confirm with `ep_warmup_keys_time` in `cbstats warmup`.
3. **Check traffic enable.** Warmup state Done with degraded mode still at 1
   means ns_server has not enabled traffic; look for
   `populateVBucketMap() flush state failed` in memcached.log.
4. **Check the load.** For value eviction, key progress must reach 100% before
   primary warmup finishes. A flat load rate with high bg_wait means the Reader
   pool is saturated, usually by many buckets warming up at once; a flat load
   rate with high disk await means the device is the limit.
5. **Check memory.** mem_used at the low watermark means warmup stopped loading
   values on purpose (`Total memory use reached to the low water mark, stop
   warmup`). Warmup OOM above 0 means items were not loaded and the bucket may
   fail a partial warmup.
6. **Check for restarts.** A drop in memcached uptime during the window means a
   new warmup started; check the logs for why the process restarted.
