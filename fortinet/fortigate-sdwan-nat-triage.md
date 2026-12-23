# FortiGate SD-WAN SLA, VIP & Session NAT Triage Runbook

Quick CLI reference for diagnosing dual-ISP SD-WAN failover, inbound VIP/port-forwarding drops, and asymmetric NAT sessions on FortiOS.

> **Sanitized lab values:** WAN1 `198.51.100.10`, WAN2 `203.0.113.10`, Internal Server `192.0.2.50`, External Client `198.51.100.200`.

---

## 1. SD-WAN Health Checks & Member Failover

```fortios
diagnose sys sdwan health-check status
diagnose sys sdwan member
diagnose sys sdwan service
get router info routing-table all
```

**What to verify:**
- Each SLA probe (`ping` / `http` / `dns`) shows `state(alive)` with packet loss, latency, and jitter within threshold.
- If a link recovers but active sessions stay pinned to WAN2, check `snat-route-change` and session failback:

```fortios
show full-configuration system global | grep snat-route-change
```

---

## 2. Inbound VIP / Port Forwarding & Policy Lookup

Verify whether traffic hits the expected VIP and firewall policy before opening a packet capture:

```fortios
diagnose firewall iprope lookup 198.51.100.200 54321 198.51.100.10 443 6 wan1
diagnose debug reset
diagnose debug flow filter addr 198.51.100.200
diagnose debug flow filter port 443
diagnose debug flow show function-name enable
diagnose debug flow trace start 20
diagnose debug enable
! Stop immediately after capture:
diagnose debug disable
```

**Common VIP failure messages in `debug flow`:**
- `Denied by forward policy check (policy 0)` → Implicit deny; verify destination uses the VIP object (not raw internal IP) when Central SNAT is disabled.
- `reverse path check fail, drop` → Asymmetric routing (traffic enters `wan1` but default route points out `wan2`); verify equal-cost routes or SD-WAN member distances.

---

## 3. Session Table Inspection & Targeted Clear

Inspect active NAT translations and clear only the affected host/port (never clear all sessions in production):

```fortios
diagnose sys session filter dst 192.0.2.50
diagnose sys session filter dport 443
diagnose sys session list

# Clear only sessions matching the active filter after a policy or NAT change
diagnose sys session clear
diagnose sys session filter clear
```

---

## 4. Quick Checklist for Asymmetric Dual-WAN Issues

| Symptom | Check | Fix |
| :--- | :--- | :--- |
| VIP works on WAN1 only, fails on WAN2 | `get router info routing-table all` | Ensure both WAN members share equal administrative distance (`distance 10`) with different priorities or SD-WAN rules |
| SIP/VoIP audio drops after WAN failover | `diagnose sys session list` (`helper=sip`) | Disable SIP ALG (`config system settings; set default-voip-alg-mode kernel-helper-based`) and clear stale UDP 5060 sessions |
| Policy edits do not take effect for existing TCP flows | `diagnose sys session list` | Clear only the filtered sessions (`diagnose sys session clear`) so new packets re-evaluate the updated policy |
