# WireGuard VPN Operations & Troubleshooting Cheat Sheet

## Key Generation & Permissions
```bash
umask 077
wg genkey | tee private.key | wg pubkey > public.key
```

## Live Tunnel & Handshake Diagnostics
```bash
sudo wg show
sudo wg show wg0 latest-handshakes
sudo wg show wg0 transfer
ip route get 192.0.2.22
```

## Common Fixes
- Ensure UDP port `51820` is open on perimeter firewall and UFW.
- Set `PersistentKeepalive = 25` on peers behind NAT.
- Lower `MTU = 1420` (or `1380` over PPPoE) if large HTTPS transfers stall.
