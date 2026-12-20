# Suricata IDS/IPS Rule Testing & Alert Tuning Runbook

## Validate Configuration & Refresh Rulesets
```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
sudo suricata-update
sudo systemctl reload suricata
```

## Filter High-Severity Alerts From `eve.json`
```bash
jq -r 'select(.event_type=="alert" and .alert.severity <= 2) | "\(.timestamp) [S\(.alert.severity)] \(.src_ip) -> \(.dest_ip):\(.dest_port) | \(.alert.signature)"' /var/log/suricata/eve.json | tail -n 30
```

## Suppress Noisy False Positives (`/etc/suricata/threshold.config`)
```text
# Suppress known authorized vulnerability scanner IP (RFC 5737 example)
suppress gen_id 1, sig_id 2010935, track by_src, ip 192.0.2.55
```
