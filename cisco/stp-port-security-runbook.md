# Cisco IOS Layer 2 Hardening: STP, BPDU Guard & DHCP Snooping

## Access Port Hardening Template
```ios
interface range GigabitEthernet1/0/1 - 24
 switchport mode access
 spanning-tree portfast
 spanning-tree bpduguard enable
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security mac-address sticky
```

## Uplink Root Guard & DHCP Snooping Trust
```ios
ip dhcp snooping
ip dhcp snooping vlan 10,20,30

interface GigabitEthernet1/0/48
 description Uplink-to-Core
 ip dhcp snooping trust
 spanning-tree guard root
```

## Verification Commands
```ios
show spanning-tree summary
show spanning-tree inconsistentports
show port-security
show ip dhcp snooping binding
```
