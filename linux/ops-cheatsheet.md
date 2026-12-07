# Linux Operations & Triage Cheat Sheet

## Systemd & Logs
```bash
systemctl --failed
systemctl status <service> --no-pager
journalctl -u <service> --since "1 hour ago" -p err..emerg
journalctl --disk-usage
sudo journalctl --vacuum-time=14d
```

## Network & Listening Sockets
```bash
ss -tulpn
ip -br addr
ip route show
sudo ufw status numbered
```

## Disk, Inodes & Memory
```bash
df -hT
df -ih
du -xh --max-depth=1 /var | sort -h
free -h
```
