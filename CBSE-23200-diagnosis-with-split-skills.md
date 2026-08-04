# Diagnosis: CBSE-23200 — CBAS DCP Ready Queue growth on 7.6.8

## Timeline correction

The log timestamp quoted in the ticket (`2026-07-01T07:15:54.661Z`) *is* the 12:45 disconnect — it's just in UTC, while the dashboards/screenshots are in IST (UTC+5:30). `07:15:54 UTC = 12:45:54 IST`. So the real incident window on the node logs is **~01:30–07:15 UTC** (07:00–12:45 IST). All log analysis below is against that corrected window, on node `lhkolyalcb6p`.

## What was checked

| Check | Source | Result |
|---|---|---|
| cbstats `dcpagg`/`dcp`/`memory` (items_remaining, backfill state) | `stats.log` | **Collection failed entirely** — every cbstats/mcstat/mctimings call errored with `Invalid format for host string: '127.0.0.1:'` / `Failed to determine port number`. This is a cbcollect_info tooling gap on this node, not a symptom — but it means there are **no direct DCP-connection-level stats** from this bundle. |
| memcached.log for OOM/backfill/watermark/ActiveStream messages | `memcached.log` | Zero hits in the entire file (not just the window). This log is running at default INFO level, which doesn't print DCP internals like `ActiveStream::transitionState` or backfill-threshold messages — so their absence doesn't rule anything out, it just means this particular log can't confirm it either. |
| onea.onea_tca link disconnect/reconnect events | `ns_server.info.log` | One clean disconnect at 07:15:54 UTC (12:45 IST), no prior disconnect/reconnect cycle in this window, and **no reconnect afterward** in the captured log range. This matches the reported observation — no connect/rollback loop. |
| CBAS-side errors before the cutover | `ns_server.analytics_warn.log`, `ns_server.analytics_error.log` | **Silent** for the entire 01:30–07:14 UTC buildup — the only warnings (`Failed to send the ack to the dcp producer`) appear in the final ~90 seconds (07:14:21–07:15:xx), which is the socket tearing down, not a cause. |
| CBAS reconnect churn (the CBSE-20470 / MB-63341 / MB-66810 signature) | `memcached.log`, `ns_server.info.log` | Not present — no repeated `authenticated as @cbas` bursts, no repeated Disconnected/Connected cycles. This rules out the reconnect-churn checkpoint-bloat bugs, which is exactly what 7.6.8 already fixed (MB-63341, MB-66810) — consistent with why upgrading didn't help: **this cluster was never hitting those bugs**. |
| Fan-out on the `onea_tca` link | `ns_server.info.log` collection create/drop events | The single `onea_tca` link backs **92 analytics collections created over its lifetime (19 since dropped, ~73 currently active)** — a single DCP consumer connection group driving ingestion into ~70+ separate downstream datasets. 3 more collections were added 2026-06-06, so the fan-out has been growing. |
| Rebalance/topology activity during the window | `rebalance_report_*.json` | None — most recent reports are from July 2025; no rebalance was in progress on 2026-07-01. |

## Root cause

This matches the **consumer-lag/capacity pattern**, not a reconnect-churn bug: *"if the DCP consumer stays continuously connected (no reconnect loop) while checkpoint memory stays pinned... that's a genuine consumer-lag/capacity problem rather than [the known reconnect-churn bugs]."*

**Mechanism:** the `onea.onea_tca` analytics link fans a single DCP consumer connection group out across ~70+ collections/datasets. When the incoming mutation rate briefly outpaces what CBAS can flush/ingest across that many datasets concurrently, the consumer stops acking DCP messages fast enough. On the KV side this shows up exactly as the observed graphs: the producer's per-connection **ready queue backs up** (messages queued faster than acked), which pins **checkpoint memory** (the lagging cursor prevents checkpoint expiry), which drives `mem_used` past the high watermark, collapses resident ratio to 0%, and triggers temp OOMs cluster-wide for the `onea` bucket — until the link is disconnected and the pinned checkpoint/readyQ memory can free.

This is a **capacity/design problem on the consumer side**, not a KV-engine defect — which is exactly why the 7.6.8 upgrade (aimed at the reconnect-churn bugs from CBSE-20470) didn't help this time. There is no KV-engine known-issue in the 7.6.x line matching "ready-queue grows with a stable, non-reconnecting DCP consumer."

## Gaps / caveats

- No working cbstats from this node's bundle — items_remaining, dcp_num_running_backfills, and checkpoint-memory-bytes numbers could not be confirmed directly; the conclusion is built from the CBAS-side link lifecycle logs plus process-of-elimination against known KV bugs.
- Only one node's cbcollect (`lhkolyalcb6p`) was analyzed in depth; bundles for 6 other nodes (`lhkolyalcb1p`–`lhkolyalcb7p`) are also available and were not yet cross-checked. A pass with working cbstats would let us directly see `items_remaining` for the `cbas:onea_tca` DCP connections and `kv_ep_checkpoint_memory_bytes` climbing in lockstep with the readyQ.

## Recommendations

1. **Reduce per-link fan-out** — split `onea_tca` into multiple analytics links/connection groups so no single DCP consumer has to keep ~70+ downstream datasets drained. This is the most direct fix for the actual bottleneck.
2. **Ask the Analytics/CBAS team to check ingestion-pipeline and GC metrics for 01:30–07:15 UTC on 2026-07-01** (partition-writer backlog, flush queue depth, JVM GC pause times) — this will confirm whether it was pure throughput fan-out or a GC/heap stall on the CBAS node that stopped it draining.
3. **Correlate with the KV-side write rate** into `onea` around 01:30 UTC (07:00 IST) — if there's a recurring burst (e.g., start-of-trading-day TCA writes), that's the trigger; staggering/throttling that burst, or scaling CBAS ingestion parallelism ahead of it, is a workaround short of the link-splitting fix.
4. **Stopgap**: alert on `kv_ep_checkpoint_memory_bytes` or `mem_used` approaching the high watermark for `onea` specifically, so the link can be proactively paused before resident ratio collapses — cheaper than a full temp-OOM event.
5. Next time this happens, collect a **3-node cbcollect_info with a working cbstats path** (fix whatever caused the port-detection failure in this bundle) plus CBAS JVM GC logs, so `items_remaining`/backfill state can be confirmed directly instead of inferred.

## Claude Usage:

<img width="507" height="906" alt="Screenshot 2026-08-03 at 5 32 33 PM" src="https://github.com/user-attachments/assets/d78fae26-661b-41f4-9615-1532b295df17" />

