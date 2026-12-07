# UTC timeline

Event times use `OriginalTime`, not ingestion time. PostgreSQL timestamps have whole-second precision. Cross-host timestamps must not be treated as perfectly synchronized. The timeline distinguishes actual process execution, alert generation and later attempted execution.

| Time (UTC) | Event | Evidence |
|---|---|---|
| 2026-10-22 21:17:01.420 | Administrative Run Command stages begin under it.admin@larkfield.local; retained as triage context, not initial attacker execution. | [CAP-01](../evidence/CAP-01_A-01_R1_azure-runcommand-caller.webp) |
| 2026-10-22 22:33:10.019 | First visible repeated forgot-password/reset-password/login sequence from 45.207.216[.]55. | [CAP-06](../evidence/CAP-06_A-06_F1_nginx-password-reset-login.webp) |
| 2026-10-22 22:46:48.936 | Flowise Node.js process PID 513067 is recorded; later targeted through /proc/513067/environ. | [CAP-14](../evidence/CAP-14_A-14_F3_flowise-process-identity.webp) |
| 2026-10-22 22:52:39.235 | Flowise launches a shell under lkadmin. | [CAP-07](../evidence/CAP-07_A-07_F1_flowise-shell-process.webp) |
| 2026-10-22 22:52:39.261 | Netcat connects to 193.29.13[.]179:9001. | [CAP-09](../evidence/CAP-09_A-09_F2_netcat-second-callback.webp) |
| 2026-10-22 22:52:44.277 | Compressed Python command runs; static decoding identifies /usr/bin/bash as the shell target. | [CAP-12](../evidence/CAP-12_A-12_F2_python-shell-binary.webp) |
| 2026-10-22 22:52:49.181 | nginx logs the CustomMCP request with status 499 and zero response bytes. | [CAP-08](../evidence/CAP-08_A-08_F1_nginx-custommcp-499.webp) |
| 2026-10-22 22:58:03.920 | cat targets the Flowise process environment. | [CAP-13](../evidence/CAP-13_A-13_F3_process-environment-read.webp) |
| 2026-10-22 23:04:10.862 | lkadmin invokes sudo -l. | [CAP-15](../evidence/CAP-15_A-15_F3_sudo-privilege-escalation.webp) |
| 2026-10-22 23:06:49.020 | Node.js executes /tmp/decrypt.js as root after the sudo invocation. | [CAP-16](../evidence/CAP-16_A-16_F3_root-script-execution.webp) |
| 2026-10-22 23:07:40.556 | Search for the pg package under node_modules. | [CAP-17](../evidence/CAP-17_A-17_F3_node-pg-dependency-search.webp) |
| 2026-10-22 23:09:08 | flowise_app queries name and encryptedData from credential; backend PID 617656 ties it to lk-flow01. | [CAP-18](../evidence/CAP-18_A-18_F3_postgres-credential-store-query.webp) |
| 2026-10-22 23:24:24.376 | First reviewed PW-LARK-0001 alert is generated; its matched shell event was at 22:52:39.235. | [CAP-43](../evidence/CAP-43_A-44_F11_alert-parent-process-correlation.webp) |
| 2026-10-23 00:07:04.390 | Routine sysstat sa2 cleanup deletes /var/log/sysstat/sa14; benign-positive triage finding. | [CAP-02](../evidence/CAP-02_A-02_R2_sysstat-log-deletion.webp) · [CAP-04](../evidence/CAP-04_A-04_R2_sysstat-sa2-process-chain.webp) |
| 2026-10-23 01:20:55.155 | Second netcat callback reaches the same listener, source port 50268. | [CAP-09](../evidence/CAP-09_A-09_F2_netcat-second-callback.webp) |
| 2026-10-23 01:23:57.558 | First of five accepted SSH logins to lk-flow01 as lkadmin from the external attack source. | [CAP-20](../evidence/CAP-20_A-20_F4_ssh-publickey-authentication.webp) |
| 2026-10-23 01:24:37 | First successful app_reader authentication linked to source 10.8.0.10. | [CAP-34](../evidence/CAP-34_A-36_F5_app-reader-source-correlation.webp) |
| 2026-10-23 01:26:55.417 | sftp-server creates /tmp/flowise-healthcheck on lk-flow01. | [CAP-22](../evidence/CAP-22_A-22_F4_sftp-implant-delivery.webp) |
| 2026-10-23 01:28:17.141 | Initial implant PID 521597 begins the observed port-4443 C2 record sequence. | [CAP-24](../evidence/CAP-24_A-24_F7_implant-c2-process.webp) |
| 2026-10-23 01:33:27.393 | pg_dump targets /tmp/.pg_cache.sql; successful table export is not established. | [CAP-31](../evidence/CAP-31_A-33_F5_client-projects-export-paths.webp) · [CAP-32](../evidence/CAP-32_A-34_F5_postgres-export-comparison.webp) |
| 2026-10-23 01:33:46.033 | psql targets /tmp/.pg_cache.csv; the server logs COPY client_projects in the same second. | [CAP-31](../evidence/CAP-31_A-33_F5_client-projects-export-paths.webp) · [CAP-32](../evidence/CAP-32_A-34_F5_postgres-export-comparison.webp) |
| 2026-10-23 01:35:46.736 | First accepted SSH login to lk-pg01 as deploy from 10.8.0.10. | [CAP-23](../evidence/CAP-23_A-23_F6_database-host-ssh-logins.webp) |
| 2026-10-23 01:53:31.227 | /tmp/.pg-maintenance launches on lk-pg01, PID 623888. | [CAP-27](../evidence/CAP-27_A-27_F6_database-implant-first-launch.webp) |
| 2026-10-23 01:56:20.904 | Root Node.js executes the read of /opt/larkfield/caldermoor.env. | [CAP-19](../evidence/CAP-19_A-19_F8_root-storage-credential-file.webp) |
| 2026-10-23 01:57:42.722 | First successful external AccountKey ListBlobs request; 81.818 seconds after the root read command. | [CAP-40](../evidence/CAP-40_A-42_F8_storage-key-first-use.webp) |
| 2026-10-23 01:58:20.043–01:58:25.875 | 55 successful GetBlob requests retrieve 55 distinct client-documents blobs. | [CAP-35](../evidence/CAP-35_A-37_F8_storage-download-source-baseline.webp) · [CAP-37](../evidence/CAP-37_A-39_F8_storage-container-blob-count.webp) |
| 2026-10-23 02:11:54.668–02:11:54.673 | lkadmin lists the crontab, then invokes crontab - to load one from stdin. | [CAP-29](../evidence/CAP-29_A-31_F9_crontab-persistence.webp) |
| 2026-10-23 02:12:04.451 | PID 522978 begins the long-running C2 sequence to 193.29.13[.]179:4443. | [CAP-25](../evidence/CAP-25_A-25_F7_implant-beacon-interval.webp) |
| 2026-10-23 02:14:01.344 | ssh creates deploy’s known_hosts on lk-pg01, not the authorized_keys file named by the alert. | [CAP-05](../evidence/CAP-05_A-05_R3_ssh-known-hosts.webp) |
| 2026-10-23 02:19:51.525 | First terminal-paste marker appears before chmod in command-not-found processing. | [CAP-45](../evidence/CAP-45_A-46_F12_terminal-paste-artefact.webp) |
| 2026-10-23 02:20:02.266 | /tmp/PGWORKER2 launches on lk-pg01; a connection to 10.8.0.10:1234 follows in the next millisecond. | [CAP-27](../evidence/CAP-27_A-27_F6_database-implant-first-launch.webp) · [CAP-26](../evidence/CAP-26_A-26_F6_database-implant-internal-pivot.webp) |
| 2026-10-23 02:25:46.605 | /tmp/.pg-maintenance records an initiated connection to the same internal endpoint. | [CAP-26](../evidence/CAP-26_A-26_F6_database-implant-internal-pivot.webp) |
| 2026-10-23 02:30:24.114 | Bash creates /home/deploy/.bash_history. | [CAP-44](../evidence/CAP-44_A-45_F10_bash-history-file-creation.webp) |
| 2026-10-25 02:46:59.382 | Last initiated external C2 event in the retained PID-522978 result. | [CAP-25](../evidence/CAP-25_A-25_F7_implant-beacon-interval.webp) |
| 2026-10-25 02:49:20.307 | Post-reboot shell attempts /tmp/flowise-healthcheck as lkadmin; successful implant restart is not established. | [CAP-28](../evidence/CAP-28_A-29_F9_post-reboot-shell-attempt.webp) |

**Case context, not a separately captured alert:** the range reports a Defender for Cloud agentless Sliver alert on lk-pg01 at about 01:55 UTC on 24 October. That is later than the observed 23 October implant launch; it is not the infection start time.

**Timing limits:** the roughly 31m45s between the first shell and its matched PW-LARK-0001 alert is the latency of that specific alert, not a measured incident-wide MTTD. The final listed process attempt is not proof that access ended then.
