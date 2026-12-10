# Veeam Immutable Backup & Disaster Recovery Checklist

## 3-2-1-1-0 Verification
- **3** copies of critical data (production + local backup + off-site copy).
- **2** different storage media types.
- **1** off-site / air-gapped copy.
- **1** immutable copy (Linux Hardened Repository with XFS Fast Clone + `chattr +i`).
- **0** unverified backups (SureBackup / monthly restore drill with RTO < 2h).

## Linux Hardened Repository Quick Audit
```bash
lsattr /mnt/veeam-repo/backups/* | head -n 20
df -hT /mnt/veeam-repo
systemctl status sshd   # verify SSH remains disabled after initial setup
```
