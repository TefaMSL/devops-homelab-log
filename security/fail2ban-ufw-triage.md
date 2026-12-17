# Fail2Ban & UFW Firewall Operations Triage Runbook

## Fail2Ban Status & IP Management
```bash
sudo fail2ban-client status
sudo fail2ban-client status sshd
sudo fail2ban-client set sshd banip 198.51.100.77
sudo fail2ban-client set sshd unbanip 198.51.100.77
sudo tail -n 50 /var/log/fail2ban.log
```

## UFW Rule Auditing & Emergency Block
```bash
sudo ufw status numbered
sudo ufw insert 1 deny from 198.51.100.77 comment 'IR block'
sudo ufw limit 22/tcp comment 'Rate-limited SSH'
sudo ufw delete <rule_number>
```
