# Ansible Operations, Vault & Troubleshooting Runbook

## Connectivity & Inventory Verification
```bash
ansible-inventory -i inventory/hosts.ini --graph
ansible linux_servers -i inventory/hosts.ini -m ping
ansible windows_ad -i inventory/hosts.ini -m ansible.windows.win_ping
```

## Safe Dry-Run, Diff & Targeted Execution
```bash
ansible-playbook -i inventory/hosts.ini playbooks/site.yml --syntax-check
ansible-playbook -i inventory/hosts.ini playbooks/site.yml --check --diff --limit lab-docker-01
ansible-playbook -i inventory/hosts.ini playbooks/site.yml --tags "hardening" -vv
```

## Ansible Vault Secrets Hygiene
```bash
ansible-vault create group_vars/all/vault.yml
ansible-vault view group_vars/all/vault.yml
ansible-vault rekey group_vars/all/vault.yml
```
