# MITRE ATT&CK mapping

Mappings describe the observed behavior or a stated assessment; they are not evidence on their own. Technique references point to MITRE. The report does not map benign maintenance as adversary behavior.

| Evidence status | Technique | Findings | Basis |
|---|---|---|---|
| Observed behavior; mechanism assessed | [T1190 — Exploit Public-Facing Application](https://attack.mitre.org/techniques/T1190/) | F1 | Reset/login sequence, application-parented shell, CustomMCP request. |
| Observed | [T1059.004 — Unix Shell](https://attack.mitre.org/techniques/T1059/004/) | F1, F2 | Flowise-parented dash and shell callback activity. |
| Observed | [T1059.006 — Python](https://attack.mitre.org/techniques/T1059/006/) | F2 | Compressed Python command; statically decoded shell configuration. |
| Observed | [T1548.003 — Sudo and Sudo Caching](https://attack.mitre.org/techniques/T1548/003/) | F3 | Sudo invocation followed by matching Node.js execution as root. |
| Observed access; credential return unverified | [T1552 — Unsecured Credentials](https://attack.mitre.org/techniques/T1552/) | F3 | cat targets the running Flowise environment. |
| Observed query; decryption unverified | [T1555 — Credentials from Password Stores](https://attack.mitre.org/techniques/T1555/) | F3 | Direct SELECT of encryptedData from the credential table. |
| Observed command; returned contents unverified | [T1552.001 — Credentials In Files](https://attack.mitre.org/techniques/T1552/001/) | F8 | Root command targets the storage credential file. |
| Observed | [T1021.004 — SSH](https://attack.mitre.org/techniques/T1021/004/) | F4, F6 | Accepted public-key logins on the application and database hosts. |
| Observed | [T1078 — Valid Accounts](https://attack.mitre.org/techniques/T1078/) | F5, F6 | Successful app_reader database authentication and deploy SSH use. |
| Observed | [T1105 — Ingress Tool Transfer](https://attack.mitre.org/techniques/T1105/) | F4 | sftp-server creates the application-host implant. |
| Observed query | [T1213.006 — Data from Information Repositories: Databases](https://attack.mitre.org/techniques/T1213/006/) | F5 | COPY client_projects reaches PostgreSQL. |
| Assessed: high confidence | [T1074.001 — Local Data Staging](https://attack.mitre.org/techniques/T1074/001/) | F5 | psql output path and corresponding COPY support local CSV staging. |
| Observed external retrieval | [T1530 — Data from Cloud Storage](https://attack.mitre.org/techniques/T1530/) | F8 | 55 successful requests for 55 distinct client-documents blobs. |
| Assessed: high confidence | [T1090.001 — Internal Proxy](https://attack.mitre.org/techniques/T1090/001/) | F6 | Database implants connect to the application host, which has external C2. |
| Assessed: high confidence | [T1053.003 — Cron](https://attack.mitre.org/techniques/T1053/003/) | F9 | crontab activity plus post-reboot shell launch attempt; entry text unavailable. |
| Assessed: moderate confidence | [T1070.003 — Clear Command History](https://attack.mitre.org/techniques/T1070/003/) | F10 | History path targeted late in session; actual content removal not independently captured. |
| Assessed: high confidence | [T1036.005 — Match Legitimate Resource Name or Location](https://attack.mitre.org/techniques/T1036/005/) | F4, F6 | Application/database maintenance names disguise implants in /tmp. |

## Hunted or considered, not established

| Technique / claim | Why it was in scope | Why it is not confirmed |
|---|---|---|
| T1098.004 — SSH Authorized Keys | Key-based logins and a key-file alert | The inspected file event is known_hosts. The actual authorization change is not captured. |
| T1573.002 — Asymmetric Cryptography | The case describes a Sliver-like encrypted channel | The retained network fields do not prove TLS/mTLS or an encryption algorithm. Port 4443 is insufficient. |
| External transfer of the client-table CSV | A table export targeted local disk | No retained transfer result establishes that the CSV left the environment. |
| Autonomous AI operation | Flowise is an AI-agent platform and the last question tests operator style | No attacker-agent transcript or AI execution record; human operation is assessed, AI assistance unknown. |
| Malicious system-log deletion in the investigated alert | PW-LARK-0009 fired on lk-pg01 | The traced /var/log/sysstat deletion is ordinary sa2 housekeeping. |

Database collection is mapped to T1213.006 rather than describing a remote PostgreSQL read as simply “data from the local system.” T1074.001 separately covers the assessed local output path. The cloud downloads are T1530; the legitimate fetcher’s GetBlob traffic is not an upload to cloud storage.
