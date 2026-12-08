# Windows Active Directory, GPO & Endpoint Troubleshooting Runbook

## Domain Controller & Replication Health
```powershell
dcdiag /v /c /d /e /s:dc01.corp.example.com
repadmin /replsummary
repadmin /showrepl * /csv
nltest /dsgetdc:corp.example.com
```

## Group Policy (GPO) Verification
```powershell
# Force computer and user policy refresh
gpupdate /force

# Generate an HTML RSoP report for the local machine
gpresult /h C:\Temp\gpresult.html /f

# Check recent Group Policy Operational errors (last 24 hours)
Get-WinEvent -FilterHashtable @{
    LogName   = 'Microsoft-Windows-GroupPolicy/Operational'
    Level     = 2
    StartTime = (Get-Date).AddDays(-1)
} -MaxEvents 20 | Format-Table TimeCreated, Id, Message -Wrap
```

## BitLocker & Recovery Key Verification
```powershell
manage-bde -status C:
manage-bde -protectors -get C:
Get-BitLockerVolume -MountPoint C: | Select-Object MountPoint, ProtectionStatus, EncryptionMethod, EncryptionPercentage
```

## WinRM & Remote Management Check
```powershell
Test-WSMan -ComputerName srv01.corp.example.com
winrm enumerate winrm/config/listener
```
