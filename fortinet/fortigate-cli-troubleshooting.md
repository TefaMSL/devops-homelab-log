# FortiGate CLI Diagnostics & IPsec VPN Runbook

## Packet Capture & Flow Debugging
```text
# Live packet sniffer on any interface (verbose level 4 shows interface names)
diagnose sniffer packet any 'host 192.0.2.10 and port 443' 4 0 l

# Trace why traffic is dropped or matched by a policy
diagnose debug reset
diagnose debug flow filter addr 192.0.2.10
diagnose debug flow show function-name enable
diagnose debug flow trace start 20
diagnose debug enable
```

## IPsec Site-to-Site VPN Verification
```text
diagnose vpn ike gateway list
diagnose vpn tunnel list
get vpn ipsec tunnel summary
diagnose debug application ike -1
```

## System Health & HA Cluster Sync
```text
get system status
get system performance status
get system ha status
diagnose sys ha checksum cluster
```
