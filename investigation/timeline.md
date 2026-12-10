# UTC Timeline

All timestamps are in UTC and use `OriginalTime` rather than ingestion time. PostgreSQL timestamps have whole-second precision. Cross-source subsecond ordering is not assumed.

Telemetry source names are abbreviated from the corresponding Larkfield custom tables.

| Time (UTC) | Event | Source | Evidence |
|---|---|---|---|
| 2026-10-22 21:17:01.420 | Administrative Run Command activity begins under `it.admin@larkfield.local`. | AzureActivity | [CAP-01](../evidence/CAP-01_A-01_R1_azure-runcommand-caller.webp) |
| 2026-10-22 22:33:10.019–22:33:10.253 | Password-reset and login sequence from 45.207.216[.]55 returns HTTP 201, 201 and 200. | Syslog (nginx) | [CAP-06](../evidence/CAP-06_A-06_F1_nginx-password-reset-login.webp) |
| 2026-10-22 22:46:48.936 | Flowise Node.js process starts with PID 513067. | SysmonProcess | [CAP-14](../evidence/CAP-14_A-14_F3_flowise-process-identity.webp) |
| 2026-10-22 22:52:39.235 | Flowise launches a Dash shell under lkadmin. | SysmonProcess | [CAP-07](../evidence/CAP-07_A-07_F1_flowise-shell-process.webp) |
| 2026-10-22 22:52:39.261 | Netcat connects to 193.29.13[.]179:9001. | SysmonNetwork | [CAP-09](../evidence/CAP-09_A-09_F2_netcat-second-callback.webp) |
| 2026-10-22 22:52:44.277 | Python executes an encoded payload targeting an interactive Bash shell. | SysmonProcess | [CAP-12](../evidence/CAP-12_A-12_F2_python-shell-binary.webp) |
| 2026-10-22 22:52:49.181 | CustomMCP request returns HTTP 499 with zero response bytes. | Syslog (nginx) | [CAP-08](../evidence/CAP-08_A-08_F1_nginx-custommcp-499.webp) |
| 2026-10-22 22:58:03.920 | Attacker targets the Flowise process environment through /proc/513067/environ. | SysmonProcess | [CAP-13](../evidence/CAP-13_A-13_F3_process-environment-read.webp) |
| 2026-10-22 23:04:10.862 | lkadmin checks available sudo privileges. | SysmonProcess | [CAP-15](../evidence/CAP-15_A-15_F3_sudo-privilege-escalation.webp) |
| 2026-10-22 23:06:48.900 | lkadmin invokes sudo to execute decrypt.js. | SysmonProcess | [CAP-16](../evidence/CAP-16_A-16_F3_root-script-execution.webp) |
| 2026-10-22 23:06:49.020 | Node.js executes decrypt.js as root. | SysmonProcess | [CAP-16](../evidence/CAP-16_A-16_F3_root-script-execution.webp) |
| 2026-10-22 23:07:17.377 | Sudo invocation attempts to specify NODE_PATH. | SysmonProcess | [CAP-15](../evidence/CAP-15_A-15_F3_sudo-privilege-escalation.webp) |
| 2026-10-22 23:07:40.556 | Attacker searches for the PostgreSQL pg package. | SysmonProcess | [CAP-17](../evidence/CAP-17_A-17_F3_node-pg-dependency-search.webp) |
| 2026-10-22 23:09:08 | Script execution is retried and flowise_app queries the encrypted credential store. | SysmonProcess / PostgreSQL | [CAP-15](../evidence/CAP-15_A-15_F3_sudo-privilege-escalation.webp), [CAP-18](../evidence/CAP-18_A-18_F3_postgres-credential-store-query.webp) |
| 2026-10-22 23:24:24.376 | First reviewed PW-LARK-0001 alert identifies the earlier Flowise-parented shell. | SecurityAlert | [CAP-43](../evidence/CAP-43_A-44_F11_alert-parent-process-correlation.webp) |
| 2026-10-23 00:07:04.390 | Routine sysstat maintenance deletes /var/log/sysstat/sa14. Classified as a benign positive. | SysmonFile / SysmonProcess | [CAP-02](../evidence/CAP-02_A-02_R2_sysstat-log-deletion.webp), [CAP-04](../evidence/CAP-04_A-04_R2_sysstat-sa2-process-chain.webp) |
| 2026-10-23 01:20:55.155 | Second Netcat callback reaches the same external listener. | SysmonNetwork | [CAP-09](../evidence/CAP-09_A-09_F2_netcat-second-callback.webp) |
| 2026-10-23 01:23:57.558 | First accepted SSH login as lkadmin from 45.207.216[.]55. | Syslog (sshd) | [CAP-20](../evidence/CAP-20_A-20_F4_ssh-publickey-authentication.webp) |
| 2026-10-23 01:24:37 | First successful app_reader authentication linked to 10.8.0.10. | PostgreSQL | [CAP-34](../evidence/CAP-34_A-36_F5_app-reader-source-correlation.webp) |
| 2026-10-23 01:26:54.655 | Third accepted SSH login from the external attacker-associated source. | Syslog (sshd) | [CAP-20](../evidence/CAP-20_A-20_F4_ssh-publickey-authentication.webp) |
| 2026-10-23 01:26:55.417 | SFTP server creates /tmp/flowise-healthcheck on lk-flow01. | SysmonFile | [CAP-22](../evidence/CAP-22_A-22_F4_sftp-implant-delivery.webp) |
| 2026-10-23 01:28:17.141 | First recorded port-4443 connection from implant PID 521597. | SysmonNetwork | [CAP-24](../evidence/CAP-24_A-24_F7_implant-c2-process.webp) |
| 2026-10-23 01:28:57.983 | psql requests the client_projects row count. | SysmonProcess | [CAP-31](../evidence/CAP-31_A-33_F5_client-projects-export-paths.webp) |
| 2026-10-23 01:32:18.672 | psql requests the client_projects table description. | SysmonProcess | [CAP-31](../evidence/CAP-31_A-33_F5_client-projects-export-paths.webp) |
| 2026-10-23 01:33:27.393 | pg_dump version 14 targets /tmp/.pg_cache.sql. PostgreSQL records a configuration statement. | SysmonProcess / PostgreSQL | [CAP-31](../evidence/CAP-31_A-33_F5_client-projects-export-paths.webp), [CAP-32](../evidence/CAP-32_A-34_F5_postgres-export-comparison.webp) |
| 2026-10-23 01:33:46.033 | psql targets /tmp/.pg_cache.csv. PostgreSQL records COPY client_projects TO STDOUT within the same second. | SysmonProcess / PostgreSQL | [CAP-31](../evidence/CAP-31_A-33_F5_client-projects-export-paths.webp), [CAP-32](../evidence/CAP-32_A-34_F5_postgres-export-comparison.webp) |
| 2026-10-23 01:35:46.736 | First accepted SSH login to lk-pg01 as deploy from lk-flow01. | Syslog (sshd) | [CAP-23](../evidence/CAP-23_A-23_F6_database-host-ssh-logins.webp) |
| 2026-10-23 01:53:31.227 | First database-host implant /tmp/.pg-maintenance executes with PID 623888. | SysmonProcess | [CAP-27](../evidence/CAP-27_A-27_F6_database-implant-first-launch.webp) |
| 2026-10-23 01:56:20.771–01:56:20.904 | Sudo invocation followed by root Node.js execution of a command intended to display /opt/larkfield/caldermoor.env. | SysmonProcess | [CAP-19](../evidence/CAP-19_A-19_F8_root-storage-credential-file.webp) |
| 2026-10-23 01:57:42.722 | First observed successful AccountKey ListBlobs request from 45.207.216[.]55, approximately 82 seconds after the credential-file command. | StorageBlob | [CAP-40](../evidence/CAP-40_A-42_F8_storage-key-first-use.webp) |
| 2026-10-23 01:58:20.043–01:58:25.875 | External source successfully retrieves 55 distinct client documents. | StorageBlob | [CAP-35](../evidence/CAP-35_A-37_F8_storage-download-source-baseline.webp), [CAP-37](../evidence/CAP-37_A-39_F8_storage-container-blob-count.webp) |
| 2026-10-23 02:03:31.357 | Last observed port-4443 record for PID 521597 within the initial investigation window. | SysmonNetwork | [CAP-24](../evidence/CAP-24_A-24_F7_implant-c2-process.webp) |
| 2026-10-23 02:11:54.668–02:11:54.673 | lkadmin lists the crontab and invokes crontab - to load scheduled-task instructions. | SysmonProcess | [CAP-29](../evidence/CAP-29_A-31_F9_crontab-persistence.webp) |
| 2026-10-23 02:12:04.451 | PID 522978 begins its recorded external C2 sequence to 193.29.13[.]179:4443. | SysmonNetwork | [CAP-25](../evidence/CAP-25_A-25_F7_implant-beacon-interval.webp) |
| 2026-10-23 02:14:01.344 | SSH creates deploy's known_hosts file rather than authorized_keys. | SysmonFile | [CAP-05](../evidence/CAP-05_A-05_R3_ssh-known-hosts.webp) |
| 2026-10-23 02:19:51.525 | First terminal paste marker appears in command-not-found processing. | SysmonProcess | [CAP-45](../evidence/CAP-45_A-46_F12_terminal-paste-artefact.webp) |
| 2026-10-23 02:20:02.266–02:20:02.267 | PGWORKER2 executes on lk-pg01 and records a connection to 10.8.0.10:1234. | SysmonProcess / SysmonNetwork | [CAP-27](../evidence/CAP-27_A-27_F6_database-implant-first-launch.webp), [CAP-26](../evidence/CAP-26_A-26_F6_database-implant-internal-pivot.webp) |
| 2026-10-23 02:24:24.319 | Second PW-LARK-0001 alert incorrectly attributes implant-parented activity to Flowise. | SecurityAlert / SysmonProcess | [CAP-43](../evidence/CAP-43_A-44_F11_alert-parent-process-correlation.webp) |
| 2026-10-23 02:25:10.406 | Additional PGWORKER2 execution with PID 625689. | SysmonProcess | [CAP-27](../evidence/CAP-27_A-27_F6_database-implant-first-launch.webp) |
| 2026-10-23 02:25:46.605 | Implant PID 623888 connects to 10.8.0.10:1234. | SysmonNetwork | [CAP-26](../evidence/CAP-26_A-26_F6_database-implant-internal-pivot.webp) |
| 2026-10-23 02:27:55.418 | Implant-parented Perl process invokes psql to list Flowise database tables. | SysmonProcess | [CAP-43](../evidence/CAP-43_A-44_F11_alert-parent-process-correlation.webp) |
| 2026-10-23 02:30:24.114 | Bash creates /home/deploy/.bash_history on lk-pg01. | SysmonFile | [CAP-44](../evidence/CAP-44_A-45_F10_bash-history-file-creation.webp) |
| 2026-10-23 03:24:24.402 | Third PW-LARK-0001 alert incorrectly attributes implant-parented activity to Flowise. | SecurityAlert / SysmonProcess | [CAP-43](../evidence/CAP-43_A-44_F11_alert-parent-process-correlation.webp) |
| 2026-10-24 approximately 01:55 | Agentless malware detection reported on lk-pg01. | Case debrief | Reported alert, not independently captured |
| 2026-10-25 02:46:59.382 | Last recorded initiated external C2 event for PID 522978. | SysmonNetwork | [CAP-25](../evidence/CAP-25_A-25_F7_implant-beacon-interval.webp) |
| 2026-10-25 02:49:20.307 | Post-reboot shell attempts to launch /tmp/flowise-healthcheck under lkadmin. | SysmonProcess | [CAP-28](../evidence/CAP-28_A-29_F9_post-reboot-shell-attempt.webp) |
| 2026-10-25 06:29:29.465 | Ambiguous .pg-maintenance network record with Initiated=false and source port 0. | SysmonNetwork | [CAP-26](../evidence/CAP-26_A-26_F6_database-implant-internal-pivot.webp) |
| 2026-10-25 18:09:33.211 | Additional ambiguous .pg-maintenance network record with Initiated=false and source port 0. | SysmonNetwork | [CAP-26](../evidence/CAP-26_A-26_F6_database-implant-internal-pivot.webp) |

## Timing Analysis

- Approximately 31 minutes and 45 seconds elapsed between the first Flowise-parented shell and its corresponding analytics alert.
- Root Node.js execution followed the initial sudo invocation by 120 milliseconds.
- Implant delivery followed the third external SSH authentication by 762 milliseconds.
- Approximately 82 seconds elapsed between the storage credential-file command and the first observed external account-key request, assuming no material clock skew.
- The primary implant recorded external C2 activity for more than 48 hours, with a mean interval of 29.63 seconds.
- The post-reboot launch attempt supports suspected persistence. The final observed event does not establish eradication.

## Related Documentation

- [Investigation Findings](findings.md)
- [Evidence and Detection Gaps](gaps.md)
- [MITRE ATT&CK Mapping](../mitre/attack-mapping.md)
- [Evidence Manifest](../evidence/MANIFEST.md)
- [Full Threat Hunt Report](../report/)
