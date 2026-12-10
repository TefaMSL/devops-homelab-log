# SSH Key Management & OpenSSH Hardening Guide

## Generate Modern ED25519 Keys
```bash
ssh-keygen -t ed25519 -a 100 -C "admin@corp.example.com"
ssh-copy-id -i ~/.ssh/id_ed25519.pub devops@192.0.2.21
```

## Verify Effective sshd Configuration
```bash
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|maxauthtries|x11forwarding|ciphers'
```
