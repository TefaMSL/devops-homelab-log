# Wireshark & tcpdump Practical Troubleshooting Filters

## Wireshark Display Filters
```text
# TCP retransmissions & connection resets
tcp.analysis.retransmission || tcp.flags.reset == 1

# DNS queries and errors (NXDOMAIN / SERVFAIL)
dns.flags.rcode != 0

# TLS Server Name Indication (SNI) & handshake issues
tls.handshake.extensions_server_name || tls.alert_message

# OSPF & BGP control plane
ospf || bgp
```

## `tcpdump` Capture Filters
```bash
sudo tcpdump -nn -i eth0 'host 192.0.2.10 and (port 443 or port 53)'
sudo tcpdump -nn -i any 'proto 89'          # OSPF traffic
sudo tcpdump -nn -i any 'tcp port 179'      # BGP traffic
```
