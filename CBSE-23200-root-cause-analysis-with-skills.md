# CBSE-23200: Increase in CBAS DCP Ready Queue Size on v7.6.8 — Root Cause Analysis

**Customer:** Citigroup Canada
**Version:** 7.6.8
**Incident date:** 2026-07-01, ~01:30–07:15 UTC (~07:00–12:45 IST)
**Status:** Root cause identified

## Summary

The CBAS DCP Ready Queue Size increase on v7.6.8 was **not** caused by the same
mechanism as the earlier CBSE-20470 (7.6.5 MP5) ticket — no connect/rollback loop
and no dropping/recreating of KV collections were observed this time. Instead, the
logs show an **Analytics(CBAS)-internal network-channel stall** that caused the
Analytics ingestion pipeline to fall behind consuming DCP mutations from KV. Because
KV cannot discard data a consumer hasn't acknowledged, the DCP ready queue /
checkpoint memory for the `onea` bucket grew unbounded over ~6 hours until the
high watermark was crossed, resident ratio collapsed to 0%, and Temp OOMs cascaded.

Since the trigger is on the Analytics side, the KV-only upgrade to 7.6.8
(recommended after CBSE-20470) did not address this failure mode.

## Cluster topology (confirmed from collectinfo)

- **KV data nodes hosting `onea`:** cb1p, cb2p, cb5p
  (confirmed via `"bucket":"onea"` volume in `memcached.log`)
- **Analytics (CBAS) nodes:** cb6p, cb7p
- Link `onea.onea_tca.Local` streams multiple datasets (`onea`, `onea_hist`,
  `onea_tca`) from KV into the 2-node Analytics cluster.

## Evidence — KV side

All three data nodes show the same signature at the moment the link was manually
disconnected (07:14:21Z): thousands of DCP streams to the `cbas:Local:onea:...`
producer connections closed with large non-zero `remaining items` counts.

| Node | Streams closed (non-zero backlog) | Total un-sent items |
|---|---|---|
| cb1p | 2,974 | 109.3M |
| cb2p | ~64k | 119.1M |
| cb5p | ~64k | 104.7M |

`memcached.log` also shows repeated **"Handling slow stream"** messages where
individual stream IDs (collections multiplexed on the Analytics DCP connection)
were tens of millions of sequence numbers behind the vBucket's high-seqno, yet
remained in `state: in-memory` the whole time (never converted to backfill /
cursor-dropped). This is the memory that piled up in KV — held because Analytics
hadn't read it off the socket yet.

## Evidence — Analytics side (the trigger)

From `ns_server.analytics_periodic_dump.log` (5-minute thread dumps), tracking the
long-running CBAS ingestion job feeding `onea` (job `0.138041`, 16 parallel
partition "BO" sender threads used to shuffle DCP mutations between the 2
Analytics nodes):

- From the job's first appearance in retained logs (2026-06-30 11:07) through
  **2026-07-01 00:37, all 16 partition threads were healthy** — `stuck = 0` in
  every 5-minute sample.
- Starting at **2026-07-01 01:07** — exactly when the reported ready-queue growth
  begins — a subset of threads began showing:
  `WAITING on NetworkOutputChannel`, with `writeCredits: 0` and the channel
  already half-closed (`remoteClose: true, remoteCloseAck: true`). The receiving
  side had cleanly closed its end of the internal shuffle channel, but the
  sending thread was never released and stayed blocked forever trying to push
  more data into a channel that will never accept it again.
- The number of stuck threads fluctuated over the incident window: 4, 4, 1, 5, 0,
  1, 2, 2, **8**, 2, **9**, 4 (01:07 → 07:07) — roughly half of this job's 16
  partitions were intermittently wedged for ~6 hours before the disconnect.
- No `IOException` / socket-reset / exception was logged on either Analytics node
  around 01:00–01:10. This was **not a network blip** — it was a silent
  channel-lifecycle leak in the Analytics dataflow (Hyracks) layer: the remote
  side finished/closed its input cleanly, but that close was never propagated
  back to unblock the local sender.

As more partitions got stuck, the ingestion pipeline for `onea`/`onea_tca` fell
further behind acknowledging DCP mutations, driving the producer-side (KV) ready
queue growth described in the ticket. Over ~6 hours this pushed `onea` past the
high watermark, collapsed resident ratio to 0%, and triggered the Temp OOM storm.
Disconnecting the link worked because it killed the stuck consumer.

## Why this differs from CBSE-20470

CBSE-20470 (7.6.5 MP5) showed a connect/rollback loop and KV collection
drop/recreate — explicitly **not** observed in this incident. The 7.6.8 upgrade
addressed that failure mode but not this one, which is a different (Analytics-side)
defect producing the same high-level symptom. It is the same *class* of problem as
CBSE-18917 (DCP ready queue to Analytics causing high KV memory usage), just
triggered by a different underlying bug.

## Workarounds / recommendations

1. **Proactive link bounce** — periodically (e.g., nightly, off-peak) disconnect
   /reconnect the CBAS link, or roll-restart the Analytics service, to recycle
   long-running ingestion jobs before their shuffle channels can accumulate stuck
   threads. The job identified here (`0.138041`) had been running continuously
   for 20+ hours before it began leaking.
2. **Alert on leading indicators** before it escalates to OOM: monitor
   `kv_ep_checkpoint_memory_bytes` / `mem_used` trend for the `onea` bucket and
   `cbstats dcp` `items_remaining` for the `cbas:*` connections. Alert well before
   the 85%/93% watermarks so the link can be disconnected proactively instead of
   waiting for Temp OOMs.
3. **File a defect with Analytics engineering** — the stuck
   `NetworkOutputChannel` (`remoteClose`/`remoteCloseAck = true` but
   `writeCredits: 0`, thread permanently blocked) points to a channel-cleanup race
   in the Hyracks shuffle/exchange operator. This needs an Analytics-side fix, not
   a KV-side one. Full stack traces are available in
   `ns_server.analytics_periodic_dump.log` on cb6p/cb7p and can be extracted for
   attachment.
4. Since this is a 2-node Analytics cluster, the shuffle-channel problem only
   exists because data must cross the network between CBAS nodes. Reviewing
   whether the ingest job's parallelism (16 partitions) is oversized for this
   workload could reduce the number of channels that can leak — this is a
   mitigation, not a fix.

## Next steps

- Extract full stack traces for all 16 partitions of job `0.138041` (all frames)
  from the periodic thread dumps for attachment to an Analytics-engineering
  Jira ticket.
- Confirm with Analytics engineering whether a known issue matches this
  channel-lifecycle signature, and whether a fix/workaround exists in a later
  Analytics release.

## Claude Usage :

<img width="519" height="768" alt="Screenshot 2026-08-03 at 3 38 35 PM" src="https://github.com/user-attachments/assets/187ccc3b-e39c-4122-b23e-05411cbc73b9" />

<img width="519" height="768" alt="Screenshot 2026-08-03 at 4 14 38 PM" src="https://github.com/user-attachments/assets/faf5ba0d-6474-4e67-88d5-5b634e161a95" />
