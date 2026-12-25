# Enterprise VLAN Trunking, DHCP Relay & Rogue DHCP Triage Runbook

Production troubleshooting notes for isolating missing IP leases (`169.254.x.x` APIPA), broken `ip helper-address` relays, 802.1Q trunk mismatches, and rogue DHCP servers across segmented enterprise VLANs.

> **Sanitized lab values:** Client VLAN `VLAN 20` (`192.0.2.0/24`, SVI `192.0.2.1`), DHCP Server `198.51.100.10`, Uplink Trunk `GigabitEthernet1/0/48`, Access Port `GigabitEthernet1/0/12`.

---

## 1. Verify Switch Access Port, VLAN & 802.1Q Trunk

```cisco
show vlan id 20
show interfaces GigabitEthernet1/0/12 switchport
show interfaces trunk
show spanning-tree interface GigabitEthernet1/0/12
```

**What to check first:**
- `VLAN 20` exists in the local switch VLAN database and is `active` (not `suspend`).
- `VLAN 20` is explicitly present in **Vlans allowed and active in management domain** and **in spanning tree forwarding state** on uplink `Gi1/0/48`.
- Access port has `spanning-tree portfast` enabled; otherwise clients often time out on initial DHCP Discover before STP finishes forwarding (30–50 s).

---

## 2. Verify L3 SVI & DHCP Relay (`ip helper-address`)

```cisco
show running-config interface Vlan20
show ip interface Vlan20 | include Helper|line protocol
show ip route 198.51.100.10
ping 198.51.100.10 source Vlan20
```

Expected SVI relay configuration on the L3 core switch/router:

```cisco
interface Vlan20
 ip address 192.0.2.1 255.255.255.0
 ip helper-address 198.51.100.10
 no shutdown
```

> **Note:** The L3 gateway rewrites the broadcast DHCP Discover into a unicast packet with `giaddr = 192.0.2.1` to UDP port `67`. Verify firewalls between the SVI and `198.51.100.10` allow **UDP 67/68** and that the DHCP server has a return route to `192.0.2.0/24`.

---

## 3. DHCP Snooping & Rogue DHCP Detection

```cisco
show ip dhcp snooping
show ip dhcp snooping binding
show ip dhcp snooping statistics
```

Verify that **only** the uplink toward the legitimate DHCP server is marked `trusted`:

```cisco
ip dhcp snooping
ip dhcp snooping vlan 20
no ip dhcp snooping information option
!
interface GigabitEthernet1/0/48
 ip dhcp snooping trust
```

> **Common pitfall:** Leaving `ip dhcp snooping information option` (Option 82) enabled on access switches without matching relay-information trust on the L3 gateway causes the router to silently drop relayed DHCP Discover packets (`giaddr 0.0.0.0` with Option 82 set).

---

## 4. Server-Side & Packet Capture Verification

**Windows Server DHCP quick checks (PowerShell):**

```powershell
Get-DhcpServerv4Scope -ScopeId 192.0.2.0 | Format-Table ScopeId, State, StartRange, EndRange
Get-DhcpServerv4ScopeStatistics -ScopeId 192.0.2.0
Get-DhcpServerv4Lease -ScopeId 192.0.2.0 | Where-Object { $_.AddressState -like "*Conflict*" -or $_.AddressState -like "*Bad*" }
```

**Linux / Firewall live DORA capture (`tcpdump`):**

```bash
sudo tcpdump -i any -nn -vvv '(udp port 67 or udp port 68)'
```

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| Client gets `169.254.x.x` only on new switch | VLAN missing on uplink trunk or STP blocking port | Add VLAN to `switchport trunk allowed vlan` and enable `spanning-tree portfast` |
| Discover reaches SVI, never hits DHCP server | Missing `ip helper-address`, firewall blocking UDP 67, or Option 82 drop | Verify `ip helper-address`, UDP 67/68 ACLs, and `no ip dhcp snooping information option` |
| Client receives wrong gateway/DNS subnet | Unplugged consumer router / rogue DHCP on access port | Enable `ip dhcp snooping` + `trust` on uplinks only; locate MAC via `show mac address-table` |
| Scope shows `0` free leases despite idle subnet | Shortened subnet / long lease time (8+ days) on Wi-Fi or guest VLAN | Shorten lease duration (e.g. `4–8h` for Wi-Fi) and clear stale `BAD_ADDRESS` conflicts |
