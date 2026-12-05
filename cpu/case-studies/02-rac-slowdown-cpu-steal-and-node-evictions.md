# Case Study: Slow Connections and Node Evictions in a Four-Node RAC

## Incident classification

**Observed:** Slow database connections and slow OS commands; database contention; node 1 and node 4 evictions and OS restarts.

**Confirmed cluster event:** CSSD reported missed inter-node communication and removed nodes to preserve cluster integrity.

**Root cause:** Unresolved. The evidence includes database contention, recurring NIC transmit timeouts, CSSD thread scheduling delays, and guest CPU-steal measurements. It does not establish which underlying component caused the full incident.

**Time scope:** Primary incident on Dec 2, 2026, with historical evidence from Nov 25–Dec 1, 2026. Times below are UTC.

## Summary

The four-node RAC showed slow database connections and slow OS commands. Five hourly AWR reports covering approximately 00:00–05:01 on Dec 2 showed substantial database activity and contention. At 05:29, node 1 logged an `enp1s0` transmit queue timeout. GI logs recorded repeated communication issues and missing heartbeats between nodes. CSSD then reported that nodes 1 and 4 could not communicate with the cluster and were going down to preserve cluster integrity. Both nodes restarted, and their database instances came back later.

Earlier evidence shows this was not the first communication-related event. On Nov 28, node 1 logged an RDS/TCP reconnect stall involving node 4 shortly before node 4 was evicted. Transmit timeouts were also logged on nodes 1 and 4 on Nov 28, Nov 30, and Dec 1.

OS checks showed elevated CPU steal on nodes 1 and 4 in samples from Nov 25 and Dec 1. Post-restart samples on Dec 2 also showed more steal on nodes 1 and 4 than on nodes 2 and 3. This is evidence of delayed vCPU service in those samples; it does not identify why it occurred or prove that it caused the network timeouts.

The evidence supports both database performance pressure and a cluster communication failure. It does not establish that database contention caused the eviction, nor does it identify a specific hardware or network-path fault.

## Timeline

| Time (UTC) | Evidence |
|---|---|
| Nov 25, 06:06 and 08:30 | `top` snapshots on node 1 showed 18.2% and 36.8% CPU steal. At 08:30, 1- and 5-minute load averages were about 133 on a 128-vCPU host. |
| Nov 25, 06:00 and 08:36 | Node 4 `top` snapshots showed 30.6% and 8.2% CPU steal, demonstrating that the value varied between samples. |
| Nov 25, 08:19–08:55 | Hang-monitor excerpts showed waits involving `oracle thread bootstrap`, `latch free` (identified in the excerpt as the OS process allocation latch), `enq: PV - syncstart`, and `enq: PR - contention`. |
| Nov 28, 08:00:18 | Node 1 logged an RDS/TCP reconnect to node 4 “stalling for more than 1 min.” |
| Nov 28, 08:02:24 | Node 4 GI logs reported that it was evicted by node 1 after missing communication. |
| Nov 28, 08:39:31 | Node 1 GI logs reported node 4 was being evicted again after missing-heartbeat warnings. |
| Nov 28, 09:37:22–09:37:25 | Node 1 logged an `enp1s0` transmit queue timeout, followed three seconds later by an `enp0s5` TX timeout. |
| Nov 30–Dec 1 | OS messages recorded additional `mlx5_core` TX timeouts on node 4 and a `NETDEV WATCHDOG` timeout on node 1. |
| Dec 1 | SAR daily averages showed 18.25% CPU steal on node 1 and 14.44% on node 4, versus 0.01% on node 2 and 0.93% on node 3. |
| Dec 2, 00:00–05:01 | AWR reports showed high cluster activity and contention, including global-cache, process synchronization, shared-pool latch, commit, and cache-buffer latch waits. |
| Dec 2, 04:10:14 | Node 1 GI alert recorded communication issues between nodes 1 and 4. |
| Dec 2, 05:29:03 onward | GI recorded repeated communication issues. CSSD reported missing heartbeat communication; node 1’s OS messages logged an `enp1s0` transmit queue timeout at 05:29:34. |
| Dec 2, 05:30:00–05:30:04 | Nodes 4 and 1 logged `CRS-1609` messages indicating loss of cluster communication and node shutdown to preserve cluster integrity. |
| Dec 2, 05:30:27 | Node 4 logged that voting file `/dev/DATADISK08` was offline. This was logged after the CSSD shutdown sequence had begun; its role in the event is not established. |
| Dec 2, 05:31–05:36 | OS boot records showed nodes 1 and 4 had restarted. Database instance startup times were 05:34:32 on node 1 and 05:35:43 on node 4. |

## Database evidence

The five hourly AWR reports showed significant database load before the eviction. Cluster average active sessions were approximately 110–135 across the reported intervals. One representative 00:01–01:00 report listed:

| Wait event | Share of DB time |
|---|---:|
| `gc buffer busy acquire` | 14.47% |
| `enq: PV - syncstart` | 10.17% |
| `latch: shared pool` | 9.61% |
| `log file sync` | 7.90% |
| `latch: cache buffers lru chain` | 7.74% |

These waits support database contention during the slowdown. AWR identifies workload and wait patterns; it does not by itself show that the database caused the OS network timeout or CSSD eviction.

Separate node 4 DB traces also showed an LMON timeout-related ORA-700 at about 02:49 and PR1U recovery-path errors later in the 03:15–03:17 period. These occurred before the 05:29 network and heartbeat sequence, but the evidence does not connect them causally.

After the restarts, open-PDB distribution differed substantially from the previous day. That indicates a changed service and workload distribution after recovery; it does not prove that nodes 1 and 4 had little database work before the incident.

## OS checks and results

The following checks were used to distinguish guest CPU load, blocked work, memory pressure, and current network state.

| Check | What it showed | Interpretation limit |
|---|---|---|
| `date -u`, `uptime`, `last -xF` | Established collection times and showed recent restarts on nodes 1 and 4. | Reboot history confirms a restart, not by itself why it occurred. |
| `vmstat 1 5` on all four nodes | In a post-restart comparison, interval `%st` averaged about 9.3% on node 1, 0% on node 2, 1.3% on node 3, and 11.5% on node 4. | The first `vmstat` row is since-boot averages; exclude it when calculating the short interval. This sample was after the incident. |
| `sar -u -f /var/log/sa/sa01` | Dec 1 daily averages showed 18.25% steal on node 1 and 14.44% on node 4, compared with near-zero steal on nodes 2 and 3. | Daily averages do not show the exact conditions at 05:29 on Dec 2. |
| `ip -s link show dev enp1s0` | Post-restart RX/TX error and drop counters were zero on nodes 1 and 4. | Counters were sampled after the restarts; they do not erase historical TX timeout messages. |
| `ethtool -S enp1s0` | Post-restart physical error/discard and queue-drop counters were zero or near zero. | These counters were not a capture of the failing interval. |
| `ping -I enp1s0` between nodes 1 and 4 | Five packets each way completed with no loss; the maximum observed RTT was about 15 ms. | This was a short post-recovery test, not evidence that the path was healthy during the eviction. |
| `cat /proc/pressure/cpu /proc/pressure/io` | The requested PSI files were unavailable in the environment. | No PSI history was available from this check. |

The Nov 25 `top` samples and Dec 1 SAR output show elevated and variable CPU steal on nodes 1 and 4. The Dec 2 short `vmstat` sample after recovery showed the same node-level contrast. These measurements are useful OS scheduling evidence, but do not establish the cause of the network timeouts.

## Network and Clusterware evidence

OS messages recorded repeated `mlx5_core` transmit timeouts:

- Nov 28: node 1 `enp1s0`, queue 5, with `enp0s5` also reporting a TX timeout three seconds later.
- Nov 30: node 4 `enp1s0`, queue 4; further node 4 TX timeout entries later that day.
- Dec 1: node 4 `enp1s0`, queue 4, and node 1 `enp1s0`, queue 6.
- Dec 2: node 1 `enp1s0`, queue 2, with the kernel reporting about 15.1 seconds since the last transmission.

GI logs show communication issues before the final eviction sequence. On Dec 2, `CRS-7503` communication warnings appeared between nodes 1 and 4 at 04:10 and repeatedly from 05:29. Heartbeat warnings followed. At 05:30, `CRS-7509` reported the OCSSD worker thread non-responsive for 29.2 seconds, and both affected nodes logged `CRS-1609`.

The node-local OCSSD traces contain different cohort descriptions during the split-brain decision: node 4 records a three-node cohort losing to another three-node cohort based on public network access, while node 1 records a one-node cohort losing to a three-node cohort. Preserve both views; the excerpts do not reconcile their map timing or membership state.

## Findings and limits

**Established by the logs:**

1. Database contention was present during the reported slowdown.
2. Nodes 1 and 4 experienced repeated NIC transmit timeout messages before the Dec 2 event.
3. GI recorded missed communication and heartbeat failures, followed by CSSD eviction/shutdown messages.
4. Nodes 1 and 4 restarted; their database instances started again afterward.
5. The later successful ping and clean interface counters were collected after recovery.

**Not established:**

- The logs do not identify the specific network component, host, or hardware that caused the transmit timeouts.
- The CPU-steal measurements do not prove that scheduling delay caused the NIC timeout or eviction.
- The AWR wait events do not prove that database contention caused the cluster communication failure.
- The voting-file-offline message does not establish that storage initiated the eviction.
- The post-recovery ping and interface counters do not establish the state of the network during the incident.

The defensible conclusion is that the service experienced both database contention and a cluster communication failure. The evidence strongly supports missed inter-node communication as the immediate reason CSSD removed nodes 1 and 4. The lower-level cause remains unresolved.
