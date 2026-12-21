# Cisco IOS / IOS-XE Site-to-Site IPsec (IKEv2) Triage Runbook

Quick-reference commands for diagnosing IKEv2 / IPsec site-to-site VPN tunnel drops, Phase 1/2 mismatches, and NAT-T issues on Cisco routers.

> **Sanitized lab values:** Local WAN `198.51.100.10`, Remote Peer `203.0.113.20`, Local LAN `192.0.2.0/24`, Remote LAN `198.51.100.128/25`.

---

## 1. Verify Tunnel State (Phase 1 & Phase 2)

```cisco
show crypto ikev2 sa detailed
show crypto ipsec sa peer 203.0.113.20
show crypto session detail
show crypto engine connections active
```

**What to check:**
- **IKEv2 SA:** `Status: READY` with active rekey timer.
- **IPsec SA:** `#pkts encaps` and `#pkts decaps` both incrementing.
  - Only `encaps` rising (zero `decaps`) → asymmetric routing, remote firewall blocking ESP (`IP proto 50`) / UDP `4500`, or remote ACL/NAT mismatch.
  - Zero `encaps` and zero `decaps` → interesting traffic ACL (crypto map) or static/BGP route over VTI (`Tunnel0`) is missing.

---

## 2. Check VTI Interface & Routing (Route-Based VPN)

```cisco
show interface Tunnel0
show ip route 198.51.100.128 255.255.255.128
show running-config interface Tunnel0
```

Verify MSS/MTU clamping to avoid black-holed HTTPS/RDP sessions over IPsec:

```cisco
interface Tunnel0
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source GigabitEthernet0/0/0
 tunnel mode ipsec ipv4
 tunnel destination 203.0.113.20
 tunnel protection ipsec profile IKEV2-PROF
```

---

## 3. Common Failure Patterns & Targeted Debugs

Use conditional debugs on production routers to avoid CPU spikes:

```cisco
debug crypto condition peer ipv4 203.0.113.20
debug crypto ikev2 error
debug crypto ipsec error
! Remember to disable immediately after capture:
undebug all
```

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| `NO_PROPOSAL_CHOSEN` | Phase 1 or Phase 2 encryption/integrity/DH group mismatch | Align AES-GCM-256 / SHA256 / DH Group 19 or 20 on both peers |
| `AUTHENTICATION_FAILED` | Pre-shared key typo or mismatched local/remote identity (`address` vs `fqdn`) | Verify `keyring` PSK and `identity` on both ends |
| `TS_UNACCEPTABLE` | Proxy ID / traffic selector subnet mismatch | Match ACL subnets exactly (or use `0.0.0.0/0` for VTI) |
| Tunnel up, SSH/HTTP hangs | Path MTU black hole (DF bit set, ICMP Fragmentation Needed blocked) | Set `ip mtu 1400` and `ip tcp adjust-mss 1360` on VTI |
| Drops every few minutes | Dead Peer Detection (DPD) mismatch or upstream NAT timeout | Enable `dpd 10 3 on-demand` and allow UDP `500` & `4500` |

---

## 4. Safe SA Reset (Non-Disruptive to Other Peers)

```cisco
clear crypto ikev2 sa 203.0.113.20
clear crypto sa peer 203.0.113.20
ping 198.51.100.129 source 192.0.2.1 repeat 5
```
