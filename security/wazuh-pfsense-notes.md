# Wazuh SIEM & Firewall Security Notes

## Wazuh Manager Rule Testing
```bash
sudo /var/ossec/bin/wazuh-logtest -t
sudo /var/ossec/bin/agent_control -l
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard
```

## Quick Audit Checks
- Verify syslog forwarding over TCP/UDP 514 from edge firewalls and core switches.
- Review high-severity alerts (`level >= 10`) daily and tune noisy rules with `<local_rules.xml>`.
- Confirm immutable Veeam / off-site backup jobs completed with zero warnings.
