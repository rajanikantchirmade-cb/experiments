---
name: data-service-diagnose
description: Symptom-driven diagnostic procedure for Couchbase Data Service (KV-engine) production issues — CPU spikes, memory pressure/OOM, slow reads/writes, disk growth/compaction stalls, DCP/replication lag, connection/auth issues, rebalance problems, and warmup/node-lifecycle issues. Use whenever the user reports a Couchbase Data Service / memcached / kv_engine symptom, asks to diagnose or triage a cluster problem, is investigating a CBSE ticket touching KV, or asks "why is CPU/memory/disk/latency/DCP doing X" on a Couchbase cluster. Walks CPU/memory/disk/network host-level checks alongside KV metrics, cbstats, and memcached.log evidence, and points to specific known MB issues by version.
user-invocable: true
---

# Data Service Diagnostic Guide

*A symptom-driven diagnostics companion to the "Level 1 Data Service Metrics" document. Start from the symptom you are seeing, follow the checks in order, and take the action that matches what you find. This guide integrates generic host-level checks (CPU, memory, disk I/O, network sockets) into every flow, alongside the Couchbase KV metrics — many production escalations are cracked at the operating-system level, not inside Couchbase.*

Source: converted from the team's "Data Service Diagnostic Guide" Google Doc (https://docs.google.com/document/d/16jkx56kaMW3L5FnXWZUpn34MfJPTZHnGFcIU7ulbaIs/edit). Checks marked **[Field pattern]** are signatures repeatedly seen in real production escalations, described anonymously, with the exact evidence that identified them. MB numbers refer to public issues at jira.issues.couchbase.com.

## How to use this guide

1. Run the **First 5 minutes health check** (Section 3). It catches the most severe problems immediately.
2. Rule out external causes with **"Is it really the Data Service?"** (Section 4) — a significant share of escalations turn out to be environmental.
3. Pick the **diagnostic flow** (Section 5) matching the symptom and follow the checks top to bottom, in order.
4. Use Section 6 to decode **"Slow operation" log entries** — the single most valuable diagnostic artifact.
5. Check Section 8 (**known issues by version**) if a field-pattern signature matches and the cluster is on an affected release.
6. If unresolved, collect the data in **Section 9** before escalating/contacting support — while the problem is happening.

Always state, for each check performed: what was looked at, what it means, and what it rules in/out — don't just assert a conclusion.

---

## 1. Tools

| Tool | What it gives you | Example |
|---|---|---|
| **Prometheus metrics / Couchbase UI dashboards** | All `kv_*` metrics with history. Best for trends ("is this rising?") and cross-node comparison. Node-level `sys_*` / `sysproc_*` metrics (CPU, RSS) are produced by ns_server, not the data service. | `kv_ep_tmp_oom_errors`, `kv_ops`, `sysproc_cpu_utilization` |
| **cbstats** | Point-in-time detailed stats from the data service, organised into groups (Section 7). Some values (actual thread counts, warmup state, several config ratios) are **only** available here, not in Prometheus. | `cbstats localhost:11210 -u Administrator -p <pwd> -b <bucket> all` |
| **cbstats timings** | Latency histograms for operations and internal stages (`get_cmd`, `bg_wait`, `bg_load`, `disk_commit`, `sync_write_commit_*`). | `cbstats localhost:11210 ... timings` |
| **mctimings** | Per-opcode latency histograms as seen by the server (GET, SET, SUBDOC_*). The fastest way to prove or disprove "the server is slow". | `mctimings -u Administrator -P <pwd> -b <bucket> GET SET` |
| **mcstat** | Lightweight fetch of any single stat group (same groups as cbstats); also per-connection detail (send-queue sizes). | `mcstat -u Administrator -P <pwd> -b <bucket> workload` |
| **memcached.log** | "Slow operation" entries with per-stage trace spans, compaction records, "Slow scheduling"/"Slow runtime" task warnings. **It rolls over quickly under load — capture it while the problem is happening.** | `/opt/couchbase/var/lib/couchbase/logs` |
| **SDK threshold tracing** | Client-side view: orphaned responses and over-threshold requests with dispatch vs server durations — separates server slowness from queueing/network. | `total_dispatch_duration_us` vs `total_server_duration_us` in app logs |
| **OS tools** | CPU, memory, disk and network verification outside Couchbase. Install **lsof** and **ss** on data nodes *before* you need them; enable iostat collection in cbcollect. | `top`, `iostat -x 5`, `df -h`, `free`, `ss -ti`, `dmesg`, `lsof` |

**Reading SDK threshold-tracer output:** `total_dispatch_duration_us` high while `total_server_duration_us` is near zero means the delay is in queueing/network before the server processes the request — look at connection health, network, and competing loads (e.g. backups), not the data service.

**Caveat for 7.0.x and earlier:** slow-operation trace detail is client opt-in; a client that did not negotiate tracing produces log entries with only request/execute spans, hiding bg.wait/bg.load — compare with an opted-in client before concluding no disk fetch happened.

---

## 2. Key thresholds (verified defaults)

All ratios are of the bucket memory quota (`cbstats ep_max_size`; shown as "RAM quota" in the UI — not exported by KV to Prometheus). All of these are shipped defaults and most are customer-tunable — **always confirm the effective value on your cluster with `cbstats ... config`** (the running configuration, including any overrides), especially after upgrades.

| Threshold | Default | Tunable? | What happens when crossed |
|---|---|---|---|
| Low watermark (config `mem_low_wat_percent`; Prometheus `kv_ep_mem_low_wat` is the absolute bytes value) | 75% | Yes (dynamic) | Target the item pager recovers down to; eviction stops here. |
| High watermark (config `mem_high_wat_percent`; Prometheus `kv_ep_mem_high_wat`) | 85% | Yes (dynamic) | Item pager wakes and ejects items from RAM to disk. |
| Mutation threshold (config `mutation_mem_ratio`; cbstats `ep_mutation_mem_ratio` / `ep_mutation_mem_threshold` — not in KV Prometheus) | 93% | Yes (dynamic) | New mutations rejected with *temporary failure*; `kv_ep_tmp_oom_errors` increments. |
| Bucket quota | 100% | Yes | Hard out-of-memory; `kv_ep_oom_errors` increments. |
| Checkpoint memory (config `checkpoint_memory_ratio`; cbstats-only) | 20% of quota | Yes (dynamic) | Temporary out-of-memory phase. Recovery starts at 90% of the checkpoint quota (`checkpoint_memory_recovery_upper_mark`) and frees down to 60% (`...lower_mark`). |
| DCP backfill pause (config `backfill_mem_threshold`) | 96% of quota | Yes (dynamic) | DCP backfills are suspended until memory recovers ("DCP backfilling task temporarily suspended" in memcached.log). |
| Tombstone purge age (config `persistent_metadata_purge_age`; cbstats-only, persistent buckets) | 259,200 s (3 days) | Yes (dynamic) | Tombstones older than this become *eligible* for purge at compaction — but the purge cutoff is anchored to the last rebalance/failover, not to "now" (Flow E6). |
| Expiry pager interval (config `exp_pager_stime`) | 600 s (10 min) | Yes (dynamic) | Batch expiry of TTL'd documents runs on this cadence — a common cause of fixed-interval CPU/latency spikes (Flow A3). |
| Compaction concurrency (config `compaction_max_concurrent_ratio`) | 0.5 × writer concurrency | Yes (dynamic) | Caps concurrent per-vBucket compaction tasks. |
| Auto-compaction fragmentation threshold | 30% (cluster setting) | Yes | **Owned by cluster settings (Settings → Auto-Compaction), not the data service** — no fragmentation-percentage parameter exists in the KV engine configuration. |

**Slow-operation logging thresholds** (an operation slower than this is logged in memcached.log): default **500 ms** for most opcodes; notable exceptions: `COMPACT_DB` **30 min**, `SEQNO_PERSISTENCE` **30.2 s**, `SELECT_BUCKET` 10 ms, `CREATE_BUCKET` 5 s, `DELETE_BUCKET` 10 s, `RANGE_SCAN_CONTINUE` 5 s.

**Task warnings:** "Slow scheduling" is logged when a NonIO task waited >1 s (or an AuxIO task >10 s) for a thread; "Slow runtime" when a task ran longer than its own expected duration.

**Thread pools** (actual counts are cbstats-only: `num_reader_threads_actual`, `num_writer_threads_actual`, `num_auxio_threads_actual`, `num_nonio_threads_actual`, `num_frontend_threads_actual` — check via `cbstats ... workload` or stats.log):

| Pool | "default"/"balanced" setting | "disk_io_optimized" setting |
|---|---|---|
| Readers | number of cores, clamped to 4–16 | 2 × cores, clamped to 4–128 |
| Writers | fixed at 4 | 2 × cores, clamped to 4–128 |
| AuxIO | 2 × cores, clamped to 2–128 | (same — not affected by the reader/writer setting) |
| NonIO | 0.3 × cores, clamped to 2–8 | (same) |

Explicit numeric overrides are set via `POST /pools/default/settings/memcached/global`.

**[Field pattern]** Upgrades have silently reset explicit thread counts to defaults — after any upgrade, diff the `*_threads_actual` values against pre-upgrade stats.log. Note NonIO caps at 8: on hosts with few cores the default can be as low as 2, which starves expiry-pager and DCP checkpoint-processing tasks (Flows A3, D4).

---

## 3. First 5 minutes: health check

| # | Check | If yes… |
|---|---|---|
| 1 | Is `kv_ep_oom_errors` > 0 or increasing? | **Critical.** The bucket is over quota and rejecting operations. → Flow B, step B6. |
| 2 | Is `kv_ep_item_flush_failed` increasing (or `kv_ep_data_write_failed` / `kv_ep_data_read_failed`)? | **Critical.** Mutations cannot be persisted (disk full, I/O errors, permissions). → Flow D, step D5. |
| 3 | Is `kv_ep_compaction_failed` increasing, or disk usage diverging on **one** node? | **Serious.** Disk files will bloat and can fill the disk. → Flow E. |
| 4 | Is memcached process RSS (`sysproc_mem_resident`, or `top` RES) far above the sum of bucket quotas, or is the node swapping (`free`, `/proc/meminfo`)? | **Serious.** Risk of kernel OOM-kill ("exited with status 137"). → Flow B, step B3. |
| 5 | Is `sysproc_cpu_utilization` for memcached sustained above 90% (confirm with `top`)? | → Flow A. |
| 6 | Is `kv_ep_tmp_oom_errors` increasing, or `kv_mem_used_bytes` near 93% of quota? | → Flow B. |
| 7 | Is `kv_ep_diskqueue_items` high and rising 10+ minutes, or are durable writes slow/timing out? | → Flow D. |
| 8 | Are read latencies elevated or `kv_ep_bg_fetched` climbing fast? | → Flow C. |
| 9 | Is a rebalance stuck, unusually slow, or repeatedly failing? | → Flow H (warmup-related failures → Flow I). |
| 10 | Is `kv_auth_errors` or `kv_audit_dropped_events` climbing, or `kv_curr_connections` far above baseline? | → Flow G. |

Single-node divergence is itself a diagnostic: for every metric above, compare per node, not just cluster-wide.

---

## 4. Is it really the Data Service? (external-cause check)

A meaningful share of "Couchbase is slow" escalations are ultimately environmental. Run these checks before deep-diving:

| Signature | What it means | Field evidence |
|---|---|---|
| **Every thread pool stalls simultaneously with identical durations.** memcached.log shows "Slow runtime for 'Running a flusher loop'" on all writer pools AND "Slow scheduling for NonIO task" (Item Compressor, checkpoint processors) all reporting the *same* overhead at the same instant, resuming together — while iostat is clean. | The whole memcached process was stopped by something external: a hypervisor pause, CPU steal, or a monitoring agent walking `/proc/<pid>/smaps` (which freezes the target process — a known class of incident, see MB-54674 for the process-exporter case). | One production case froze memcached 10+ minutes (writer, NonIO and frontend pools all stalled the same wall-clock window and resumed together; even SASL_AUTH took 30–56 s); iostat showed ~3% utilisation, exonerating disk. Another case of "slow REPLACE/SET with normal resource usage" was traced to a monitoring agent on VMware hosts reading smaps; disabling it resolved the symptom. |
| **"UptimeClock::tick is outside of tolerance ±100ms"** warnings without an accompanying "system clock changed" message. | The process is not getting CPU time (VM steal, host contention) — not a clock problem and not a Couchbase bug. | Seen alongside the simultaneous-stall signature; brief rises in host IRQ rates corroborated host-level interference. |
| **The node is swapping.** Check `SwapTotal`/`SwapFree` in `/proc/meminfo` and major page faults — note `vm.swappiness=0` does **not** prevent swap usage. | Any operation that touches many in-memory items (shutdown, bucket delete, hash-table scans) becomes I/O-bound on page faults. | A graceful node stop took 30+ minutes tearing down one bucket: ~10 GiB of bucket memory was in swap (RSS 3.4 GiB vs 13 GiB mem_used) and destruction faulted every item back in. Fix: disable swap entirely on data nodes. |
| **Comparing CPU numbers across server versions or against dashboards.** | Confirm with `top` (raw per-process CPU) before trusting dashboard CPU: `sys_cpu_utilization_rate` was computed incorrectly before 7.6.8 (MB-67572), making pre/post-upgrade comparisons misleading. Also confirm collected logs actually cover the incident window — and its time zone. | An "8.0 uses several times the CPU of 7.6.5" report was largely this metric artifact plus a non-identical test workload; raw memcached CPU in `top` was similar on both versions. |
| **In `top`, decompose CPU: user vs system vs steal vs irq.** | High *steal* → the hypervisor is taking cycles (noisy neighbour). High *system/irq* with modest user → kernel/network/interrupt load, not KV work. High *iowait* → storage. Only high *user* time on memcached is actually the data service working. | The `sys_cpu_*` breakdown metrics (user/sys/irq/stolen rates) are ns_server node metrics; `top -H` additionally shows which memcached thread pool (`mc:worker`, `WriterPool`, `NonIoPool`) is consuming the time. |

---

## 5. Diagnostic flows

### Flow A — CPU above 90%

**Trigger:** `sysproc_cpu_utilization` for memcached sustained above 90% (brief spikes during rebalance, compaction or warmup are normal). First run the Section 4 external-cause check — especially the `top` user/sys/steal/irq decomposition and the pre-7.6.8 metric caveat.

| Step | Check | Interpretation and action |
|---|---|---|
| A1 | Compare the operation rate (`kv_ops`, `kv_cmd_mutation`, `kv_subdoc_ops`) against baseline. | If workload genuinely increased, CPU is doing useful work: scale out/up or redistribute load. If workload is *unchanged*, continue. |
| A2 | **[Field pattern]** Check `kv_curr_connections` (and `kv_current_external_client_connections`) against baseline, and histogram new connections per minute: `grep HELO memcached.log \| cut -d: -f1-2 \| uniq -c`. In `top -H`, is the CPU in the `mc:worker` (frontend) threads? | Front-end CPU scales with connection count. A connection storm — often an application autoscaler feedback loop or an SDK reconnect/config-fetch storm — looks like a server problem but isn't: one case saw ~8,000 new connections in a single minute drive cluster-wide CPU with flat op rates. Fix client connection management/pooling; check SDK version advisories. Note memcached processes connections *before* logging them, so CPU can rise slightly before the HELO entries. |
| A3 | **[Field pattern]** Is CPU spiking on a fixed interval? Overlay spikes with `kv_ep_expired_pager` and `kv_ep_expired_compactor` (and `index_num_docs_pending`/`queued` if you run GSI). Check collection maxTTL values against the spike period. | Matching the 10-minute default cadence → the expiry pager is batching TTL deletions into bursts that KV and downstream DCP consumers (GSI, XDCR) must absorb: reduce `exp_pager_stime` (e.g. 600→300 s) to halve batch size, and check NonIO thread count (A7). Matching an hourly/daily boundary with `kv_ep_expired_compactor` dominant → a collection with that maxTTL is expiring in bulk at compaction; spikes can concentrate on whichever node hosts the written vBuckets. |
| A4 | **[Field pattern]** Is `kv_ep_bg_fetched` orders of magnitude higher than the GET-miss rate on a **full-eviction** bucket? Grep memcached.log for Slow-operation GETs with response "Not found" whose trace shows a repeating `bg.wait → bg.load` loop. | Bg-fetch storm from concurrent GETs of non-existent keys (MB-54274): the temporary item is repeatedly deleted/recreated, rescheduling fetches dozens of times per op. One case showed 300K bg-fetches/s against ~1K real misses/s. Upgrade to ≥7.6.10; avoid app patterns that hammer non-existent keys. |
| A5 | **[Field pattern]** Only **one** node hot at equal op rates? Compare per-node `kv_cmd_mutation` (write skew) and `kv_ep_cursors_dropped`; grep memcached.log for "Failed background fetch" and "DCP backfilling task temporarily suspended". | Skewed writes on an undersized bucket force checkpoint memory recovery to drop DCP cursors on that node → disk backfills + evictions + bg-fetch storms compound (one case: 20,000+ failed bg-fetches on the hot node vs hundreds on peers, ~1% resident ratio). This is a sizing problem: raise the quota and/or fix key-distribution skew. |
| A6 | Check memory pressure: `kv_mem_used_bytes` vs quota above 85%, `kv_ep_tmp_oom_errors` rising. | Above the high watermark the item pager, expiry pager and checkpoint recovery run continuously and burn CPU. Follow **Flow B** — fixing memory usually fixes CPU. |
| A7 | Check thread pools: `cbstats ... workload`; actual counts via `num_*_threads_actual` (cbstats-only). **After any upgrade, diff against pre-upgrade values.** | Thread counts far above core count cause contention; counts silently reset to a low default cause task backlogs (Flow D4). Prefer *default (balanced)* or *disk_io_optimized*; restore intentional values via `POST /settings/memcached/global`. |
| A8 | Run `cbstats ... runtimes` / `scheduler` / `tasks` to find which task type consumes the time. | Compaction → Flow E (note: heavy CPU after a **collection drop**, mass TTL expiry or manual compaction on Magma is the expected full-compaction + expiry-replication cascade — schedule such operations off-peak rather than hunting a bug). Backfill/DCP → Flow F. Flusher → Flow D. Also check `kv_audit_enabled` (audit adds per-op overhead) and `kv_curr_connections` (A2). |
| A9 | (7.6.0–7.6.5, Couchstore, read-heavy) Is compaction running one vBucket at a time and never catching up? | The internal workload monitor limited compaction concurrency under >60%-read workloads (MB-64728). Fixed (limiter disabled) in 7.6.6 / 7.2.8 — upgrade. |

### Flow B — Memory pressure / out-of-memory errors

**Trigger:** clients receive temporary failures (TMPFAIL), `kv_ep_tmp_oom_errors` increasing, `kv_mem_used_bytes` close to quota, node memory alerts, or memcached OOM-killed.

| Step | Check | Interpretation and action |
|---|---|---|
| B1 | Compute `kv_mem_used_bytes` / bucket quota. | Below 0.85: normal. 0.85–0.93: item pager actively ejecting; healthy. Above 0.93: mutations rejected with temporary failures — continue to find *why* memory is not recovering. |
| B2 | **Host-level first:** compare memcached RSS (`sysproc_mem_resident` / `top` RES) against the sum of bucket quotas, and check total bucket quota as a fraction of node RAM. | RSS far *above* quotas → B3 (the overage is outside bucket accounting). mem_used high but RSS normal → B4 onwards (bucket-internal). Keep total KV quota ≤80% of node RAM — several OOM-kill escalations had quotas at 90–95% of RAM, leaving no headroom for allocator fragmentation, network buffers and the OS page cache. |
| B3 | **[Field pattern]** RSS above quota. Three causes seen in the field: (a) **allocator fragmentation** — compute `kv_ep_arena_memory_resident_bytes − kv_ep_arena_memory_allocated_bytes`; check defragmenter stats (`ep_defragmenter_num_moved`, `ep_defragmenter_sv_num_moved`); (b) **network send buffers** — check `irate(kv_written_bytes)` against the node's NIC/instance bandwidth cap and `kv_curr_connections`; look for "exited with status 137" (kernel OOM-kill) in logs; (c) **swap** (Section 4). | (a) jemalloc fragmentation can reach ~20–25%; on **ephemeral** buckets item values are defragmented but StoredValue metadata is not, so long-running range reads (XDCR/backup) can pin memory. Mitigate with more headroom (quota ≤80%, or lower). (b) When outbound data exceeds network bandwidth, each connection can buffer ~1 MB+ in user and kernel space — 50K connections ≈ 50 GB not counted in any bucket quota; kernel tcp_mem settings do not hard-cap this. Fix bandwidth or connection count; inspect per-connection sendqueue via `mcstat connections`. (c) Disable swap. |
| B4 | **[Field pattern]** Sanity-check the accounting: does `mem_used` vastly exceed the sum of the cbstats memory breakdowns (`kv_ep_total_cache_size_bytes`, `kv_ep_ht_item_memory_bytes`, `kv_ep_checkpoint_memory_bytes`, `kv_total_memory_overhead_bytes`)? Compare `mem_used` to the arena stats from B3. | Memory not attributable to any subsystem — and surviving even a bucket **flush** — is a memory-*accounting* bug, not real data: e.g. MB-65450, where DCP disconnects freed memory against the wrong arena so mem_used only ever rose (one case: 3.5 GiB "used" on an empty bucket). Restart the node or drop/recreate the bucket to clear it; fixed in 7.6.12 / 8.0.1. |
| B5 | Check checkpoint memory: `kv_ep_checkpoint_memory_bytes` (or `kv_vb_checkpoint_memory_bytes` per state) against 20% of quota. **[Field pattern]** On a small/idle bucket with huge checkpoint memory, grep memcached.log for DCP consumers disconnecting on idle timeout and repeated `DCP_ADD_STREAM`. | Checkpoint memory pinned at its quota means memory is trapped in the persistence/replication queue — find the slow consumer: high `kv_ep_diskqueue_items` → persistence (Flow D); high `items_remaining` in `cbstats dcpagg` → a DCP consumer (Flow F). Watch `kv_ep_cursors_dropped` — rising drops mean the bucket is under-provisioned for its write rate. The reconnect-churn variant was MB-63341 (replica checkpoints accumulated non-data items the recovery task couldn't expel; a 128 MB bucket with 22 documents "used" 236 MB) — fixed 7.6.8/7.2.8. The **fail-new-data ephemeral** variant is worse: each temp-OOM disconnect/reconnect queues another meta item and memory can grow *past* quota to an OOM-kill (MB-66810, fixed 7.2.8/7.6.8) — the tell is a DCP disconnect/reconnect loop with rising replica checkpoint memory after the 93% mark is first hit. |
| B6 | Is `kv_ep_oom_errors` > 0? | **Hard OOM** — usage exceeded 100% of quota. Immediate: increase the quota (if node RAM allows — see B2), reduce workload, or add nodes. |
| B7 | **[Field pattern]** Changing a bucket quota and it never completes? Grep memcached.log for "Quota change" progress lines and compare `kv_total_memory_overhead_bytes` against the *target* high watermark. | A quota reduction whose target (85% of new quota) is below the bucket's fixed memory overhead can **never** complete — and a corrective increase queues behind the stuck reduction (one accidental 95 GB→1 GB change left a bucket "changing" for 12 days at 0% residency). Never reduce a quota below `kv_total_memory_overhead_bytes`; reduce in moderate steps. |
| B8 | Comparing two "identical" clusters or nodes with different memory? Compute average item size: `kv_collection_mem_used_bytes` / `kv_collection_item_count`, and check the `kv_item_alloc_sizes_bytes` histogram. | The difference is usually the workload, not the server — one investigation found 73% larger documents plus nightly bulk-write bursts explained a 51 GB vs 29 GB gap between "twin" clusters. |
| B9 | (Ephemeral buckets) Check `kv_vb_auto_delete_count`, replica count, and — if `mem_used` is high while `kv_curr_items` is *low* — the sequence-list stats (stale/deleted item counts, range-read backlog) and any lagging DCP consumer (e.g. XDCR `changes_left`). | Ephemeral eviction can only reclaim **pageable** (active, non-replica) memory: with 2 replicas most of the quota is unreclaimable and nodes sit at the mutation threshold throwing temp-OOMs while eviction barely fires — reduce to 1 replica (or 0 for pure cache), raise the quota, or use a persistent bucket. High-memory/low-items nodes: a lagging DCP consumer holding long **range reads** pins deleted items as "stale" so tombstones accumulate — let the consumer catch up or tune its parallelism. Also: auto-deletes firing while memory looks fine right after a failover/rebalance is MB-64008 (fixed 7.2.7/7.6.6); memory surviving a bucket flush is the B4 accounting signature. |

### Flow C — Slow reads / high GET latency

**Trigger:** application read latency elevated; confirm server-side with `mctimings ... GET`. First check SDK tracing (Section 1): dispatch high + server near zero → queueing/network, not the data service.

| Step | Check | Interpretation and action |
|---|---|---|
| C1 | Check `kv_vb_perc_mem_resident_ratio` and the rate of `kv_ep_bg_fetched`. | Resident ratio near 100% and few background fetches → reads served from RAM; latency is elsewhere (network, client, CPU saturation → Flow A, external → Section 4, or C5). Low resident ratio with rising bg-fetches → reads go to disk; continue. |
| C2 | Run `cbstats ... timings` and compare the `bg_wait` vs `bg_load` histograms (averages: `kv_ep_bg_wait_avg`, `kv_ep_bg_load_avg`; Prometheus histograms `kv_bg_wait_seconds`, `kv_bg_load_seconds`). | **High bg_wait** (queued before a reader thread picks it up) → reader threads are the bottleneck: set readers to *disk_io_optimized*. **High bg_load** (reading from disk) → the disk is slow; C3. |
| C3 | Check disk health: `cbstats ... disk-slowness 10`, plus OS `iostat -x` (await, %util) on the data volume. | Slow or saturated storage: verify disk spec, separate data from other I/O consumers, check for competing compaction/backup jobs (D6/F2), or upgrade storage. If iostat wasn't captured, note that cbcollect only includes it when enabled — turn it on before the next incident. |
| C4 | **[Field pattern]** On full-eviction buckets: is the app issuing GETs for keys that don't exist? Check `kv_ops{op="get",result="miss"}` against `kv_ep_bg_fetched`, and memcached.log for "Failed background fetch". | Every miss on full ejection requires a disk fetch to prove absence, and concurrent misses on the same key could storm before 7.6.10 (MB-54274, Flow A4). Review app key patterns; consider value ejection for miss-heavy workloads. |
| C5 | **[Field pattern]** Slow-op traces where the **request span dominates** and all other spans are tiny: check whether the slow ops share one `worker_tid` or spread across all. | Three distinct causes: **(i)** a burst of slow ops all on the **same worker_tid** → a blocked frontend worker thread (long synchronous op such as a multi-second `GET_RANDOM_KEY` at ~0% residency, a head-of-line STAT stream, or the MB-62722 worker-stall defect — read the log backwards over the op window to find what held the thread); **(ii)** slow ops spread **evenly across all worker_tids/connections** → a shared backend (disk) saturated by a coordinated read burst; **(iii)** **every pool** stalled the same window → external cause (Section 4). Remember the ≤7.0.x opt-in tracing caveat (Section 1). |
| C6 | Chronic low resident ratio: the working set has outgrown memory. | Increase the bucket quota or add nodes so the actively-read set fits in RAM. This is the long-term fix; C2/C3 only reduce the penalty of a miss. |

### Flow D — Slow writes, growing disk queue, slow durable writes

**Trigger:** `kv_ep_diskqueue_items` high and rising, write latency elevated, or SyncWrite/durable operations slow or timing out.

| Step | Check | Interpretation and action |
|---|---|---|
| D1 | Is `kv_ep_diskqueue_items` rising steadily, or spiking and draining? Compute average queued-item age: `kv_vb_queue_age_seconds` / `kv_vb_queue_size`. | Spikes that drain during bursts are normal back-pressure. A queue growing 10+ minutes, or average item age climbing toward seconds, means the flusher cannot keep up; continue. |
| D2 | **[Field pattern]** For slow durable writes: find "Slow operation" entries and read the trace spans. Compare `sync_write.ack_local` vs `sync_write.ack_remote` timestamps. | Nearly all time in `sync_write.prepare` with **ack_local ≫ ack_remote** (e.g. 2.6 s vs ~0 ms) means **local persistence** is the bottleneck, not replication: check `num_writer_threads_actual` (one case ran the default 4 writers; disk_io_optimized sized to the hardware eliminated the slow durable writes — cap explicit values around 64, more can hurt read latency) and look for "Slow runtime for 'Running a flusher loop'" warnings. If **ack_remote dominates**, the replica node or the network to it is slow → Flow F/H socket checks; raising the number of DCP replication connections between node pairs (`dcpConnectionsBetweenNodes`, e.g. 2–4) has resolved replica-ack-bound p99 in the field. |
| D3 | Check `disk_commit` timings (`cbstats ... timings`) and `cbstats ... disk-slowness 10`, plus OS `iostat -x` (w_await) — and `fio` if hardware is suspect. | Rising commit times point at storage. For durable writes also inspect the `sync_write_commit_*` histograms (`kv_sync_write_commit_duration_seconds`, labelled by durability level) and kvstore/kvtimings stats. |
| D4 | Check writer/NonIO thread configuration (`num_writer_threads_actual`, `num_nonio_threads_actual`). **After an upgrade, compare against pre-upgrade stats.log.** | **[Field pattern]** An upgrade silently reset NonIO threads from 8 to the default 4 in one production cluster, producing p99 write-latency spikes every 10 minutes (expiry-pager runs starving on too few NonIO threads). Another cluster's 4-core nodes derived only 2 NonIO threads, and enabling XDCR saturated them with checkpoint-processing tasks — "Slow scheduling for NonIO task" flooding the log, frontend ops slowed to seconds; raising `num_nonio_threads` fixed it. Restore via `POST /settings/memcached/global`. Note: *oversized* writer pools also hurt — more writers means smaller flush batches, higher write amplification, slower rebalance (this regressed an 8.0 default and was reverted, MB-64310) — so prefer the named policies over large explicit numbers. |
| D5 | Is `kv_ep_item_flush_failed` > 0 / increasing? | **Critical.** Writes failing at the storage layer: check `df -h`, filesystem errors (`dmesg`), permissions, memcached logs. Items stay queued and retry, so memory and the disk queue also grow — fix the disk fault first. |
| D6 | **[Field pattern]** Do write timeouts align with the **backup window**? Check SDK tracing (high dispatch, near-zero server duration), the backup DCP queue, and backup logs for streams with `start_seqno:0` (full disk backfill of all vBuckets at once). | A full backup opens DCP streams over every vBucket and the disk backfill can saturate I/O so app operations queue. One case began exactly when backup storage moved *off* slow NFS — the slow target had been an accidental throttle. Reduce backup client concurrency (threads × node count; a very large backup host multiplies streams), schedule off-peak, watch `kv_dcp_num_running_backfills` and disk write latency during the window. |
| D7 | **[Field pattern]** On full-eviction buckets: do write slow-ops unexpectedly contain `bg.wait`/`bg.load` spans? Compare `irate(kv_ep_bg_num_samples)` with `irate(kv_cmd_mutation)`; check vbucket-details for `might_contain_xattrs`. | Inserts/mutations on full-eviction buckets that may carry extended attributes must fetch the existing document from disk first — writes become read-bound. Common with XDCR cross-cluster versioning enabled. Account for the extra disk reads (C2/C3) or reconsider eviction mode. |

### Flow E — Disk usage growing / compaction problems

**Trigger:** `kv_ep_db_file_size_bytes` grows although the data set is stable, disk usage diverges on one node, `df` disagrees with bucket stats, or `kv_ep_compaction_failed` increases.

| Step | Check | Interpretation and action |
|---|---|---|
| E1 | Compute fragmentation: `kv_ep_db_data_size_bytes` / `kv_ep_db_file_size_bytes`. | A low ratio (much stale data) with flat item counts means compaction is not keeping up — E2/E4. Auto-compaction thresholds are a **cluster-level setting** (Settings → Auto-Compaction), not a data-service parameter. |
| E2 | **[Field pattern]** Disk climbing on **one node** while peers are flat: is compaction actually *cycling* there? Compare per-node compaction read/write throughput graphs; grep ns_server info/debug.log for "Compacting '<bucket>/<vb>'" lines with **no matching "has finished with ok"**; grep memcached.log for `COMPACT_DB` "Slow operation" entries with multi-hour durations. | A `COMPACT_DB` response lost inside memcached (MB-71632, Couchstore) blocks the cluster compaction daemon **forever**, halting all further compaction on that node — production cases grew ~100 GB/day until the disk filled; one `COMPACT_DB` was "in progress" for 166 hours. The trace signature: the *notified* span completes in microseconds but the final *execute* runs hours later. Upgrade to 7.6.12+ (7.6.11 MP available); immediate relief: restart the bucket/node or failover + full recovery. Magma buckets are not affected. |
| E3 | **[Field pattern]** Compaction reports success but space is not freed — `df` says full, bucket stats and `du` disagree: run `lsof` (or `ls -l /proc/<memcached-pid>/fd`) and look for deleted `.couch.*` files still held open. | Compaction unlinks the old vBucket file, but DCP producers mid-**disk-backfill** (XDCR, backup, analytics) hold the old file open until the backfill ends — normally minutes, but a *stalled* consumer can pin hundreds of GB for days (one case: ~260 GB across two nodes). Check `cbstats dcp` for streams stuck in `state:backfilling` with `backfill_buffer_full:true`, then check the consumer's socket with `ss` (Flow F4) — a collapsed receive buffer was the underlying cause in the field. Pausing/resuming the affected replication (e.g. XDCR) closes the files and reclaims the space immediately. |
| E4 | **[Field pattern]** A **subset** of nodes can't keep up with compaction under uniform workload: compare per-node compaction MiB/s and `iostat w_await`; benchmark with `fio` if hardware differs. | A 4–5× write-latency gap between node groups (different RAID controller/HBA, stripe/optimal-IO-size mismatch vs Couchbase's ~50–100 KB writes) let fragmentation outrun compaction until disks filled. Equalise/fix storage hardware. On 7.6.0–7.6.5 Couchstore the read-heavy compaction limiter (MB-64728, Flow A9) is an aggravator — upgrade. |
| E5 | Is `kv_ep_compaction_failed` increasing? | Compaction starts but aborts: most commonly **out of disk space** (compaction needs headroom to rewrite files — the log shows "Cannot compact database … estimated necessary disk space"), permissions, or I/O errors. Check `df -h` and memcached logs; free space first or compaction cannot recover it. |
| E6 | **[Field pattern]** Tombstones older than the purge age still on disk? Check **when the last rebalance or failover ran**, and decode the purge cutoff: the first element of the Options tuple in ns_server "Compacting '<bucket>/<vb>', DataSize=…, Options={<purge_before_ts>,…}" log lines is the purge-before epoch. | By design (an XDCR-era safety rule, MB-8012), the purge cutoff is anchored to *last-rebalance-time minus the purge interval* — not to "now" — so a recent rebalance/failover legitimately postpones tombstone purging by up to 2× the purge interval, surviving even manual compaction. KV also never purges the highest-seqno tombstone in each vBucket. If urgent: temporarily lower `purgeInterval` via `/controller/setAutoCompaction`, run `compactBucket`, restore the setting. Never set the purge age below your XDCR/backup cycle interval. (MB-72208 tracks removing the rebalance anchor.) |
| E7 | **[Field pattern]** (Magma) Disk grows with flat item counts, and shrinks dramatically after a failover + full recovery, then regrows? | Values ≥64 KB skip Magma block compression (MB-63262): large uncompressed JSON is stored as-is, but DCP backfill compresses in flight, so rebuilt nodes look smaller until new writes arrive. Confirm by comparing per-document value sizes/datatype before vs after a rebuild. Fix: enable client-side compression, raise `magma_min_value_block_size_threshold` (7.6.4+) plus full compaction, or upgrade (8.0 guarantees per-doc compression). |
| E8 | Check expiry effectiveness: `kv_ep_expired_access` + `kv_ep_expired_compactor` + `kv_ep_expired_pager` vs the expected expiry rate. | If documents carry TTLs but the counters are flat, verify TTLs are actually set and compaction runs (E1–E5) — the compactor is a major expiry path. |

### Flow F — Replication / DCP lag

**Trigger:** replicas fall behind, DCP consumers (GSI, XDCR, analytics, backup) lag, or checkpoint memory is pinned high (from Flow B5).

| Step | Check | Interpretation and action |
|---|---|---|
| F1 | Check `kv_dcp_count` by type and `cbstats ... dcpagg` for `items_remaining` per connection group (replication, views/indexes, XDCR, backup). | Identifies *which* consumer is lagging. Lag isolated to one consumer type points at that service or its path, not the data service. A useful control: GSI streams run over loopback — if loopback consumers keep up while inter-node/remote consumers lag, the network path is implicated. |
| F2 | Check backfill activity: `kv_dcp_num_running_backfills`, `ep_dcp_dead_conn_count` (`cbstats dcp` group — not in Prometheus), and per-stream state (`state:backfilling`, `backfill_buffer_full`). | Many running backfills = consumers reading history from disk (fell behind or reconnected) — adds disk-read load (Flow C) and holds pre-compaction files open (Flow E3). Backups are a common trigger (D6). Rising dead connections = flapping consumers; reconnect churn can also bloat checkpoint memory (B5). |
| F3 | Check memory: backfills pause above 96% of quota (`backfill_mem_threshold`); "DCP backfilling task temporarily suspended" in memcached.log. | Under memory pressure (Flow B), backfills snooze and lag grows — resolve the memory pressure first. |
| F4 | **[Field pattern]** Lag with **no resource pressure**: inspect the DCP sockets with `ss -ti` (captured in cbcollect if `ss` is installed) on both ends. Producer side: `rwnd_limited` percentage and Send-Q/SIOCOUTQ; consumer side: `skmem rb` (receive buffer size). Check `dmesg` for NIC warnings. | Three distinct network signatures from the field: **(i)** consumer memcached receive buffer autotuned down to ~12 KB by newer Linux kernels, producer `rwnd_limited` ≥99% — replication crawls (MB-70640, fixed 7.6.12 + 7.6.11 MP; interim: restarting the rebalance/stream gets fresh sockets with sane windows); **(ii)** the cluster-manager DCP proxy's fixed ~128 KB receive buffer capping throughput on high-latency inter-AZ links (window-limited: throughput ≈ buffer ÷ RTT); **(iii)** NIC/driver faults — dmesg lines such as "Driver has suspect GRO implementation" or repeated driver re-initialisation correlate with DCP stalls and connection storms. |
| F5 | **[Field pattern]** Periodic replication/index spikes: overlay DCP ready-queue growth with `kv_cmd_mutation` bursts, and check whether DCP connections are unevenly assigned to frontend worker threads (connection dump in stats.log). | Nightly bulk-write jobs produce DCP backlogs; several DCP connections pinned to one worker thread throttle together. More cores → more worker threads helps; otherwise reduce/stagger the bursts. |

### Flow G — Connection and security symptoms

| Step | Check | Interpretation and action |
|---|---|---|
| G1 | Is `kv_auth_errors` rising? | Wrong credentials after rotation, unsupported SASL mechanism, malformed client config, or an external auth (LDAP) outage. Correlate the start time with changes. **Note:** auth failures during node startup usually mean a bucket wasn't ready yet — dependent services with bounded retry windows (e.g. Eventing, ~4 min) can give up permanently and need manual redeployment. |
| G2 | Check `kv_curr_connections` (plus `kv_system_connections` and `kv_current_external_client_connections`, which is labelled per SDK) against baseline and the 65K node limit. | A steady climb = client connection leak; a step-spike = connection storm (autoscaler feedback, SDK reconnect loop — histogram HELO lines per minute, Flow A2). Fix the application; a restart only resets the symptom. Connections pinned at the limit with buckets flapping "not ready" and huge *notified* spans in slow-op traces is the event-loop starvation regression (MB-70548, fixed 7.6.10 MP1 / 7.6.11) — see Flow H. |
| G3 | Is `kv_audit_dropped_events` increasing? | The audit queue (50,000 events) is overflowing — audit records are being lost. Narrow the audited event set or fix disk performance (Flow D). |

### Flow H — Rebalance slow, stuck, or failing

**Trigger:** a rebalance progresses far more slowly than usual, sits at a fixed percentage for hours, or fails repeatedly. Field experience: stalled rebalances with **no CPU/disk/memory pressure are usually TCP/DCP transport problems**, not data-service load.

| Step | Check | Interpretation and action |
|---|---|---|
| H1 | Check resource pressure first: CPU (Flow A), memory (Flow B — backfills pause above 96% quota), disk (C3/D3). | Rebalance moves data via DCP backfills, which are disk-read and memory hungry. Fix the saturated resource first. |
| H2 | **[Field pattern]** Grep memcached.log for `SEQNO_PERSISTENCE` "Slow operation" / "Notified SeqnoPersistence timeout" entries and note which node they cluster on. | The rebalance is waiting for replica data to be *persisted* on a node that isn't keeping up. `SEQNO_PERSISTENCE` slow ops are the **symptom**, not the cause — repeating ~30 s entries on the incoming node with no resource pressure → inspect the replication transport (H3). |
| H3 | **[Field pattern]** Inspect DCP replication sockets with `ss -ti` on ports 11209/11210 (memcached) and the cluster-manager proxy: producer `rwnd_limited` %, Send-Q, consumer `skmem rb`; plus per-connection `blocked_send_queue_duration` and SIOCOUTQ in the stats.log connection dump; `dmesg` for NIC warnings. | Consumer receive window collapsed to ~12 KB → MB-70640 (kernel autotuning; fixed 7.6.12/7.6.11 MP). **Interim remedy that worked: stop and restart the rebalance** — fresh connections got sane windows and a 13-hour-stuck swap rebalance finished in minutes. All producers blocked with multi-MB Send-Q against a fixed ~128 KB proxy receive buffer on a high-RTT link → network path/proxy-buffer limit: compare loopback (GSI) vs inter-node DCP rates, check `dmesg` (GRO/driver warnings), and engage the network team. |
| H4 | Check DCP queue growth on the source node feeding the slow replica (`cbstats ... dcp`: `items_remaining`, `BufferLogFull` pause counts/durations). | Confirms whether items are queuing on the producer (transport/consumer slow → H3) or not being produced (source overloaded → H1). |
| H5 | **[Field pattern]** An **eject-node** rebalance stalls while the surviving nodes' resident ratio collapses toward 0% and `mem_used` pins above the high watermark. | On **value-eviction** buckets, metadata cannot be ejected: concentrating all vBuckets on fewer nodes can exceed what the survivors can hold, so backfills pause on memory forever. Switch the bucket to full eviction or add capacity before ejecting. (Retrying while keeping the node succeeds — the giveaway.) |
| H6 | **[Field pattern]** One vBucket persistently returns temporary-failure to the app after an interrupted rebalance/takeover (invisible in most stats). | The vBucket was left in a takeover-backed-up state (MB-66609, fixed 7.6.6). Correlate with "Add stream … takeover" entries at the time of the interruption; upgrade. |
| H7 | **[Field pattern]** Buckets flap "not ready" ("verify_warmup took too long"), rebalances fail, connections climb toward 65K, and slow-op traces show a huge **notified** span (seconds-to-minutes between background work finishing and the worker being told). | 7.6.x event-loop starvation regression: under heavy synchronous load the internal notification queue (async completions, new connections, STAT responses) starves — client timeouts trigger reconnect storms that amplify it (MB-70548, fixed 7.6.10 MP1 / 7.6.11). NIC instability (dmesg driver resets) has been the initial trigger. Upgrade. |
| H8 | Rebalance failing at prepare/warmup phases, or "node warming up too long" → Flow I. | — |

### Flow I — Warmup and node lifecycle

**Trigger:** a restarted/recovered node takes long to warm up, buckets stay "not ready", delta-recovery rebalances time out, or a graceful shutdown takes tens of minutes.

| Step | Check | Interpretation and action |
|---|---|---|
| I1 | Check real warmup progress: `cbstats ... warmup` (`ep_warmup_state` and most detail are cbstats-only; `kv_ep_warmup_time` / `kv_ep_warmup_key_count` / `kv_ep_warmup_value_count` exist in Prometheus), and memcached.log "Warmup completed: N keys and N values loaded in S s (keys/s, MB/s)". | Quantifies whether warmup itself is slow (disk-read-bound) or already finished. KV warmup is often innocent: in one case warmup took 8 seconds but the VM's own resume added minutes — distinguish host/VM startup time from KV warmup before tuning KV. Dependent services with bounded bootstrap retries (e.g. Eventing, ~4 min) may need manual redeployment after any long outage. |
| I2 | **[Field pattern]** Delta-recovery rebalances fail with `prepare_delta_recovery` timeout on the first attempt but succeed on retry; memcached.log shows some buckets' warmup starting only after others' "Warmup completed" (many buckets on the node). | All buckets' warmups compete for the shared Reader pool; on cold page cache — especially slow or encrypted/FUSE-overlay storage — the last buckets can't initialise vBucket state within the cluster manager's 5-minute per-bucket timeout. Retries succeed only because the failed attempt pre-warmed the page cache. Raise the prepare timeout (support can advise), stagger/reduce buckets, or fix the storage path. |
| I3 | "verify_warmup took too long" in cluster-manager logs with **no** slow STAT logged in memcached.log. | Head-of-line blocking, not warmup: a multi-second synchronous op (classically `GET_RANDOM_KEY` scanning at ~0% residency, which only returns memory-resident items) held the worker thread the status probe was queued behind. Check for concurrent long ops on that node and the bucket's resident ratio (Flow C5-i). |
| I4 | **[Field pattern]** Graceful stop/bucket delete takes 30+ minutes, log crawling through sequential "~VBucket(): vb:N" lines. | Bucket memory was in swap; tearing down millions of in-memory items faults every page back in (major page-fault spike at shutdown start; RSS ≪ mem_used beforehand). Disable swap on data nodes — `vm.swappiness=0` alone does not prevent it. |

---

## 6. Reading "Slow operation" log entries

memcached.log records any operation exceeding its threshold (Section 2) as a JSON "Slow operation" entry with fields including `conn_id`, `bucket`, `command`, `duration`, `worker_tid`, `peer` and a per-stage **trace**. Trace spans are encoded as `span=timestamp:duration` — timestamps in **nanoseconds**, durations in **microseconds**; gaps between spans are time the request waited without being worked on. Where the time went tells you which flow to follow:

| Dominant span / pattern | Meaning | Go to |
|---|---|---|
| `bg.wait` | Background fetch queued waiting for a reader thread. | Flow C2 (reader threads) |
| `bg.load` | Reading the item from disk. | Flow C3 (disk) |
| Repeating `bg.wait → bg.load` loop on a GET returning "Not found" | Miss-storm rescheduling bug on full eviction (MB-54274). | Flow A4 |
| `sync_write.prepare` with `ack_local ≫ ack_remote` | Durable write waiting on *local* persistence (writer threads / disk). | Flow D2 |
| `sync_write.prepare` with `ack_remote` dominant | Durable write waiting on the replica — replication transport or replica node. | Flow D2 / H3 |
| `bg.wait`/`bg.load` spans inside a **write** operation | Full-eviction insert fetching the existing document (extended-attributes path). | Flow D7 |
| `request` span ≫ everything else, burst shares one `worker_tid` | Blocked frontend worker thread (long synchronous op, STAT head-of-line, or MB-62722). | Flow C5 |
| `request` span ≫ everything else, spread across all `worker_tid`s | Shared backend (disk) saturated by a coordinated burst. | Flow C3 |
| Large **notified** span (background work done, worker told late) | Notification-queue starvation regression (MB-70548) — or, for `COMPACT_DB` specifically, the lost-response bug below. | Flow H7 |
| `COMPACT_DB` with hours-long duration (notified fast, final execute hours later) | Stuck/lost compaction response; compaction daemon blocked. | Flow E2 |
| `SEQNO_PERSISTENCE` (30 s timeouts, repeating) | Waiting for replica persistence during rebalance/durable ops. | Flow H2 |
| STAT slow ops dominating the log, `request` span dominant | Head-of-line queuing of stats streams (often the cluster manager's own probes) — verify real data ops via `mctimings` before blaming the server; a stats call exceeding the manager's ~5 s internal timeout also explains "Control connection to memcached disconnected". | Flow C5 / I3 |
| `store` span consuming the whole duration, resources normal | Process starved of CPU — often external. | Section 4 |
| Slow runtime/scheduling on **all** thread pools at once, identical overhead | Whole-process stall — external cause. | Section 4 |
| Trace contains only `request` + `execute` spans (nothing else) | On ≤7.0.x this client didn't opt into tracing — detail spans are hidden, not absent. | Section 1 caveat |

---

## 7. Quick-reference: cbstats groups for triage

| Group | Use it for |
|---|---|
| (no group / "all") | Top-level engine counters: disk queue, OOM counters, bg fetches, resident ratios, `ep_cursors_dropped`. |
| `memory` | Memory breakdown: `mem_used`, watermarks, checkpoint memory, arena/allocator stats (for the B3/B4 checks). |
| `timings` | Latency histograms: get_cmd/set-path stages, `bg_wait`, `bg_load`, `disk_commit`, `disk_insert`/`update`, `sync_write_commit_*` (per durability level). |
| `checkpoint` | Per-vBucket checkpoint memory and cursor detail (what is holding memory). |
| `dcp` / `dcpagg` | Replication/DCP streams: `items_remaining`, backfills (state, buffer-full), dead connections, per-connection pause reasons and blocked-send durations. |
| `workload` / `dispatcher` | Thread pool sizing (configured and actual) and what each I/O thread is doing right now. |
| `tasks` / `tasks-all` | All background tasks with state and runtime — find stuck or long-running tasks (e.g. compaction). |
| `scheduler` / `runtimes` | Task queue-wait vs execution-time histograms per task type — undersized pool vs slow work. |
| `disk-slowness <secs>` / `diskinfo` / `disk-failures` | Live I/O stalls; on-disk data vs file size (fragmentation); storage-layer failure counters. |
| `kvstore` / `kvtimings` | Storage-engine internals and I/O latency histograms (fsync and friends). |
| `vbucket-details` / `vbucket-seqno` | Per-vBucket drill-down: items, resident ratio, queue ages, seqnos, `might_contain_xattrs`. |
| `durability-monitor` | SyncWrite tracking per vBucket when durable writes stall. |
| `warmup` | Progress, state and ETA when a node is warming up (largely cbstats-only). |
| `connections` (via mcstat/cbstats) | Per-connection detail: send-queue bytes, stuck commands, per-SDK counts. |
| `config` | Effective bucket configuration — verify every threshold in Section 2, especially after upgrades. |

---

## 8. Known issues worth checking by version

If the symptom matches and the cluster is on an affected version, the fastest resolution is usually the upgrade. All references are public issues at jira.issues.couchbase.com.

| Symptom signature | Issue | Fixed in |
|---|---|---|
| CPU/bg-fetch storm from concurrent GETs of non-existent keys on full-eviction buckets (A4/C4) | MB-54274 | 7.6.10 |
| Checkpoint memory bloat on small buckets from DCP reconnect churn (B5) | MB-63341 | 7.2.8 / 7.6.8 |
| Fail-new-data ephemeral bucket with replicas grows past quota after temp-OOM (DCP reconnect loop) (B5) | MB-66810 | 7.2.8 / 7.6.8 |
| Ephemeral auto-delete fires with memory well below the low watermark after failover/rebalance (B9) | MB-64008 | 7.2.7 / 7.6.6 |
| mem_used rises but never falls; not attributable to any subsystem; survives bucket flush (B4) | MB-65450 | 7.6.12 / 8.0.1 |
| One node's disk grows until full; compaction silently stopped; COMPACT_DB stuck for hours/days (E2, Couchstore) | MB-71632 | 7.6.12 (+7.6.11 MP) |
| Rebalance crawls with SEQNO_PERSISTENCE timeouts; DCP consumer TCP receive buffer stuck ~12 KB (H3/F4) | MB-70640 | 7.6.12 (+7.6.11 MP) |
| Buckets flap "not ready", connections climb to the limit, huge *notified* spans in slow-op traces (H7) | MB-70548 | 7.6.10 MP1 / 7.6.11 |
| Compaction limited to one vBucket at a time on read-heavy Couchstore workloads (A9/E4) | MB-64728 | 7.2.8 / 7.6.6 |
| Single vBucket returns persistent temporary-failure after an interrupted rebalance (H6) | MB-66609 | 7.6.6 |
| Magma disk grows: values ≥64 KB stored uncompressed unless client compresses (E7) | MB-63262 | Workaround from 7.6.4 (`magma_min_value_block_size_threshold`); 8.0 compresses server-side |
| UI CPU metric (`sys_cpu_utilization_rate`) misleading in version comparisons (Section 4) | MB-67572 | 7.6.8 (metric fix) |
| Frontend worker thread stall — burst of slow ops sharing one worker_tid (C5) | MB-62722 | Check the issue for your version; upgrade required |
| Monitoring agents reading `/proc/<pid>/smaps` freeze memcached (Section 4) | MB-54674 | External agent behaviour — reconfigure/disable the agent |
| Tombstones not purged for up to 2× purge interval after a rebalance/failover (E6) | MB-8012 — **by design** (MB-72208 open) | n/a (workaround in E6) |
| Oversized writer pools hurt rebalance write amplification (D4) | MB-64310 | Regression reverted — prefer named thread policies over large explicit writer counts |

---

## 9. Before contacting support / escalating

1. **cbcollect_info from the affected node(s), captured while the problem is happening** — memcached.log rolls over quickly under load, and several escalations were prolonged because the problematic window had already rotated away. Enable iostat collection in cbcollect, and install **lsof** and **ss** on data nodes ahead of time — their absence has repeatedly blocked root-cause analysis.
2. The symptom, its start time **with time zone**, and any change made around that time (upgrade, config change, workload change, kernel/OS patch, new monitoring agent, credential rotation, backup-schedule change). Verify the logs sent actually cover the incident window.
3. Graphs for the metrics relevant to the flow used — especially the error counters (`kv_ep_oom_errors`, `kv_ep_tmp_oom_errors`, `kv_ep_item_flush_failed`, `kv_ep_compaction_failed`) — **per node**: single-node divergence is itself a diagnostic.
4. Output of `cbstats ... timings`, `tasks`, `workload`, `dcpagg` and `config` captured during the problem.
5. OS-level evidence: `top` (per-process and per-thread CPU), `iostat -x 5` samples, `df -h`, `free` / `/proc/meminfo` (swap!), `ss -ti` for ports 11209/11210, `dmesg` for NIC/kernel warnings, and `lsof` output if disk usage is unexplained.
6. If clients see timeouts: SDK threshold-tracer / orphaned-response logs showing dispatch vs server durations, and the exact SDK version.

---

*Notes: thresholds quoted are shipped defaults verified against the Couchbase Server KV-engine source; most can be changed per deployment — always check effective values with `cbstats ... config`. Auto-compaction fragmentation thresholds are managed at the cluster level (Settings → Auto-Compaction), not by the data service. Metrics named `kv_*` are the data service's Prometheus families; values called out as "cbstats-only" (actual thread counts, `ep_max_size`, warmup state, several config ratios, `ep_dcp_dead_conn_count`) are not exported to Prometheus. Node-level `sys_*` / `sysproc_*` metrics are produced by the cluster manager. Field patterns are distilled from Couchbase support escalations, anonymised; MB numbers refer to public issues at jira.issues.couchbase.com.*
