# AWS CLI Security & Posture Quick Audit Runbook

## Identity & IAM Hygiene
```bash
aws sts get-caller-identity
aws iam list-users --query 'Users[*].[UserName,PasswordLastUsed]' --output table
aws iam get-account-summary --query 'SummaryMap.{MFAUsers:AccountMFAEnabled,AccessKeys:AccountAccessKeysPresent}'
```

## Network & S3 Exposure Checks
```bash
# Find Security Groups allowing 0.0.0.0/0 on SSH (22) or RDP (3389)
aws ec2 describe-security-groups \
  --filters Name=ip-permission.cidr,Values='0.0.0.0/0' \
  --query 'SecurityGroups[*].[GroupId,GroupName,IpPermissions[?FromPort==`22`||FromPort==`3389`]]' --output json

# Verify S3 account-level Block Public Access
aws s3control get-public-access-block --account-id 000000000000
```
