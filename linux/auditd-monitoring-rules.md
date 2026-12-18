# Linux `auditd` Security Monitoring & `ausearch` Cheat Sheet

## Key Audit Rules (`/etc/audit/rules.d/99-secops.rules`)
```text
-w /etc/passwd -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/sudoers -p wa -k privilege
-w /etc/ssh/sshd_config -p wa -k sshd_cfg
-a always,exit -F arch=b64 -S execve -F euid=0 -F auid>=1000 -F auid!=unset -k root_cmds
```

## Fast Investigation with `ausearch` & `aureport`
```bash
sudo augenrules --load
sudo ausearch -k identity -ts today -i
sudo ausearch -k root_cmds -ts recent -i
sudo aureport --auth --failed --summary
```
