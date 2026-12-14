# Cloudflare Zero Trust Tunnel & DNS Diagnostics Runbook

## `cloudflared` Tunnel Health
```bash
cloudflared tunnel list
cloudflared tunnel info homelab-zero-trust
systemctl status cloudflared --no-pager
journalctl -u cloudflared --since "30 min ago" -n 50
```

## DNS, DNSSEC, SPF & DMARC Verification
```bash
dig +short A lab.example.com @1.1.1.1
dig +dnssec lab.example.com
dig +short TXT example.com | grep -i spf
dig +short TXT _dmarc.example.com
```
