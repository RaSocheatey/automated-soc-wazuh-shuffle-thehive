# Automated Security Monitoring & Incident Response (SIEM + SOAR) Lab

An open-source mini-SOC that **detected all 8 simulated attacks**, **blocked an SSH brute-force attacker 1 second after detection**, and **removed a malicious file about 7 seconds after it reached the endpoint**, with no manual action. It is built with Wazuh, Shuffle and TheHive in a six-VM Proxmox lab.

![Wazuh](https://img.shields.io/badge/SIEM-Wazuh%204.14.7-1f6feb) ![Shuffle](https://img.shields.io/badge/SOAR-Shuffle-orange) ![TheHive](https://img.shields.io/badge/Case%20Mgmt-TheHive%205.5.3-yellow) ![ModSecurity](https://img.shields.io/badge/WAF-ModSecurity%20%2B%20OWASP%20CRS-red) ![MITRE](https://img.shields.io/badge/MITRE-ATT%26CK-black)

[![Watch the demo](docs/images/demo-thumbnail.png)](https://rasocheatey.github.io/automated-soc-wazuh-shuffle-thehive/demo/demo.mp4)

**[Full report (PDF, 96 pages)](https://rasocheatey.github.io/automated-soc-wazuh-shuffle-thehive/docs/Internship_Report_RA_Socheatey.pdf)** · **[Defense slides (PDF)](https://rasocheatey.github.io/automated-soc-wazuh-shuffle-thehive/docs/Final_Defense_Slides.pdf)** · **[Demo video (2 min 25 s)](https://rasocheatey.github.io/automated-soc-wazuh-shuffle-thehive/demo/demo.mp4)** · **[Configs & custom rules](configs/)**

> Year-4 engineering internship project, Institute of Technology of Cambodia (ITC), carried out at LOLC (Cambodia) Plc., July to September 2026 (12 weeks). Individual project.

---

## The problem

Financial institutions depend on internet-facing web applications and employee laptops. Both are attacked constantly: SQL injection, XSS and brute force against the web app, and malicious downloads on the endpoint. Logs from the WAF, firewall, IDS and operating systems sit in separate places, so attacks are hard to correlate in time. Commercial SIEM/SOAR platforms solve this, but they cost too much for most small and medium-sized organizations.

## The solution

A complete detection-to-response pipeline built only from open-source tools and free services:

- **Detect:** Wazuh collects logs from 9 sources on a Linux web server and a Windows 11 endpoint. Custom rules mapped to MITRE ATT&CK turn repeated low-level events into one high-confidence alert.
- **Contain:** Wazuh active response blocks the attacker's IP and deletes malware confirmed by VirusTotal.
- **Notify:** Shuffle sends every high-severity alert to the analyst by Telegram and email.
- **Manage:** Shuffle creates the alert in TheHive, where the analyst promotes it to a case, adds observables and closes it.

## Architecture

![Logical architecture](docs/images/architecture-logical.png)

<details>
<summary><b>Physical lab layout (Proxmox VE 8, six VMs)</b></summary>

![Physical architecture](docs/images/architecture-physical.png)

| VM                 | Role                                                            | vCPU | RAM (GB) | Disk (GB) |
| ------------------ | --------------------------------------------------------------- | ---- | -------- | --------- |
| Wazuh server       | SIEM manager, indexer, dashboard                                | 4    | 8        | 100       |
| Ubuntu target      | Nginx + ModSecurity WAF, Juice Shop, Suricata, UFW, Wazuh agent | 4    | 8        | 60        |
| Windows 11 desktop | Endpoint: Wazuh agent, Sysmon, Defender, FIM                    | 4    | 4        | 80        |
| Shuffle            | SOAR orchestration                                              | 2    | 4        | 40        |
| TheHive            | Case management                                                 | 4    | 16       | 50        |
| Kali Linux         | Authorized attacker workstation                                 | 2    | 4        | 40        |

All VMs sit on an isolated lab subnet. The gateway provides NAT only for the VirusTotal API, Gmail SMTP and the Telegram Bot API.

</details>

## Tech stack

| Layer                   | Tools                                                                                              |
| ----------------------- | -------------------------------------------------------------------------------------------------- |
| SIEM / XDR              | Wazuh 4.14.7 (manager, indexer, dashboard, agents)                                                 |
| SOAR                    | Shuffle (Docker)                                                                                   |
| Case management         | TheHive 5.5.3 Community                                                                            |
| Web protection          | Nginx 1.24 reverse proxy, ModSecurity + OWASP CRS 3.3.5, OWASP Juice Shop (Docker)                 |
| Network                 | Suricata 7.0.3 (IDS), UFW                                                                          |
| Endpoint                | Sysmon v15 (SwiftOnSecurity config), Microsoft Defender logs, real-time FIM, Linux auditd who-data |
| Threat intel & alerting | VirusTotal API, Telegram Bot, Gmail SMTP                                                           |
| Lab                     | Proxmox VE 8, Ubuntu Server 24.04, Windows 11 Pro, Kali Linux                                      |

## Log sources

| Source                       | Host       | What it detects                                          |
| ---------------------------- | ---------- | -------------------------------------------------------- |
| ModSecurity audit log        | Ubuntu     | SQL injection and XSS blocked by the WAF                 |
| Nginx access log             | Ubuntu     | Web login brute force (HTTP 401)                         |
| Suricata `eve.json`          | Ubuntu     | Port scans, network reconnaissance                       |
| UFW log                      | Ubuntu     | Blocked connections, port scans                          |
| Auth log + FIM who-data      | Ubuntu     | SSH brute force, unauthorized changes to sensitive files |
| Windows Security (4624/4625) | Windows 11 | Failed logons, brute force                               |
| Sysmon                       | Windows 11 | Suspicious processes                                     |
| Microsoft Defender           | Windows 11 | Malware, disabled protection                             |
| FIM on Downloads folder      | Windows 11 | New files, checked against VirusTotal                    |

## Results: 8 attack scenarios, 8 detected

All attacks were launched from Kali Linux (or locally on the endpoint) inside the isolated lab.

| #   | Attack                           | How it was run                                                | Detection (Wazuh rule, level)                                                                          | MITRE ATT&CK | Response                                                                                                      |
| --- | -------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ------------ | ------------------------------------------------------------------------------------------------------------- |
| 1   | Web login brute force            | Repeated wrong passwords on Juice Shop login                  | 100103 (5) per failure → **100104 (10)** at 5 failures / 60 s from one IP                              | T1110        | Alert, Telegram, email                                                                                        |
| 2   | SQL injection                    | `' OR 1=1--` in the login email field                         | ModSecurity **HTTP 403** (CRS 942100) → 100100 (10) → **100102 (12)** at 3 blocks / 60 s               | T1190        | Blocked by WAF; TheHive case opened and closed as true positive                                               |
| 3   | Cross-site scripting             | `<script>alert(1)</script>` in the feedback form              | ModSecurity **HTTP 403** → **100101 (10)**                                                             | n/a          | Blocked by WAF, alert                                                                                         |
| 4   | Port scan                        | Nmap TCP connect scan, ports 1-1000                           | 100200 (3) UFW blocks → **100201 (10)** port scan; 100202 (7) Suricata                                 | n/a          | Alert; only ports 22 and 80 reachable                                                                         |
| 5   | SSH brute force                  | Hydra, 8 wrong passwords                                      | **5763 (10)**                                                                                          | T1110        | **Attacker IP blocked 1 s later** (firewall-drop, rule 651); auto-unblock after the 30-min timeout (rule 652) |
| 6   | Privilege-escalation file change | File written to `/etc/sudoers.d/` and its permissions changed | **100302 (12)**, 4 s later; who-data shows login user, effective user `root`, process `/usr/bin/chmod` | T1548.003    | Alert with full attribution                                                                                   |
| 7   | Windows logon brute force        | 6 wrong Administrator passwords with `runas`                  | 60122 (5) per failure → **100095 (10)** at 5 failures / 60 s                                           | n/a          | Alert, Telegram, email                                                                                        |
| 8   | Malware on endpoint              | EICAR test file downloaded to `Downloads`                     | FIM 554 → VirusTotal **87105 (12)**, 64/66 engines → **100092 (12)**                                   | n/a          | **File deleted automatically in ~7 s** by `remove-threat.exe`                                                 |

### Evidence

| SQL injection blocked (HTTP 403)         | SQLi alerts escalated to level 12              |
| ---------------------------------------- | ---------------------------------------------- |
| ![](docs/images/01-sqli-blocked-403.png) | ![](docs/images/02-sqli-alerts-escalation.png) |

| SSH brute force → IP blocked by active response        | Malware: file added → VirusTotal → deleted, ~7 s |
| ------------------------------------------------------ | ------------------------------------------------ |
| ![](docs/images/05-ssh-bruteforce-active-response.png) | ![](docs/images/08-malware-removal-chain.png)    |

| Shuffle workflow (Telegram, email, TheHive in parallel) | Telegram alerts to the analyst          |
| ------------------------------------------------------- | --------------------------------------- |
| ![](docs/images/10-shuffle-workflow.png)                | ![](docs/images/11-telegram-alerts.png) |

| Alerts created automatically in TheHive | Case closed as true positive                |
| --------------------------------------- | ------------------------------------------- |
| ![](docs/images/12-thehive-alerts.png)  | ![](docs/images/13-thehive-case-closed.png) |

<details>
<summary><b>More screenshots</b> (XSS, port scan, who-data, Windows brute force, VirusTotal)</summary>

| XSS alerts                         | Port-scan detection                         |
| ---------------------------------- | ------------------------------------------- |
| ![](docs/images/03-xss-alerts.png) | ![](docs/images/04-port-scan-detection.png) |

| Sudoers change with who-data attribution | Windows logon brute force                  |
| ---------------------------------------- | ------------------------------------------ |
| ![](docs/images/06-sudoers-whodata.png)  | ![](docs/images/07-windows-bruteforce.png) |

| VirusTotal verdict, 64/66 engines          |
| ------------------------------------------ |
| ![](docs/images/09-virustotal-verdict.png) |

</details>

## How it works: key design decisions

- **The WAF can't be bypassed.** Docker writes its own iptables rules, which are evaluated before UFW. Publishing Juice Shop with `-p 3000:3000` would expose it on every interface and skip ModSecurity. Binding it to `127.0.0.1:3000` means the only way in is through Nginx + ModSecurity on port 80.
- **Correlation, not noise.** Frequency rules (`frequency` + `timeframe` + `same_srcip`) turn repeated events, such as five level 5 failed logins, into one level 10 to 12 alert. Only level 7+ alerts go to Shuffle. Suppression rules 100105/100106 silence generic 403/400 noise, so each confirmed attack gives one clean alert.
- **Who-data on Linux.** auditd-backed FIM records _who_ changed a sensitive file and _with which command_, not only that it changed.
- **Safe automation.** IP blocks expire automatically after 30 minutes, and a whitelist stops active response from ever blocking the SOC servers.
- **Parallel notification.** Telegram, email and TheHive run as parallel branches in Shuffle, so one failing channel doesn't stop the others.

Custom rules and sanitized configs: **[configs/](configs/)**

## Challenges & lessons learned

- **Docker bypassed UFW.** Fixed with a loopback-only binding, then verified from Kali: port 3000 times out, port 80 answers HTTP 200 through the WAF.
- **Suricata's default config captures nothing here.** The default capture interface is `eth0`, but the VM uses `ens18`.
- **Alert tuning.** Removing ModSecurity and Wazuh noise while keeping real attacks visible.
- **VirusTotal free API limit (~4 requests/min)** returned empty verdicts when tests were repeated too quickly.
- **Integration work.** Five tools, each with its own API, authentication and data format (Wazuh, Shuffle, Telegram, Gmail, TheHive).

## Limitations & future work

- Tested in a lab with one attacker and controlled scenarios, so the false-positive rate on real traffic was not measured.
- ModSecurity verdict lines don't carry the client IP, so web attacks can't yet be correlated per source.
  - **Next:** automatically block an IP after repeated web attacks.
- Defender real-time protection was turned off for the EICAR test so that the Wazuh chain could be shown on its own.
- Shuffle and TheHive are reached over plain HTTP in the lab.
  - **Next:** TLS, plus Cortex and MISP to enrich TheHive observables automatically.

## Repository structure

```text
.
├── README.md
├── demo/
│   └── demo.mp4                          # 2 min 25 s live demonstration
├── docs/
│   ├── Internship_Report_RA_Socheatey.pdf  # full report (public version)
│   ├── Final_Defense_Slides.pdf
│   └── images/                           # architecture diagrams and evidence screenshots
└── configs/
    ├── wazuh-manager/                    # custom rules, integrations, active response
    ├── wazuh-agent-linux/                # ModSecurity, Nginx, Suricata, who-data FIM
    ├── wazuh-agent-windows/              # Sysmon, Defender, Downloads FIM
    ├── nginx/                            # reverse proxy + ModSecurity
    └── shuffle/                          # Telegram, email and TheHive actions
```

## Disclaimer

All testing was performed in an isolated virtual lab against an intentionally vulnerable application (OWASP Juice Shop) and the harmless EICAR test file. No production systems or real customer data were involved. Keys, tokens and passwords have been removed or replaced. Do not use these techniques against systems you are not authorized to test.

## Author

**RA Socheatey**, Information and Communication Engineering, Institute of Technology of Cambodia

[LinkedIn](https://www.linkedin.com/in/YOUR-PROFILE) · [Email](mailto:your.email@example.com)

Academic supervisor: Mr. PICH Reatrey (ITC) · Company advisor: Mr. PHAN Uotdom (LOLC Cambodia)
