# Azure CLI Operations & Network Triage Cheat Sheet

## Subscription & Resource Inventory
```bash
az account show --output table
az vm list -d --output table
az network vnet list --output table
```

## NSG Effective Rules & Security Checks
```bash
az network nic list-effective-nsg --resource-group rg-devops-homelab --name homelab-nic
az keyvault list --query '[].{Name:name,PurgeProtection:properties.enablePurgeProtection,SoftDelete:properties.enableSoftDelete}' -o table
az storage account list --query '[].{Name:name,HttpsOnly:enableHttpsTrafficOnly,PublicBlob:allowBlobPublicAccess}' -o table
```
