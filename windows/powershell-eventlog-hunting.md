# Windows Event Log Threat-Hunting Cheat Sheet (PowerShell)

## High-Value Security & System Event IDs
- `4624` (Logon Type 10 = RDP, Type 3 = Network)
- `4625` (Failed Logon) · `4740` (Account Lockout)
- `4720` (User Created) · `4728`/`4732` (Privileged Group Added)
- `7045` (New Service Installed — System log) · `4104` (PowerShell Script Block)

## Fast `Get-WinEvent` Queries (Last 24 Hours)
```powershell
# Successful RDP Logons (Event 4624, LogonType 10)
Get-WinEvent -FilterHashtable @{ LogName='Security'; Id=4624; StartTime=(Get-Date).AddDays(-1) } |
    Where-Object { $_.Properties[8].Value -eq 10 } |
    Select-Object TimeCreated, @{N='User';E={$_.Properties[5].Value}}, @{N='SourceIP';E={$_.Properties[18].Value}}

# Newly Installed Windows Services (Event 7045)
Get-WinEvent -FilterHashtable @{ LogName='System'; Id=7045; StartTime=(Get-Date).AddDays(-3) } |
    Select-Object TimeCreated, @{N='Service';E={$_.Properties[0].Value}}, @{N='Path';E={$_.Properties[1].Value}}
```
