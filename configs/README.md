# Configuration files

Sanitized configuration and custom rules from the lab, transcribed from the project report.
IP addresses, keys, tokens and usernames are replaced with placeholders (`WAZUH_IP`, `YOUR_VIRUSTOTAL_API_KEY`, `USER`...).

| Folder | Where it goes |
|---|---|
| `wazuh-manager/rules/` | `/var/ossec/etc/rules/` on the Wazuh manager |
| `wazuh-manager/ossec-integrations.conf` | inside `<ossec_config>` in `/var/ossec/etc/ossec.conf` on the manager |
| `wazuh-agent-linux/` | agent `ossec.conf` on the Ubuntu web server |
| `wazuh-agent-windows/` | agent `ossec.conf` on the Windows 11 endpoint |
| `nginx/` | Nginx site and ModSecurity settings on the web server |
| `shuffle/` | Shuffle workflow actions (Telegram, email, TheHive) |

Rules 100095 (Windows logon brute force), 100105/100106 (WAF noise suppression), 100200-100202 (UFW and port-scan detection) and 100302/100306 (sudoers changes) are described in the [full report](../docs/Internship_Report_RA_Socheatey.pdf).
