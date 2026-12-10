# pfSense Firewall, Suricata IDS/IPS & VPN Runbook

## Packet Filter & State Table Checks (SSH / Shell)
```bash
pfctl -si                   # packet filter statistics & drops
pfctl -ss | head -n 40      # active state table entries
pfctl -sr | grep -i block   # inspect block rules
pftop                       # real-time connection monitor
```

## Suricata IDS/IPS Triage
```bash
tail -f /var/log/suricata/suricata_*/alerts.log
tail -f /var/log/suricata/suricata_*/eve.json | jq 'select(.event_type=="alert")'
```

## OpenVPN & Gateway Health
- Verify gateway monitoring (`System → Routing → Gateways`) packet loss < 1% and latency within SLA.
- Rotate OpenVPN TLS auth keys annually and enforce certificate + MFA for remote admin access.
