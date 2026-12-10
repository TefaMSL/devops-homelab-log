# Virtualization Operations Cheat Sheet (Hyper-V · ESXi · Proxmox)

## Hyper-V (PowerShell)
```powershell
Get-VM | Select-Object Name, State, Uptime, CPUUsage, @{N='MemGB';E={[math]::Round($_.MemoryAssigned/1GB,1)}}
Get-VMSnapshot -VMName * | Select-Object VMName, Name, CreationTime
Get-VMReplication | Select-Object VMName, State, Health, LastReplicationTime
```

## VMware ESXi (SSH)
```bash
vim-cmd vmsvc/getallvms
esxcli vm process list
esxcli storage filesystem list
esxcli network nic list
```

## Proxmox VE (CLI)
```bash
qm list
pct list
pvesm status
pvecm status
qm snapshot 101 pre-upgrade --description "Before OS patch"
```
