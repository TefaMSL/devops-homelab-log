# Proxmox VE ZFS Storage, Quorum & Backup Triage Runbook

Production troubleshooting notes for Proxmox VE ZFS pools, ARC memory pressure, locked VM states, Corosync cluster quorum, and Proxmox Backup Server (PBS) jobs.

> **Sanitized lab values:** Node1 `192.0.2.21`, Node2 `192.0.2.22`, PBS Server `192.0.2.30`, Datastore `homelab-pbs`, VMID `104`.

---

## 1. ZFS Pool Health, Scrub & ARC Memory Cap

```bash
# Check pool health, degraded vdevs, and scrub status
zpool status -x
zpool list -v
zfs list -o name,used,avail,refer,compressratio

# Inspect ZFS ARC memory consumption (frequent cause of host OOM on 16-32 GB nodes)
arc_summary | grep -E "ARC size|Target size|Max size"
cat /sys/module/zfs/parameters/zfs_arc_max
```

**Cap ZFS ARC safely (example: 4 GiB cap on a 32 GiB node):**

```bash
echo "options zfs zfs_arc_max=4294967296" > /etc/modprobe.d/zfs.conf
update-initramfs -u -k all
```

---

## 2. Clear Stuck / Locked VM After Failed Backup or Migration

```bash
# Inspect current VM status and active lock
qm status 104 --verbose
qm config 104 | grep lock

# Verify no vzdump/backup process is still writing before unlocking
ps aux | grep -E "vzdump|qemu-server.*104"

# Safely remove stale lock and verify guest agent responds
qm unlock 104
qm guest cmd 104 ping
```

---

## 3. Corosync Cluster Quorum & Storage Lock Checks

```bash
# Check cluster membership, expected votes, and ring status
pvecm status
corosync-cfgtool -s

# Inspect cluster filesystem (pmxcfs) errors
journalctl -u corosync -u pve-cluster -n 50 --no-pager
```

> **Warning:** Only use `pvecm expected 1` temporarily during single-node emergency recovery when the peer node is confirmed powered off to avoid split-brain config corruption.

---

## 4. Proxmox Backup Server (PBS) & `vzdump` Verification

```bash
# Verify PBS storage reachability and certificate fingerprint
pvesm status
proxmox-backup-client list --repository backup@pbs@192.0.2.30:homelab-pbs

# Trigger a quick snapshot backup of a single VM with zstd compression
vzdump 104 --storage homelab-pbs --mode snapshot --compress zstd --notes-template "{{guestname}}"
```

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| `TASK ERROR: VM is locked (backup)` | Previous `vzdump` crashed or PBS timed out | Confirm `vzdump` exited, then run `qm unlock <vmid>` |
| Host RAM near 98% with low VM usage | Uncapped ZFS ARC cache | Set `zfs_arc_max` in `/etc/modprobe.d/zfs.conf` and rebuild initramfs |
| `got no quorum` on UI/CLI edits | Corosync ring drop or 2-node tie without QDevice | Restore Corosync link or deploy a lightweight Corosync QDevice (`corosync-qnetd`) |
| Slow snapshot backups on thin ZFS | Pool > 80% full or missing `discard=on` / `fstrim` | Enable `discard=on` on VM disks and run `fstrim -av` inside Linux guests |
