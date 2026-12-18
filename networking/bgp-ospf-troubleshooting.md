# Cisco OSPF & BGP Neighbor Troubleshooting Checklist

## OSPF Stuck States Quick Diagnosis
- **INIT / DOWN:** Hello/Dead timer mismatch, Area ID mismatch, passive-interface enabled, or ACL blocking `224.0.0.5` (`proto 89`).
- **EXSTART / EXCHANGE:** Almost always an **MTU mismatch** between interfaces (`show ip ospf interface` → verify `ip mtu 1500` or `ip ospf mtu-ignore` temporarily).
- **2-WAY (Normal on DROTHERs):** Expected between non-DR/BDR routers on broadcast segments.

## BGP Peer Stuck in `Idle` or `Active`
```ios
show ip bgp summary
show ip bgp neighbors 198.51.100.2 | include BGP state|Last reset|hold time
debug ip bgp 198.51.100.2 events
```
- Verify TCP port `179` reachability, matching AS numbers, `update-source Loopback0`, and `ebgp-multihop` when peering via loopbacks.
