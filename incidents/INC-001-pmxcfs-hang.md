# INC-001: Cluster filesystem hang on one node froze the whole cluster's management

| | |
|---|---|
| **Date** | Hung 2026-10-27 ~16:02, detected and resolved 2026-10-29 |
| **Impact** | All three nodes showed `?` in the Proxmox GUI; no config changes possible. Running guests were unaffected. |
| **Duration** | ~2 days undetected, ~2 hours to resolve once investigated |
| **Severity** | Management plane down, data plane up |

## Symptoms

- Every node and guest showed a grey `?` status in the GUI.
- All nodes still answered SSH.
- `systemctl status` reported `pve-cluster`, `pvestatd` and `pveproxy` as **active (running)**.
- Attempts to restart the Proxmox services hung.

## Investigation

The services claimed to be running, so the question became *what are they waiting on?*

**1. Find processes stuck in uninterruptible sleep (state `D`) and what they wait on:**

```bash
ps -eo pid,stat,wchan:32,cmd | awk '$2 ~ /D/'
cat /proc/<pid>/stack
dmesg -T | grep -i "hung task"
```

On NODE1 and NODE3, `pvestatd`, `pvedaemon`, `pveproxy` and the restart attempts were all in `D` state, waiting in `filename_create`. One `pvescheduler` process was in `request_wait_answer`, a FUSE wait, holding the directory lock everyone else was queued behind.

**2. Test the cluster filesystem directly on each node:**

```bash
timeout 5 ls /etc/pve; echo "rc=$?"
```

NODE2 returned `rc=124` (timeout). Its FUSE mount was not answering at all.

**3. Find when it stopped.** `pmxcfs` logs a "data verification" message every hour. On NODE2 the last one was **Oct 27 16:02:38**, two days before anyone noticed.

## Root cause

`pmxcfs` (the FUSE-backed, corosync-replicated filesystem behind `/etc/pve`) hung on NODE2 while its service still reported healthy.

- Reads on NODE1 and NODE3 are served locally, so they kept working.
- **Writes need cluster-wide consensus.** NODE2 never acknowledged, so every write on the healthy nodes blocked forever. Every Proxmox daemon writes status to `/etc/pve`, so they all froze.

The healthy nodes were not broken; they were hostages of NODE2.

**Contributing factor (suspected, not proven):** NODE2 was running May packages and kernel while NODE1 and NODE3 were on September releases. NODE2's corosync was also using ~566 MB RSS, unusually high for a 3-node cluster. The journal from the hang window was not persistent, so the exact trigger could not be confirmed.

## Resolution

1. Stopped `pve-cluster` on NODE2, killed `pmxcfs`, lazy-unmounted `/etc/pve`, restarted corosync.
2. NODE3 recovered immediately once NODE2 stopped blocking consensus. NODE1's `D` processes cleared shortly after; its services were restarted.
3. `pve-cluster` on NODE2 timed out on start, a sign of leftover state in the old FUSE mount. NODE2 was rebooted; with 2 of 3 nodes the cluster kept quorum throughout.

## Lessons

- **"active (running)" is not "healthy".** A service-level check would never have caught this; a functional check (`timeout 5 ls /etc/pve`) does.
- **In a consensus system, one bad member can freeze the healthy ones.** The symptom appeared everywhere; the fault was on one node.
- **Version drift across cluster members is a real risk**, not cosmetic.

## Action items

- [ ] Align package and kernel versions on all nodes; verify with `pveversion -v | grep -E 'pve-manager|pve-cluster|corosync|running kernel'`
- [ ] Make the systemd journal persistent so the next incident keeps its evidence
- [ ] Alert in Prometheus when `/etc/pve` stops responding or corosync memory diverges between nodes
