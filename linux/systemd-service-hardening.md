# Systemd Service Sandboxing & Security Exposure Audit

## Audit Existing Service Exposure Score (0–10)
```bash
systemd-analyze security
systemd-analyze security ssh.service
```

## Hardened Drop-In Template (`/etc/systemd/system/<svc>.service.d/hardening.conf`)
```ini
[Service]
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ProtectKernelTunables=true
ProtectControlGroups=true
RestrictRealtime=true
LockPersonality=true
```

```bash
sudo systemctl daemon-reload && sudo systemctl restart <svc>
```
