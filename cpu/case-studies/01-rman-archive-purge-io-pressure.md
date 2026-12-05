# Case Study: High Load Associated With Long-Running RMAN Purge Jobs

## Incident classification

**Runbook area:** CPU and load investigation  
**Observed pressure:** Storage I/O waits and blocked tasks  
**Not observed:** CPU saturation or swap pressure  
**Workload correlated with the pressure:** Long-running RMAN archive-purge `DELETE` commands

Load average was near the host’s 64-CPU count, but CPU utilization was low. The evidence points to a host with many tasks blocked on I/O, alongside sustained storage reads and Oracle I/O waits. The evidence strongly supports the RMAN purge workload as a contributor to the pressure. It does not establish why individual RMAN commands remained active for days or prove which physical device served each Oracle control-file read.

## Summary

On November 30, 2026, the host reported load averages around 59–60. Repeated `vmstat` samples showed dozens of blocked tasks, approximately 40% CPU I/O wait, roughly 57–60% CPU idle, and no swap activity. Process-state samples showed many Oracle processes in uninterruptible `D` state at `iomap_dio_rw`.

Storage measurements showed high utilization and sustained reads on the logical volume mounted for database data. LVM showed that volume was striped across eight member disks; the disk highlighted in the sample was one stripe member. A separate archive/FRA volume was substantially quieter in the same sample.

Oracle samples showed active sessions waiting on `control file sequential read`. RMAN status and the operating-system process list showed 25 long-running RMAN `DELETE` commands/processes. The Oracle user’s crontab contained the same three-hour archive-purge schedule twice. Process trees showed scheduled jobs starting a wrapper, the purge utility, and RMAN.

After the RMAN OS clients and associated database sessions were stopped, timed `iostat` samples showed I/O wait near zero and a large reduction in reads and utilization on the previously busy data volume.

## Host measurements

The host had **64 CPUs**. The load average samples were:

| UTC time | 1-minute load | 5-minute load | 15-minute load |
|---|---:|---:|---:|
| 02:10:20 | 59.94 | 58.19 | 56.91 |
| 02:39:22 | 59.28 | 59.95 | 59.26 |

Two formatted `vmstat` summaries from separate collections reported:

| Collection | Timed samples | Avg. blocked tasks (`b`) | Avg. I/O wait (`wa`) | Avg. idle (`id`) | Avg. user/system CPU (`us`/`sy`) | Avg. block input (`bi`) |
|---|---:|---:|---:|---:|---:|---:|
| A | 9 | 46.3 | 42.9% | 56.6% | 0.1% / 0.4% | 161.0 MiB/s |
| B | 9 | 59.8 | 39.6% | 59.6% | 0.1% / 0.9% | 162.4 MiB/s |

These summaries exclude the first `vmstat` row, which represents averages since boot. Linux `vmstat` reports `bi` in blocks per second; the displayed MiB/s figures are the conversion used for these summaries. Swap-in and swap-out remained zero.

This is the key load interpretation: the high load was accompanied by many blocked tasks, not a large CPU run queue. The host still had substantial idle CPU while reporting high I/O wait.

## Process-state evidence

A process-state snapshot showed dozens of Oracle processes in `D` state. Their wait channel was:

```text
iomap_dio_rw
```

This is consistent with processes waiting in the direct-I/O path. It is not, on its own, proof of a faulty disk or storage array.

The RMAN client processes themselves were shown in `S` state in the process list. Some Oracle channel processes beneath RMAN were in `D` state. Those states describe different processes in the job tree and should not be conflated.

## Storage mapping and device evidence

The storage mapping established the relationship between the logical and physical devices:

- `dm-11` was the LVM logical volume mounted at `/u01`.
- LVM reported the volume as striped across eight member disks, with a 4 MiB stripe size.
- The disk singled out in the device sample was one member of that stripe.
- `dm-10` mapped to the separate archive/FRA volume.

In the pre-intervention `iostat` timed samples:

| Device | Observed utilization | Read rate | Average queue | Average wait |
|---|---:|---:|---:|---:|
| `dm-11` data logical volume | Near 100% | About 151–155 MB/s | About 55–60 | About 13–14 ms |
| One member disk | Near 100% | About 55 MB/s | About 54–60 | About 15–17 ms |
| `dm-10` archive/FRA logical volume | About 20% | About 12 MB/s | Much lower | Much lower |

The member-disk rate is not the total rate for the striped logical volume. The device statistics identify busy storage in the same period, but do not by themselves prove which files or Oracle operations generated every I/O request.

## Oracle and RMAN evidence

### Active Oracle sessions and waits

One session sample showed **66 active sessions** waiting on `control file sequential read` in the `System I/O` wait class. Other snapshots showed a changing mix of control-file reads and `enq: CF - contention` waits. This is expected to vary between samples; an instantaneous session snapshot is not a fixed workload profile.

An earlier query filtered for `wait_class = 'User I/O'` and returned no rows. That did not establish that Oracle had no I/O waits: the later samples classified the observed control-file event as `System I/O`. When investigating, inspect the event and wait class actually reported by the target instance instead of treating an empty narrowly filtered query as proof that no relevant waits exist.

### Cumulative Oracle control-file I/O counters

`V$IOSTAT_FILE` reported large cumulative counters for `Control File`. Two timed comparisons showed continued growth:

| Start sample (UTC) | End sample (UTC) | Read-MB increase | Read-request increase | Elapsed | Approx. rate |
|---|---|---:|---:|---:|---:|
| 09:56:39.362603 | 09:58:32.216058 | 18,232 MB | 562,008 | 112.85 sec | 161.6 MB/s; 4,981 requests/sec |
| 10:03:08.047907 | 10:03:56.097844 | 7,758 MB | 239,187 | 48.05 sec | 161.5 MB/s; 4,979 requests/sec |

These values were calculated by subtracting the earlier cumulative counter from the later counter and dividing by the sample interval. They are aggregate Oracle control-file statistics. They do **not** identify a particular control-file copy or physical device.

A separate event-counter comparison reported 66 sessions on `control file sequential read` at both samples:

| Sample (UTC) | Sessions | Total waits | Total wait seconds |
|---|---:|---:|---:|
| 10:16:44.352277 | 66 | 4,896,707,411 | 39,656,786.69 |
| 10:18:05.285978 | 66 | 4,897,106,963 | 39,661,525.52 |

Across approximately 80.93 seconds, the counters increased by **399,552 waits** and **4,738.83 accumulated wait-seconds**. That is about 4,937 waits per second and an average of about 11.9 ms per wait across the interval. The accumulated wait time is summed across sessions, so it can increase faster than wall-clock time. These counters describe aggregate event activity; they do not mean every session waited continuously for the full interval.

### OS process to Oracle session correlation

Three sampled RMAN channel processes were measured with `pidstat -d`:

- Each read at roughly 2.6–3.2 MB/s in the five-second sample.
- No writes were reported for those processes.
- The sampled channel process IDs were mapped through Oracle process/session views to Oracle sessions.
- Those sessions were observed on `control file sequential read`.

This tied the sampled OS processes to Oracle sessions and RMAN activity. The three channel rates are only a sample; they do not account for all host I/O.

A check of RMAN output for two coordinator sessions found that the latest output record ID did not change between samples about four minutes apart. This was suggestive of no new RMAN output during that short interval, but does not by itself prove the RMAN work was hung.

## Long-running purge jobs and scheduling evidence

The OS process list contained **25 RMAN client processes**. Their start times ranged from November 11 to November 30, with elapsed times from about 7 hours to 18 days at the time of collection. They were in sleep (`S`) state, not consuming a full CPU core.

The Oracle user’s crontab contained the same entry twice, both scheduled every three hours. The command invoked an archive-purge wrapper. The wrapper sourced the Oracle environment and launched an installed purge utility with a `purge_archivelog` operation, which then launched RMAN.

Process ancestry samples showed the job chain:

```text
cron
└── shell
    └── archive-purge wrapper
        └── purge utility
            └── RMAN client
                └── Oracle channel processes
```

The duplicate schedule is direct evidence of duplicate configuration. The long-lived RMAN process list is direct evidence of multiple concurrent or outstanding clients. Together they make overlapping purge runs a plausible explanation for accumulation. The evidence does not prove the duplicate crontab line was the only cause, nor why earlier RMAN commands had not exited.

## Investigation sequence and commands

The following commands/views were used to build the evidence chain. Replace identifiers with approved, anonymized values before publishing any raw output.

| Check | Evidence source | What it established |
|---|---|---|
| Host time, load, CPU count | `date -u`, `uptime`, `nproc` | Anchored samples in time and compared load with 64 CPUs. |
| CPU, blocked tasks, memory, swap, block input | `vmstat -t 1 5` and repeated formatted samples | Showed high blocked-task counts and I/O wait, low CPU use, and no swap traffic. |
| D-state tasks and wait channels | `ps -eo state,pid,ppid,comm,wchan:32` | Found Oracle tasks in `D` state at `iomap_dio_rw`. |
| Per-process reads for selected channels | `pidstat -d -p <channel-pids> 1 5` | Measured read rates for three RMAN channel processes. |
| Device utilization and queueing | `iostat -t -xz 1 3` | Identified the busy logical device and member disk in timed intervals. |
| Device-to-volume mapping | `lsblk`, `dmsetup ls --tree`, `lvs --segments` | Mapped the device-mapper volume to its mount and showed the eight-way stripe. |
| RMAN client count and age | `ps -C rman -o user,pid,ppid,stat,lstart,etime,comm` | Found 25 clients and their start times/elapsed durations. |
| Job ancestry and schedule | `ps` parent/child checks, `crontab -l -u oracle` | Connected cron launches to the purge wrapper and RMAN; found the duplicate schedule line. |
| Oracle process/session mapping | `GV$PROCESS`, `GV$SESSION`, `GV$INSTANCE` | Mapped sampled OS process IDs to sessions, events, and wait classes. |
| RMAN command history/status | `V$RMAN_STATUS`, `V$RMAN_OUTPUT` | Found long-running `DELETE` command records and checked output-record movement. |
| Oracle file I/O counters | `V$IOSTAT_FILE` | Measured control-file read-counter changes over timed intervals. |
| Control-file names | `V$CONTROLFILE` | Identifies configured control-file names; pair these with filesystem/device mapping before attributing them to a device. |

## Before-and-after observation

After the RMAN OS clients and associated database sessions were stopped, a later timestamped `iostat` sample showed a substantial reduction:

| Measurement | Before | After |
|---|---:|---:|
| CPU I/O wait | About 32–48% in repeated `vmstat` intervals | About 0.02–0.14% |
| CPU idle | About 51–67% | About 99.5–99.7% |
| `dm-11` utilization | Near 100% | Fell through about 21.6%, 18.6%, 10.3%, to 1.4% |
| `dm-11` reads | About 151–155 MB/s | Fell from a few MB/s to about 0.24 MB/s |
| Member-disk utilization | Near 100% | Fell through about 9.2%, 11.3%, 6.3%, to 0.9% |

The first row printed by `iostat` is a since-boot average. For the post-intervention comparison, use the subsequent timestamped interval rows rather than that first since-boot row.

This change after stopping the workload is strong before-and-after evidence that the RMAN activity contributed materially to the host’s storage pressure. Because both the OS RMAN clients and associated database sessions were stopped, the measurement isolates the combined workload removal, not the effect of only one action.

## Conclusion

This incident belongs in the CPU/load chapter because the initial symptom was a high load alarm and the investigation classified the load. The observed pressure was primarily **I/O wait and blocked Oracle work**, not CPU saturation.

The strongest evidence chain is:

1. Load near 60 on a 64-CPU host.
2. Repeated `vmstat` samples with many blocked tasks, roughly 40% I/O wait, and substantial idle CPU.
3. Dozens of Oracle processes in `D` state at `iomap_dio_rw`.
4. High utilization and sustained reads on the data logical volume and one member of its stripe.
5. Active Oracle sessions and increasing cumulative counters for control-file reads.
6. 25 long-lived RMAN `DELETE` clients, duplicate purge schedule entries, and process ancestry connecting cron to RMAN.
7. A large drop in I/O wait and device activity after the RMAN clients and related sessions were stopped.

The investigation established the workload correlation and the improvement after it stopped. It did not establish why the RMAN commands remained active for days, prove that the duplicate schedule was the sole cause, or tie every control-file read to the busy logical volume or a specific physical device.
