# Linux LVM Storage Online Expansion Runbook

## 1. Verify New Disk / Partition Size
```bash
lsblk -f
sudo pvs && sudo vgs && sudo lvs
```

## 2. Grow Partition & Physical Volume
```bash
# Example: expand partition 3 on /dev/sda (requires cloud-guest-utils growpart)
sudo growpart /dev/sda 3
sudo pvresize /dev/sda3
```

## 3. Extend Logical Volume & Filesystem Online
```bash
# -r automatically resizes ext4 (resize2fs) or XFS (xfs_growfs)
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
df -hT /
```
