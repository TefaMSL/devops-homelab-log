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
