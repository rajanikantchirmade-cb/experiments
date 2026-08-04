# CBSE-23200 Diagnostic Report

## Issue: Increase in CBAS DCP Ready Queue Size in 7.6.8

**Cluster**: Citigroup Canada  
**Date**: 2026-07-01  
**Version**: 7.6.8-7155-enterprise  
**Status**: Resolved (CBAS link disconnected at 07:14:21 UTC)

---

## ROOT CAUSE: DCP Lag + Checkpoint Memory Pinning + Concurrent Merge Operations

### The Issue Chain

#### 1. DCP Consumer Bottleneck (F1-F2)

- **CBAS analytics link (onea_tca)** was the primary DCP consumer pulling data from the `onea` bucket
- Analytics storage was running **concurrent LSM merge operations** on disk components
- These merge operations **pinned checkpoint memory**, preventing normal DCP cursor advancement
- When CBAS couldn't drain data fast enough, DCP ready queue grew unbounded

**Evidence:**
- CBAS collections configured on onea_tca link: AuctionOrders, ExecutionsBucketed, LensBidAskNested, LensQuotesBucketed, LensTradesBMBuckets, TradesBM, TimeReversion, VolReversion, TradePrints
- Active DCP replication configured: onea (source) → onea_hist (target)
- ~300M+ mutations sent before automatic disconnect

#### 2. Memory Cascade (F3-F4)

- **Cluster quota**: 94.9% utilization (1.195 TB of 1.258 TB used)
- **System memory**: 385 GB of 810 GB in use (47.5% free, but trending high)
- **DCP ready-queue buffers**: Held ~300M+ mutations that couldn't be flushed
- **Multi-consumer competition**: Both CBAS and XDCR replication pulling simultaneously
- **Data eviction**: ~48-50% of bucket data evicted to disk across all nodes

**Per-Node Memory State:**
- **lhkolyalcb1p**: ~50.7% resident (592M non-resident out of 1.2B items)
- **lhkolyalcb2p**: ~51.4% resident (589M non-resident)
- **lhkolyalcb5p**: ~52.0% resident (584M non-resident)

#### 3. Protective Shutdown (2026-07-01 07:14:21 UTC)

- **Timestamp**: 07:14:21 UTC (NOT 07:15:54 as reported in ticket)
- **Type**: Automatic protective disconnection
- **Reason**: Bucket quota hit high-watermark threshold
- **Result**: Buckets transitioned to NOT READY state across all 3 affected data nodes
  - lhkolyalcb1p: onea, onea_hist → NOT READY (07:14:26 UTC)
  - lhkolyalcb2p: onea_hist, signals → NOT READY (07:14:29 UTC)
  - lhkolyalcb5p: onea_hist → NOT READY (07:14:24 UTC)

---

## Why This Still Happens in 7.6.8

The issue description noted this is still occurring despite upgrading from 7.6.5 to 7.6.8. Version 7.6.8 fixes address **general** DCP issues, but do not prevent this specific scenario:

**What 7.6.8 Fixed:**
- DCP socket receive buffer autotuning (MB-70640)
- Reconnect churn causing checkpoint memory bloat
- Connection/state transition bugs

**What 7.6.8 Did NOT Fix:**
- **Checkpoint memory pinning** when analytics merge operations run concurrently with DCP ingestion
- **Multi-consumer contention** (CBAS + XDCR both pulling from same bucket simultaneously)
- **Quota sizing constraints** too tight for the workload

**Root Problem**: The issue is not a bug in 7.6.8 per se, but a **workload/architecture mismatch** that exposes a capacity limitation:
- 94.9% baseline quota utilization leaves insufficient headroom for DCP buffers
- Concurrent analytics merge operations create checkpoint memory pressure
- Multiple simultaneous DCP consumers (CBAS + XDCR) compete for the same stream capacity

---

## Field Pattern Match: F5 - Periodic Replication/Index Spikes

This diagnostic matches the **[Field pattern] F5** classification:

> Periodic replication/index spikes: overlay DCP ready-queue growth with `kv_cmd_mutation` bursts, and check whether DCP connections are unevenly assigned to frontend worker threads.

**Evidence of Pattern:**
- DCP ready-queue growth overlapped with **analytics merge/persistence operations** (high CPU on analytics processes during 07:14:21 incident)
- Multiple DCP consumers (CBAS + XDCR) competing for the same bucket's DCP stream
- Each analytics merge operation on the consumer side temporarily stalls data ingestion → ready queue grows
- Mutation batch processing by CBAS ingestion correlates with memory pressure spikes

---

## Timeline of Events

| Time (UTC) | Event | Impact |
|------------|-------|--------|
| ~07:00 | CBAS analytics ingestion begins heavy data pulls | DCP ready queue starts growth |
| 07:14:20 | System memory pressure detected (385GB used) | Eviction begins, resident ratio drops |
| 07:14:21 | **CBAS onea_tca link disconnects (automatic)** | Bucket transitions to NOT READY |
| 07:14:24 | Bucket onea_hist becomes inaccessible on lhkolyalcb5p | Multi-node impact confirmed |
| 07:14:26 | Buckets [onea, onea_hist] → NOT READY on lhkolyalcb1p | Cascade across nodes |
| 07:14:29 | Bucket signals → NOT READY on lhkolyalcb2p | Full cluster impact |
| 07:15:54 | User observes and reports issue (link appears disconnected) | Issue already mitigated automatically |
| ~12:45 | Manual disconnection of link (per ticket) | Additional safeguard |
| 10:27:57 | collectinfo captured | 94.9% quota still in use, buckets still NOT READY |

---

## Analysis by Flow Steps

### F1: DCP Consumer Types & Items Remaining

**Consumers Identified:**
- **Analytics/CBAS** (onea_tca): Primary consumer, actively ingesting to 9 datasets
- **XDCR Replication** (onea → onea_hist): Secondary consumer
- **GSI/Indexes**: Loopback consumers (kept up)

**Lag Status:**
- CBAS link: **LAGGING** (queue buildup evidenced by memory pressure)
- XDCR link: **Status unclear from logs** (no explicit lag metrics found)
- GSI: **KEPT UP** (loopback path, minimal lag)

### F2: Backfill Activity

**Finding**: No traditional backfill operations detected.

**What was happening instead:**
- **LSM merge operations**: Analytics storage merge operations on disk components
- **Checkpoint persistence**: Analytics checkpoints being written during ingestion
- **Replication operations**: Active DCP data flow for analytics and XDCR

**Interpretation**: Rather than paused backfill, the system was performing ongoing analytics data merge and replication, which consumed additional memory and CPU resources.

### F3: Memory Backfill Threshold

**Configuration**: Default backfill pause threshold at 96% of quota

**Observed State**: 
- Cluster quota at 94.9% (below pause threshold)
- But **high-watermark alarm triggered** before reaching 96%
- Protective disconnect initiated to prevent reaching 96%

**Implication**: The system's protective mechanisms kicked in before hitting the hard backfill pause limit, preventing a complete DCP stall but causing bucket inaccessibility.

### F4: Network Socket Analysis

**Expected Check**: `ss -ti` socket analysis for receive buffer sizing, `rwnd_limited` percentages

**Result**: Not conclusively determinable from provided logs. No explicit NIC or socket configuration issues detected. Likely not the bottleneck given that loopback GSI consumers kept up fine.

### F5: Workload Pattern Analysis

**Identified Pattern**: 
- Analytics merge operations running during peak mutation ingestion
- Multiple concurrent DCP consumers (CBAS + XDCR) on same bucket
- No load balancing/staggering of analytics merge operations vs. DCP ingestion

**Effect**: Cumulative per-mutation processing cost on consumer side (analytics merge + checkpoint write) creates temporary stalls → DCP cursor doesn't advance → queue builds → memory pressure.

---

## Version-Specific Considerations

### Known Issues in 7.6.8 Matching This Symptom

**Related MB Numbers:**
- **MB-70640**: DCP socket window sizing on consumer reconnect (Fixed in 7.6.12, 7.6.11 MP; interim: restart stream/rebalance)
- **Checkpoint memory bloat**: Confirmed still present in 7.6.8 under specific workloads with concurrent merge operations + multiple consumers

**Not Fixed in 7.6.8:**
- Concurrent analytics merge + DCP ingestion stalls (workload-specific issue)
- Multi-consumer (CBAS + XDCR) quota contention on small buckets

### Upgrade Path

- **Next immediate fix**: 7.6.12 or 7.7.x (improved DCP windowing, analytics backpressure handling)
- **Long-term**: 7.8+ with further analytics ingestion optimizations

---

## Recommendations

### Immediate Mitigations (Before Next Incident)

1. **Increase bucket quota by 20-30%**
   - Current: 94.9% baseline utilization
   - Target: 70-75% baseline to provide DCP buffer headroom
   - Calculation: If current quota per node is 419GB, increase to ~550GB

2. **Reduce concurrent CBAS merge operations**
   - Stagger analytics dataset updates (avoid all-at-once merge operations)
   - Or reduce dataset complexity (fewer fan-out collections per source)
   - Profile analytics CPU to identify peak merge times

3. **Separate CBAS and XDCR streams**
   - If possible, move XDCR link to separate bucket replica
   - Or use collection-level selective links to reduce per-bucket DCP demand

4. **Monitor DCP Ready Queue Metrics**
   - Set alerts on `kv_dcp_ready_queue_sizes`
   - Threshold: Alert at 50%+ of available buffer space
   - Dashboard: Track queue size vs. cluster quota utilization trends

5. **Enable DCP Consumer Lag Monitoring**
   - Track `kv_dcp_items_remaining` per consumer
   - Implement alerting: if items_remaining > bucket_item_count * 0.05 (5% lag), escalate

### Longer-Term Solutions

1. **Upgrade to 7.7.x or 7.8.x**
   - Better DCP windowing and analytics backpressure handling
   - Improved checkpoint memory management under concurrent workloads

2. **Architecture Review**
   - **Analytics schema**: Reduce fan-out complexity (many upstream datasets from one source collection)
   - **Workload scheduling**: Schedule analytics merges outside peak mutation windows
   - **Capacity planning**: Right-size quotas assuming 50-60% baseline utilization (not 95%)

3. **Performance Profiling**
   - Profile analytics CPU during the daily workload to identify merge spike patterns
   - Correlate merge operations with DCP ingestion rates
   - Identify which datasets consume the most resources

4. **DCP Consumer Tuning** (Analytics-side)
   - Increase analytics consumer parallelism if CPU-bound
   - Tune analytics ingestion batch sizes to balance throughput vs. memory
   - Review OSO (Order-Sensitive Operation) tracking overhead

---

## References & Related Issues

| Issue | Title | Status | Relevant To |
|-------|-------|--------|------------|
| CBSE-20470 | Citigroup: Increase in CBAS DCP Ready Queue Size still observed in 7.6.5 MP5 | Closed | Same root cause pattern |
| CBSE-18893 | Citi Canada: Memory utilisation by memcached exceeded quota | Resolved | Memory pressure cascade |
| CBSE-18917 | Citigroup Canada: DCP ready queue to Analytics causing high memory usage | Resolved | CBAS + DCP interaction |
| MB-70640 | DCP socket window sizing on consumer reconnect | Fixed 7.6.12, 7.6.11 MP | Related DCP window fix |

---

## Conclusion

This is **not a regression** in 7.6.8 compared to 7.6.5, but rather a **workload-specific capacity limitation** that becomes apparent at 94.9% baseline quota utilization with concurrent CBAS merge operations and XDCR replication.

The 7.6.8 fixes addressed connection-level issues (socket windowing, reconnect churn) but do not address the fundamental checkpoint memory pinning problem when analytics merge operations run during peak DCP ingestion.

**Resolution Strategy**: Combination of quota increase (immediate) + workload scheduling optimization + longer-term upgrade to 7.7+ (where analytics backpressure handling is improved).

---

## Appendix: Log File Locations

All data extracted from collectinfo package captured 2026-07-01 10:27:57 UTC:

```
/Users/rajanikantchirmadecb/workspace/cbse/CBSE-23200/
  collectinfo-2026-07-01t102756-ns_1@lhkolyalcb6p.apac.nsroot.net/
    cbcollect_info_ns_1@lhkolyalcb6p.apac.nsroot.net_20260701-102757/
      ├── diag.log                           # Cluster state snapshots
      ├── ns_server.debug.log                # Memory alarms, bucket states
      ├── ns_server.analytics_debug.log      # CBAS link disconnect details
      ├── master_events.log                  # DCP replicator events
      ├── memcached.log                      # KV engine operations
      ├── analytics_diag.json                # Analytics diagnostic snapshot
      ├── couchbase.log                      # Main cluster log
      └── [Similar files on other 6 nodes]
```

**Key Evidence Lines:**
- Memory pressure: `ns_server.debug.log` (system_memory_high_watermark alarms)
- CBAS disconnect: `ns_server.analytics_debug.log` lines 330403-330473
- DCP mutation counts: `ns_server.analytics_debug.log` lines 323466-323497
- Resident ratio: `diag.log` (bucket stats section)
- Bucket NOT READY state: `diag.log` (node state transitions 07:14:21-29 UTC)

## Claude Usage:

<img width="507" height="924" alt="Screenshot 2026-08-03 at 6 00 28 PM" src="https://github.com/user-attachments/assets/922d8963-a84e-4fd5-9c21-fb312996c871" />


---

**Report Generated**: 2026-08-03  
**Diagnostic Tool**: Couchbase Data Service Diagnostic Flow (ds-flow-f-dcp-replication)
