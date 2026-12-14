# DevOps & Infrastructure Engineering Runbooks (TIL Log)

A living knowledge base of daily operational notes, troubleshooting cheat sheets, and production-tested commands across **Cisco Networking, Linux, Docker, Windows/AD, and Security (Wazuh/pfSense/FortiGate)**.

## Runbooks

| Category | Runbook | Focus |
| :--- | :--- | :--- |
| Networking | [`cisco/ios-troubleshooting.md`](./cisco/ios-troubleshooting.md) | OSPF, BGP, VLAN, interface errors, SSH & logging verification |
| Linux | [`linux/ops-cheatsheet.md`](./linux/ops-cheatsheet.md) | `systemd`, `journalctl`, `ss`, disk/inode triage, UFW |
| Containers | [`docker/containers-cheatsheet.md`](./docker/containers-cheatsheet.md) | Docker Compose lifecycle, log inspection, disk cleanup |
| Kubernetes / Helm | [`kubernetes/k8s-helm-troubleshooting.md`](./kubernetes/k8s-helm-troubleshooting.md) | Node health, CrashLoopBackOff, CoreDNS, NetworkPolicy & Helm rollback |
| Windows / AD | [`windows/ad-gpo-troubleshooting.md`](./windows/ad-gpo-troubleshooting.md) | `dcdiag`, `repadmin`, `gpresult`, BitLocker & WinRM verification |
| Firewalls (FortiGate) | [`fortinet/fortigate-cli-troubleshooting.md`](./fortinet/fortigate-cli-troubleshooting.md) | Packet sniffer, debug flow, IPsec VPN & HA cluster checks |
| Kubernetes & Helm | [`kubernetes/kubectl-helm-triage.md`](./kubernetes/kubectl-helm-triage.md) | Pod crash triage, events, NetworkPolicy & Helm rollback |
| Terraform (IaC) | [`terraform/state-and-drift-runbook.md`](./terraform/state-and-drift-runbook.md) | Drift detection (`-refresh-only`), state moves & lock recovery |
| Ansible | [`ansible/ansible-troubleshooting.md`](./ansible/ansible-troubleshooting.md) | Ad-hoc ping/WinRM checks, `--check --diff` & Vault hygiene |
| Cloud (AWS) | [`aws/aws-cli-security-checks.md`](./aws/aws-cli-security-checks.md) | IAM MFA checks, open SSH/RDP Security Groups & S3 public access |
| Cloud (Azure) | [`azure/az-cli-ops-cheatsheet.md`](./azure/az-cli-ops-cheatsheet.md) | Effective NSG rules, Key Vault purge protection & Storage HTTPS |
| Edge (Cloudflare) | [`cloudflare/cloudflare-tunnel-dns-runbook.md`](./cloudflare/cloudflare-tunnel-dns-runbook.md) | `cloudflared` tunnel health, DNSSEC, SPF & DMARC checks |
| Git / GitOps | [`git/git-ops-cheatsheet.md`](./git/git-ops-cheatsheet.md) | Safe rebase, reflog recovery & SSH commit signing |
| Virtualization | [`virtualization/hyperv-esxi-proxmox-cheatsheet.md`](./virtualization/hyperv-esxi-proxmox-cheatsheet.md) | Hyper-V, VMware ESXi & Proxmox VE cluster/snapshot CLI |
| Backup & DR | [`veeam/immutable-dr-checklist.md`](./veeam/immutable-dr-checklist.md) | Veeam 3-2-1-1-0 & Linux Hardened Repository immutability checks |
| Security / SOC | [`security/wazuh-pfsense-notes.md`](./security/wazuh-pfsense-notes.md) | `wazuh-logtest`, agent health, Suricata & firewall checks |

## Daily Workflow (30 Seconds)

Add a short note whenever you solve an issue, test a lab command, or document a fix:

```bash
git pull
# add or update a markdown runbook
git add -A && git commit -m "notes(linux): add journalctl disk vacuum command" && git push
```

## License

[MIT](./LICENSE)

