# Root Cause Analysis — CBSE-23200 (Citigroup Canada, CBAS DCP Ready Queue, 7.6.8)

Investigation based on cbcollect_info bundles for all 7 nodes (cb1p–cb5p = KV data nodes, cb6p/cb7p = Analytics/CBAS nodes). The picture that emerges is consistent and well-evidenced across `memcached.log`, `ns_server.stats.log`, and the CBAS `analytics_*` logs.

## Timeline reconstructed from logs

| Time (UTC) | Event |
|---|---|
| ~00:00 | `onea` bucket mem_used ≈ 214 GB/node (baseline) |
| ~02:00–02:30 | mem_used already oscillating 260–310 GB/node — memory pressure begins hours before the window the graphs highlight |
| 04:00–07:00 | mem_used **pinned at ~323–326 GB/node**, essentially the bucket's full per-node quota (`max_size=348127232000` ≈ 324 GiB, from the memcached bucket-create config string) |
| 05:23–07:15 | Continuous bursts (100+ distinct events, one every 20–90s) of `ActiveStream::transitionState: Transitioning from in-memory to backfilling` + `scheduleBackfill_UNLOCKED register cursor` for **every** CBAS collection-stream on a given vbucket simultaneously |
| 06:38 onward | Sharp rise in `WARNING (onea) Failed background fetch for vb:N, seqno:-5` (up to 759/min) and `Slow runtime for 'Destroying closed unreferenced checkpoints'` / `'Paging out items'` |
| 07:15:54 UTC (12:45 IST) | `Disconnected bucket onea on link onea.onea_tca.Local` / `Disconnected link` — the manual mitigation |
| 07:20 | mem_used **collapses from ~300GB to ~25–35 GB/node within 5 minutes** |

## What's actually driving it

1. **Bucket `onea` feeds an unusually large number of Analytics datasets.** At least 3 separate CBAS links off this one bucket were found — `onea.onea_tca` (74+ datasets), `onea.onea_data`, `onea.onea_common` — plus `onea_hist.onea_data` (~180 datasets, e.g. `LensOrders`, `LensExecutions`, `LensTrades`...). CBAS uses collection-aware **shared-connection DCP streaming**: each dataset is a separate logical stream (Stream-ID / `sid`) multiplexed onto a small number of physical DCP connections. `sid` values up to 145 were observed on a single connection, and ~32 such connections per KV node for the `cbas` link alone — i.e. thousands of concurrent per-vbucket-collection DCP cursors being tracked per KV node just to serve Analytics.

2. **Checkpoint memory is retained per-vbucket until the slowest cursor consumes it.** With hundreds of independent Analytics cursors per vbucket, ep-engine's checkpoint manager comes under sustained pressure. Its safety-valve — **cursor dropping** (force a lagging DCP consumer off its in-memory checkpoint cursor and back onto a disk backfill) — was firing repeatedly, rotating across essentially every vbucket on the node every 20–90 seconds for hours.

3. **The safety valve backfires at this scale.** Because all ~100+ dataset-streams for a vbucket share one connection, a single cursor-drop event forces *all of them* to simultaneously flip to `backfilling` and reschedule a disk-backed scan (`Backfill for eq_dcpq:cbas:...vb:N is pending` — tens of thousands of these). Each rescheduled backfill needs its own scan buffer, so the "relief" mechanism **consumes more memory instead of freeing it** — a self-reinforcing loop, not a stable release valve.

4. **This pins the bucket at its memory quota**, and once free memory is exhausted, the storage layer itself starts failing to service the backfill scans (`Failed background fetch ... seqno:-5`, thousands of occurrences), resident ratio collapses toward 0%, and Temp OOM starts blocking normal front-end KV ops — exactly the timeouts/memory exceptions the app team reported.

5. On the CBAS side, `Failed to send the ack to the dcp producer` (netty `StacklessClosedChannelException`) only appears right at 07:14–07:15, i.e. as a **consequence** of the connections being torn down, not a cause. There is no `Connected`/`Disconnected` churn before the final manual disconnect — confirming that this is **not** the connect/rollback loop seen in CBSE-20470. It's a different mechanism.

## Why this recurred after upgrading to 7.6.8

CBSE-20470's fix was almost certainly for the *connect/rollback loop*. This ticket's signature — massive concurrent per-collection cursor-drop/backfill storms driven by an unusually high dataset count per bucket — is a distinct, scale-driven interaction between checkpoint memory management and CBAS's shared multi-collection DCP streaming. It matches the pattern in CBSE-18893 and CBSE-18917 far more closely, suggesting this is a still-unresolved scalability limitation, not something 7.6.8 was ever meant to fix.

## One anomaly worth flagging back to the customer

Every other day in this log range shows a clean daily cycle: link disconnects ~00:00–00:20 UTC, reconnects ~10:30–11:30 UTC (~11h offline). On 2026-07-01, **that scheduled disconnect never happened** — the link stayed connected from 06-30 11:04 straight through to the incident. If that daily disconnect/reconnect is customer-side automation acting as an (inadvertent) safety valve for this exact memory buildup, its failure to fire that night is likely the proximate trigger. Worth asking them to check that job's logs.

## Recommendations

- **Immediate/operational:** Alert on `mem_used` approaching the bucket's per-node quota for `onea`, and proactively disconnect the CBAS link before it saturates, rather than waiting for app-level TMPFAIL/timeouts. Also confirm why the nightly disconnect automation didn't run on 07-01.
- **Reduce cursor fan-out:** If feasible, consolidate the very large number of small datasets (especially the `Lens*` family and similar per-instrument collections) into fewer, wider collections, or spread ingestion across more CBAS/KV pairings so no single vbucket carries hundreds of concurrent Analytics cursors.
- **Tuning:** Review `checkpoint` memory / cursor-dropping thresholds for `onea`, and whether there's headroom to raise the per-node bucket quota to give more buffer before cursor-dropping engages.
- **Escalate as a product limitation:** Given the same signature spans CBSE-18893 → CBSE-18917 → CBSE-20470 → this ticket across multiple versions including 7.6.8, this looks like an architectural scaling gap between ep-engine cursor-dropping and CBAS's shared-connection multi-collection streaming when dataset counts get into the hundreds — worth a dedicated engineering bug rather than treating each occurrence as independent.
