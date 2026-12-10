# Terraform State, Drift Detection & Lock Recovery Runbook

## Drift Detection Without Applying Changes
```bash
terraform init -upgrade
terraform plan -refresh-only
terraform plan -detailed-exitcode
```

## Safe State Inspection & Refactoring
```bash
terraform state list
terraform state show <resource_address>
terraform state mv <old_address> <new_address>
```

## Stale Lock Recovery (Only After Confirming No Active Run)
```bash
terraform force-unlock <LOCK_ID>
```
