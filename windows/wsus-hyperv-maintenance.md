# WSUS Cleanup & Hyper-V Maintenance Runbook

## WSUS Server Hygiene (Monthly)
```powershell
# Decline superseded/expired updates and clean obsolete content
Get-WsusServer | Invoke-WsusServerCleanup -CleanupObsoleteUpdates -CleanupUnneededContentFiles -CompressUpdates -DeclineExpiredUpdates -DeclineSupersededUpdates
```

## Hyper-V Live Migration & Cluster Checks
```powershell
Get-ClusterNode | Select-Object Name, State
Get-ClusterGroup | Where-Object GroupType -eq 'VirtualMachine' | Select-Object Name, OwnerNode, State
Test-Cluster -Node HV-NODE01,HV-NODE02 -Include "Inventory","Network","System Configuration"
```
