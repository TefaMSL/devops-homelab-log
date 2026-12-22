# Active Directory DNS & Split-Horizon Triage Runbook

Production cheat sheet for troubleshooting AD-integrated DNS replication, missing DC SRV records, stale scavenging records, and split-horizon resolution on Windows Server.

> **Sanitized lab values:** Internal AD domain `corp.example.com`, DC1 `192.0.2.10`, DC2 `192.0.2.11`, Upstream DNS `198.51.100.53`.

---

## 1. Quick Health & DC SRV Record Verification

```powershell
# Run full DNS diagnostic suite against local DC
dcdiag /test:dns /v /e

# Verify core AD Kerberos and LDAP SRV records resolve
Resolve-DnsName -Name "_ldap._tcp.dc._msdcs.corp.example.com" -Type SRV -Server 192.0.2.10
Resolve-DnsName -Name "_kerberos._tcp.corp.example.com" -Type SRV -Server 192.0.2.10

# Force re-registration of DC SRV records if missing
nltest /dsregdns
ipconfig /registerdns
```

---

## 2. Zone, Replication & Forwarder Inspection

```powershell
# List all zones, replication scope, and dynamic update policy
Get-DnsServerZone | Select-Object ZoneName, ZoneType, ReplicationScope, DynamicUpdate | Format-Table -AutoSize

# Inspect conditional forwarders and global forwarders
Get-DnsServerForwarder
Get-DnsServerZone | Where-Object { $_.ZoneType -eq "Forwarder" } | Format-Table ZoneName, MasterServers

# Check AD-integrated DNS partition replication health
repadmin /replsummary
repadmin /showrepl * /csv | ConvertFrom-Csv | Where-Object { $_."Number of Failures" -gt 0 }
```

**Security baseline:**
- AD-integrated zones should enforce `DynamicUpdate = Secure` (never `NonsecureAndSecure`).
- Disable open recursion on internet-facing DNS interfaces; restrict zone transfers (`SecureSecondaries = TransferToZoneNameServer`).

---

## 3. Stale Records & DNS Scavenging Audit

Stale A/PTR records cause intermittent RDP/WinRM failures and false-positive security scans.

```powershell
# Check server-level scavenging state (should be enabled on ONE primary DC only)
Get-DnsServerScavenging

# Inspect zone aging intervals (typical: NoRefresh 7d, Refresh 7d)
Get-DnsServerZoneAging -Name "corp.example.com"

# Find records with timestamps older than 30 days (read-only audit)
Get-DnsServerResourceRecord -ZoneName "corp.example.com" -RRType A |
  Where-Object { $_.Timestamp -and $_.Timestamp -lt (Get-Date).AddDays(-30) } |
  Select-Object HostName, Timestamp, @{N='IP';E={$_.RecordData.IPv4Address}}
```

---

## 4. Split-Horizon & Cache Triage

| Symptom | Check | Fix |
| :--- | :--- | :--- |
| Internal users hit public IP for `app.example.com` | `Resolve-DnsName app.example.com -Server 192.0.2.10` | Add internal pinpoint zone `app.example.com` with internal A record (avoids shadowing entire `example.com` apex) |
| Stale external record cached after DNS cutover | `Get-DnsServerCache` / `Show-DnsServerCache` | `Clear-DnsServerCache -Force` on DCs and `ipconfig /flushdns` on clients |
| Clients resolving public DNS instead of AD | `Get-DnsClientServerAddress -AddressFamily IPv4` | Remove public DNS (`1.1.1.1`/`8.8.8.8`) from NIC/DHCP; point clients **only** to internal DCs |
| Zone transfers or queries failing over TCP | `Test-NetConnection 192.0.2.10 -Port 53` | Allow both **UDP 53** and **TCP 53** between subnets and DCs |
