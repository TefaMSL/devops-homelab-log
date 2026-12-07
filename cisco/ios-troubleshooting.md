# Cisco IOS / IOS-XE Quick Troubleshooting Runbook

## Routing & Adjacencies
```ios
show ip ospf neighbor
show ip ospf interface brief
show ip bgp summary
show ip route summary
```

## Switching, VLANs & Trunking
```ios
show vlan brief
show interfaces trunk
show spanning-tree summary
show mac address-table dynamic
```

## Interface Health & Errors
```ios
show ip interface brief
show interfaces counters errors
show interfaces status err-disabled
```

## Security, SSH & Logging
```ios
show ip ssh
show logging | last 50
show ntp status
show archive config differences nvram:startup-config system:running-config
```
