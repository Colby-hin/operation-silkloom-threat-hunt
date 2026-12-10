# MITRE ATT&CK Mapping

The following techniques map observed attacker behavior and analytical assessments to the MITRE ATT&CK framework.

| Evidence status | Technique | Findings | Basis |
|---|---|---|---|
| Assessed: high confidence | [T1190 — Exploit Public-Facing Application](https://attack.mitre.org/techniques/T1190/) | F1 | Password-reset abuse, CustomMCP requests and application-parented shell execution. |
| Observed | [T1059.004 — Unix Shell](https://attack.mitre.org/techniques/T1059/004/) | F1, F2, F11 | Flowise-parented shell execution and reverse shell activity. |
| Observed | [T1059.006 — Python](https://attack.mitre.org/techniques/T1059/006/) | F2 | Compressed Python payload containing an interactive Bash shell target. |
| Observed | [T1548.003 — Sudo and Sudo Caching](https://attack.mitre.org/techniques/T1548/003/) | F3, F8 | Sudo invocation followed by Node.js execution as root. |
| Observed command | [T1552 — Unsecured Credentials](https://attack.mitre.org/techniques/T1552/) | F3 | Command targeting the running Flowise process environment. |
| Observed query | [T1555 — Credentials from Password Stores](https://attack.mitre.org/techniques/T1555/) | F3 | Direct SQL query against the encrypted credential store. |
| Observed command. Key source assessed at moderate confidence. | [T1552.001 — Credentials In Files](https://attack.mitre.org/techniques/T1552/001/) | F8 | Root Node.js command targeting the storage credential file. |
| Observed | [T1021.004 — SSH](https://attack.mitre.org/techniques/T1021/004/) | F4, F6 | Successful public-key authentication on both compromised hosts. |
| Observed | [T1078 — Valid Accounts](https://attack.mitre.org/techniques/T1078/) | F5, F6 | Successful app_reader database authentication and deploy SSH access. |
| Observed file creation | [T1105 — Ingress Tool Transfer](https://attack.mitre.org/techniques/T1105/) | F4 | SFTP server created the application-host implant. |
| Observed query | [T1213.006 — Data from Information Repositories: Databases](https://attack.mitre.org/techniques/T1213/006/) | F5 | PostgreSQL recorded the COPY operation targeting client_projects. |
| Assessed: high confidence | [T1074.001 — Local Data Staging](https://attack.mitre.org/techniques/T1074/001/) | F5 | PostgreSQL COPY operation and corresponding client-side CSV output path. |
| Observed | [T1530 — Data from Cloud Storage](https://attack.mitre.org/techniques/T1530/) | F8 | Successful external retrieval of 55 distinct client documents. |
| Assessed: moderate confidence | [T1090.001 — Internal Proxy](https://attack.mitre.org/techniques/T1090/001/) | F6 | Database-host implants connected to the application host, which maintained external C2 activity. |
| Assessed: moderate confidence | [T1053.003 — Cron](https://attack.mitre.org/techniques/T1053/003/) | F9 | Crontab activity followed by a post-reboot implant launch attempt. |
| Assessed: high confidence | [T1036.005 — Match Legitimate Resource Name or Location](https://attack.mitre.org/techniques/T1036/005/) | F4, F6, F11 | Implants used application and database maintenance-like filenames. |
| Assessed: high confidence | [T1571 — Non-Standard Port](https://attack.mitre.org/techniques/T1571/) | F7 | Sustained implant C2 activity over port 4443. |

## Additional Techniques Investigated

| Technique | Evidence status | Assessment |
|---|---|---|
| [T1070.003 — Clear Command History](https://attack.mitre.org/techniques/T1070/003/) | Low confidence | Bash history-file creation was observed. Normal shell termination remains an alternative explanation. |
| [T1098.004 — SSH Authorized Keys](https://attack.mitre.org/techniques/T1098/004/) | Not confirmed | The investigated file creation event involved known_hosts rather than authorized_keys. |
| [T1573.002 — Asymmetric Cryptography](https://attack.mitre.org/techniques/T1573/002/) | Not established | Network telemetry establishes C2 endpoints but does not identify the encryption protocol. |
| [T1070.002 — Clear Linux or Mac System Logs](https://attack.mitre.org/techniques/T1070/002/) | Ruled out for the investigated event | The alerted log deletion was attributed to legitimate sysstat maintenance. |

## Related Evidence

- [Investigation Findings](../investigation/findings.md)
- [Attack Timeline](../investigation/timeline.md)
- [Evidence Manifest](../evidence/MANIFEST.md)
- [Detection Engineering](../detections/)
- [Full Threat Hunt Report](../report/)
