# Findings F1–F12

Each finding separates the observation, its evidence, the assessment, and its limits. Confidence applies to interpretations, not recorded facts. Times are UTC. Evidence IDs link to the original query-result captures; query files preserve the KQL used in the hunt.

| Finding | Summary | Judgment |
|---|---|---|
| [F1](#f1) | Password-reset abuse preceded Flowise shell execution | Application exploitation: high confidence; exact HTTP-to-process linkage assessed |
| [F2](#f2) | Callbacks and a decoded payload established interactive access | Interactive remote access: high confidence; session contents unknown |
| [F3](#f3) | Application access became root execution and credential-store access | Credential harvesting: high confidence; decrypted outputs unknown |
| [F4](#f4) | SSH authentication delivered an implant through SFTP | SSH access and SFTP delivery observed; specific-session linkage assessed |
| [F5](#f5) | The reporting role was reused for client-table collection | CSV staging: high confidence; contents and off-host transfer unverified |
| [F6](#f6) | SSH lateral movement placed implants on the database host | Lateral movement observed; internal relay assessed at high confidence |
| [F7](#f7) | The application-host implant maintained long-running external C2 | C2 beaconing: high confidence; configuration and protocol not established |
| [F8](#f8) | A storage key enabled 55 external document downloads | 55 external blob retrievals observed; credential-source linkage high confidence |
| [F9](#f9) | Crontab activity was followed by a post-reboot implant launch attempt | Cron persistence: high confidence; successful post-reboot implant execution unverified |
| [F10](#f10) | Bash history was targeted outside the log-deletion rule’s scope | History cleanup intent: moderate confidence; exact write semantics not established |
| [F11](#f11) | Two shell-rule alerts attributed implant activity to Flowise | One correct parent attribution, two misattributions observed |
| [F12](#f12) | Terminal artifacts favor a human operator, not an autonomous-agent claim | Human operation assessed at moderate confidence; AI assistance unknown |

<a id="f1"></a>

## F1 — Password-reset abuse preceded Flowise shell execution

**State it.** The external source `45.207.216[.]55` repeatedly called Flowise password-reset and login routes. The Flowise application subsequently spawned a shell on `lk-flow01`.

**Show it.** On 22 October, the first visible sequence is at 22:33:10.019–22:33:10.253 UTC: `forgot-password` returned 201, `reset-password` returned 201, and `auth/login` returned 200. At 22:52:39.235 UTC, `/usr/bin/node` running `node /usr/bin/flowise start` launched `/usr/bin/dash` as `lkadmin`. The nginx CustomMCP request from the same source was logged at 22:52:49.181 UTC with status 499.

**Interpret it.** Account takeover followed by application exploitation is the best-supported chain (high confidence). The actual shell execution is observed; associating it with the CustomMCP request uses source, route and timing, not a shared request ID. The 499 response did not prevent execution.

**Limit.** The reset token, HTTP request body and compromised Flowise login identity are not present in the retained captures. The case debrief identifies CVE-2025-58434 and CVE-2025-59528. The latter advisory lists 3.0.5; Rapid7 documents an affected range that includes the briefing’s 3.0.4. Version alone does not decide attribution.

**Evidence:** [CAP-06](../evidence/CAP-06_A-06_F1_nginx-password-reset-login.webp) · [CAP-07](../evidence/CAP-07_A-07_F1_flowise-shell-process.webp) · [CAP-08](../evidence/CAP-08_A-08_F1_nginx-custommcp-499.webp)

**Queries:** [A-06](../hunting-queries/A-06_nginx-password-reset-login.kql) · [A-07](../hunting-queries/A-07_flowise-shell-process.kql) · [A-08](../hunting-queries/A-08_nginx-custommcp-499.kql)

**Research:** [R1](../docs/references.md#r1) · [R2](../docs/references.md#r2) · [R3](../docs/references.md#r3)

<a id="f2"></a>

## F2 — Callbacks and a decoded payload established interactive access

**State it.** Netcat connected from `lk-flow01` to `193.29.13[.]179:9001` twice. The compressed Python payload was configured to launch `/usr/bin/bash`.

**Show it.** Network events record `/usr/bin/nc.openbsd` as `lkadmin` at 2026-10-22 22:52:39.261 UTC and 2026-10-23 01:20:55.155 UTC, with source ports 34542 and 50268. The Python event at 22:52:44.277 UTC contains Base64/zlib data. Static decoding extracts the shell path; the supplied decoded export also contains `pty.fork()` and `os.execl(SHELL, SHELL, '-i')`.

**Interpret it.** The shell command, callback destination and terminal payload support interactive remote access (high confidence). The second event is a distinct callback to the same listener; it does not show the first session remaining open. The payload was decoded as data and was not executed during analysis.

**Limit.** Network telemetry does not disclose session contents. The clean shell-path extraction identifies the configured binary, not a separate child-process execution. The debrief attributes the second callback to another exploitation after a Flowise restart; that full restart chain is not independently captured here.

**Evidence:** [CAP-09](../evidence/CAP-09_A-09_F2_netcat-second-callback.webp) · [CAP-10](../evidence/CAP-10_A-10_F2_python-encoded-command.webp) · [CAP-11](../evidence/CAP-11_A-11_F2_python-decoded-payload.webp) · [CAP-12](../evidence/CAP-12_A-12_F2_python-shell-binary.webp)

**Queries:** [A-09](../hunting-queries/A-09_second-callback.kql) · [A-10](../hunting-queries/A-10_python-payload-discovery.kql) · [A-11](../hunting-queries/A-11_python-payload-decode.kql) · [A-12](../hunting-queries/A-12_python-shell-binary.kql)

<a id="f3"></a>

## F3 — Application access became root execution and credential-store access

**State it.** The operator targeted Flowise’s process environment, ran a JavaScript file as root, and queried the application’s encrypted credential table.

**Show it.** At 22:58:03.920 UTC on 22 October, `lkadmin` ran `cat /proc/513067/environ`; another query identifies PID 513067 as Flowise. At 23:06:48.900 UTC, `sudo node /tmp/decrypt.js` was followed 120 ms later by a root Node.js process running the same file. After a search for the `pg` dependency, PostgreSQL logged `SELECT name, "encryptedData" FROM credential` at 23:09:08 UTC as `flowise_app`. Backend PID 617656 links the statement to source `10.8.0.10`.

**Interpret it.** Root execution and the credential-table query are established. The sequence supports credential harvesting (high confidence). It also separates the initial elevated execution from the later database access instead of treating every script launch as a successful decryption.

**Limit.** The exact sudoers configuration, stdout, query results and decrypted values were not captured. The root process has an unresolved intermediate parent; its association with sudo rests on host, command and timing. The data does not establish that every stored credential was decrypted.

**Evidence:** [CAP-13](../evidence/CAP-13_A-13_F3_process-environment-read.webp) · [CAP-14](../evidence/CAP-14_A-14_F3_flowise-process-identity.webp) · [CAP-15](../evidence/CAP-15_A-15_F3_sudo-privilege-escalation.webp) · [CAP-16](../evidence/CAP-16_A-16_F3_root-script-execution.webp) · [CAP-17](../evidence/CAP-17_A-17_F3_node-pg-dependency-search.webp) · [CAP-18](../evidence/CAP-18_A-18_F3_postgres-credential-store-query.webp)

**Queries:** [A-13](../hunting-queries/A-13_process-environment-read.kql) · [A-14](../hunting-queries/A-14_flowise-process-identity.kql) · [A-15](../hunting-queries/A-15_sudo-execution.kql) · [A-16](../hunting-queries/A-16_root-script-execution.kql) · [A-17](../hunting-queries/A-17_missing-library-search.kql) · [A-18](../hunting-queries/A-18_postgres-credential-store-query.kql)

**Research:** [R11](../docs/references.md#r11)

<a id="f4"></a>

## F4 — SSH authentication delivered an implant through SFTP

**State it.** The initial external source authenticated to `lk-flow01` as `lkadmin` using an ED25519 public key. SFTP then wrote `/tmp/flowise-healthcheck`.

**Show it.** Five accepted public-key logins from `45.207.216[.]55` appear between 01:23:57.558 and 02:15:21.513 UTC on 23 October. The extraction query returns one fingerprint for them. At 01:26:55.417 UTC, `/usr/lib/openssh/sftp-server`, PID 521566, created the implant as `lkadmin`, 762 ms after one of the SSH authentications.

**Interpret it.** Successful SSH access and SSH-based file delivery are observed. Associating the SFTP write with that particular login is a high-confidence assessment, not a session-ID correlation. The health-check name is misleading in the context of the binary’s subsequent command execution and C2 activity.

**Limit.** The retained results do not show how the SSH key became authorized. The exact fingerprint is preserved in CAP-21; it is not retyped from an ambiguous screenshot. Successful use of a key does not by itself prove a new authorized_keys entry.

**Evidence:** [CAP-20](../evidence/CAP-20_A-20_F4_ssh-publickey-authentication.webp) · [CAP-21](../evidence/CAP-21_A-21_F4_ssh-fingerprint-extracted.webp) · [CAP-22](../evidence/CAP-22_A-22_F4_sftp-implant-delivery.webp)

**Queries:** [A-20](../hunting-queries/A-20_ssh-publickey-authentication.kql) · [A-21](../hunting-queries/A-21_ssh-fingerprint-extracted.kql) · [A-22](../hunting-queries/A-22_sftp-implant-delivery.kql)

<a id="f5"></a>

## F5 — The reporting role was reused for client-table collection

**State it.** `app_reader` first authenticated successfully from `lk-flow01` at 01:24:37 UTC on 23 October. The later table-export command targeted `/tmp/.pg_cache.csv`.

**Show it.** A host-scoped PID/time join ties authentication backend 622824 to `10.8.0.10`. At 01:33:27 UTC, `pg_dump` targeted `/tmp/.pg_cache.sql`; the reviewed server records show setup and `set_config`, not a table export. At 01:33:46 UTC, `psql` requested `COPY client_projects TO STDOUT WITH CSV HEADER` with output `/tmp/.pg_cache.csv`. PostgreSQL logged the same COPY under backend 623081.

**Interpret it.** The CSV is the supported collection destination (high confidence), while the SQL dump remains an unsuccessful/unsupported collection attempt. The debrief additionally reports CSV file creation and identifies a pg_dump 14 versus PostgreSQL 16 compatibility failure; those details were not independently captured in our export-comparison screenshots.

**Limit.** The reviewed queries establish the export command and server-side request, not CSV contents, size or external transfer. The working password’s source is unknown. A-36’s original join projects an empty left-side ClientHost; source attribution still comes from the filtered right-hand record.

**Evidence:** [CAP-30](../evidence/CAP-30_A-32_F5_client-projects-collection-attempts.webp) · [CAP-31](../evidence/CAP-31_A-33_F5_client-projects-export-paths.webp) · [CAP-32](../evidence/CAP-32_A-34_F5_postgres-export-comparison.webp) · [CAP-33](../evidence/CAP-33_A-35_F5_app-reader-authentication.webp) · [CAP-34](../evidence/CAP-34_A-36_F5_app-reader-source-correlation.webp)

**Queries:** [A-32](../hunting-queries/A-32_client-projects-collection-attempts.kql) · [A-33](../hunting-queries/A-33_client-projects-export-paths.kql) · [A-34](../hunting-queries/A-34_postgres-export-comparison.kql) · [A-35](../hunting-queries/A-35_app-reader-authentication.kql) · [A-36](../hunting-queries/A-36_app-reader-source-correlation.kql)

**Research:** [R6](../docs/references.md#r6) · [R7](../docs/references.md#r7)

<a id="f6"></a>

## F6 — SSH lateral movement placed implants on the database host

**State it.** `lk-pg01` accepted SSH logins as `deploy` from `lk-flow01`. Two implant paths executed on the database host and connected back to the application server.

**Show it.** Seven public-key SSH logins from `10.8.0.10` are recorded between 01:35:46.736 and 02:19:24.422 UTC on 23 October. `/tmp/.pg-maintenance` first ran as `deploy` at 01:53:31.227 UTC, PID 623888. `/tmp/PGWORKER2` ran at 02:20:02.266 and 02:25:10.406 UTC. Network records for these paths target `10.8.0.10:1234`.

**Interpret it.** SSH lateral movement and execution on the database host are established. The database-to-application connections, combined with external C2 on the application host, support an internal relay (high confidence). Neither the benign-sounding filenames nor the absence of an external destination in this port-filtered query makes the activity harmless.

**Limit.** The exact forwarding mechanism and network protocol are not shown by the retained projection. This query cannot prove the absence of every direct external connection. Later source-port-zero records with Initiated=false are ambiguous and are not counted as proof of new successful sessions. The Sliver family label comes from the range’s alert/debrief, not independent binary analysis.

**Evidence:** [CAP-23](../evidence/CAP-23_A-23_F6_database-host-ssh-logins.webp) · [CAP-26](../evidence/CAP-26_A-26_F6_database-implant-internal-pivot.webp) · [CAP-27](../evidence/CAP-27_A-27_F6_database-implant-first-launch.webp)

**Queries:** [A-23](../hunting-queries/A-23_database-host-ssh-logins.kql) · [A-26](../hunting-queries/A-26_database-implant-internal-pivot.kql) · [A-27](../hunting-queries/A-27_database-implant-first-launch.kql)

**Research:** [R9](../docs/references.md#r9)

<a id="f7"></a>

## F7 — The application-host implant maintained long-running external C2

**State it.** Two `/tmp/flowise-healthcheck` processes generated network events to `193.29.13[.]179:4443`. PID 522978 accounted for the sustained activity.

**Show it.** The initial instance, PID 521597, produced 27 records in the reviewed window. PID 522978 produced 5,904 initiated records from 2026-10-23 02:12:04.451 UTC through 2026-10-25 02:46:59.382 UTC. The 174,894.930757-second span divided by 5,903 gaps gives a mean interval of 29.63 seconds, rounded to 30.

**Interpret it.** The destination’s reuse from the reverse shell and sustained activity by the transferred binary support C2 beaconing (high confidence). The larger process instance remained represented in network telemetry for more than 48 hours, well beyond the original overnight hunt window.

**Limit.** These are recorded events, not a fully deduplicated session count. The mean alone does not establish fixed scheduling, jitter configuration or an exact malware family. No TLS handshake or cryptographic evidence was projected, so port 4443 alone is not evidence of mTLS.

**Evidence:** [CAP-24](../evidence/CAP-24_A-24_F7_implant-c2-process.webp) · [CAP-25](../evidence/CAP-25_A-25_F7_implant-beacon-interval.webp)

**Queries:** [A-24](../hunting-queries/A-24_implant-c2-process.kql) · [A-25](../hunting-queries/A-25_implant-beacon-interval.kql)

<a id="f8"></a>

## F8 — A storage key enabled 55 external document downloads

**State it.** A root Node.js command targeted `/opt/larkfield/caldermoor.env`. Eighty-two seconds later the external attacker source successfully used the storage account key, then retrieved 55 distinct blobs.

**Show it.** The root file-read command ran at 2026-10-23 01:56:20.904 UTC. The first external AccountKey operation was successful ListBlobs at 01:57:42.722 UTC. Between 01:58:20.043 and 01:58:25.875 UTC, `45.207.216[.]55` made 55 successful GetBlob requests for 55 unique object keys in `caldermoordocs/client-documents`. AuthenticationHash identifies key1 for both the attacker and the legitimate document fetcher’s SAS.

**Interpret it.** Unauthorized external retrieval is established by storage-service records. The local credential read is the likely source of the key (high confidence), but the transfer of the secret out of the host is not visible. Regenerating key1 would also invalidate the document fetcher’s key1-signed SAS; containment and replacement credentials must be coordinated without delaying revocation.

**Limit.** The payload contents and total bytes downloaded were not enumerated in the retained count query. The two-caller signing-key comparison does not establish every dependent service. Other credentials in the same file, including possible exposure of key2, require separate assessment.

**Evidence:** [CAP-19](../evidence/CAP-19_A-19_F8_root-storage-credential-file.webp) · [CAP-35](../evidence/CAP-35_A-37_F8_storage-download-source-baseline.webp) · [CAP-36](../evidence/CAP-36_A-38_F8_storage-unique-blob-count.webp) · [CAP-37](../evidence/CAP-37_A-39_F8_storage-container-blob-count.webp) · [CAP-38](../evidence/CAP-38_A-40_F8_storage-signing-key-blast-radius.webp) · [CAP-40](../evidence/CAP-40_A-42_F8_storage-key-first-use.webp)

**Queries:** [A-19](../hunting-queries/A-19_root-storage-credential-file.kql) · [A-37](../hunting-queries/A-37_storage-download-source-baseline.kql) · [A-38](../hunting-queries/A-38_storage-unique-blob-count.kql) · [A-39](../hunting-queries/A-39_storage-container-blob-count.kql) · [A-40](../hunting-queries/A-40_storage-signing-key-blast-radius.kql) · [A-42](../hunting-queries/A-42_storage-key-first-use.kql)

**Research:** [R4](../docs/references.md#r4) · [R5](../docs/references.md#r5) · [R8](../docs/references.md#r8)

<a id="f9"></a>

## F9 — Crontab activity was followed by a post-reboot implant launch attempt

**State it.** `lkadmin` listed and loaded a crontab during the intrusion. After the reported reboot, a shell under the same account attempted to start the implant again.

**Show it.** At 2026-10-23 02:11:54.668 and .673 UTC, `/usr/bin/crontab` ran with `-l` and `-`. At 2026-10-25 02:49:20.307 UTC, `/usr/bin/dash` ran `/bin/sh -c /tmp/flowise-healthcheck &amp` as `lkadmin`, with unresolved parent PID 549. A Syslog search for the implant name and a parent-process search returned no matching rows in their respective windows.

**Interpret it.** Cron-based persistence is strongly supported by the sequence (high confidence) and is the accepted case verdict. The post-reboot shell is an attempt to relaunch, not proof that the binary executed successfully or re-established C2. Removing an implant process alone would not address its launch mechanism.

**Limit.** The installed crontab text, including an exact @reboot directive, is not captured. The debrief supplies the CRON-session and early-boot parent explanation. A complete absence of post-reboot C2 was not independently tested in our saved query set.

**Evidence:** [CAP-28](../evidence/CAP-28_A-29_F9_post-reboot-shell-attempt.webp) · [CAP-29](../evidence/CAP-29_A-31_F9_crontab-persistence.webp)

**Queries:** [A-28](../hunting-queries/A-28_post-reboot-syslog-search.kql) · [A-29](../hunting-queries/A-29_post-reboot-process-attempt.kql) · [A-30](../hunting-queries/A-30_parent-process-search.kql) · [A-31](../hunting-queries/A-31_crontab-persistence.kql)

**Research:** [R10](../docs/references.md#r10)

<a id="f10"></a>

## F10 — Bash history was targeted outside the log-deletion rule’s scope

**State it.** A Bash process on `lk-pg01` created `/home/deploy/.bash_history` late in the attacker’s activity.

**Show it.** Sysmon Event ID 11 records `/usr/bin/bash`, user `deploy`, PID 625858, creating the file at 2026-10-23 02:30:24.114 UTC. Searches for a history-bearing process command, a deletion event and a file-integrity event returned no matches in the tested windows. The successful pivot was Bash file creation under `/home/`.

**Interpret it.** The target and timing support attempted history cleanup (moderate confidence from retained telemetry). The case debrief identifies a cat /dev/null redirection. The saved creation event is not, by itself, proof that an existing history file was erased or that the new file had zero bytes.

**Limit.** File contents, size and the redirection are not present in the retained result. The case rule PW-LARK-0009 is described as watching /var/log, so this home-directory artifact falls outside that stated coverage. That rule configuration was not separately exported.

**Evidence:** [CAP-44](../evidence/CAP-44_A-45_F10_bash-history-file-creation.webp)

**Queries:** [A-45](../hunting-queries/A-45_bash-history-file-creation.kql)

<a id="f11"></a>

## F11 — Two shell-rule alerts attributed implant activity to Flowise

**State it.** Only one of three PW-LARK-0001 alerts had the real Flowise Node.js process as the immediate parent of the flagged process.

**Show it.** Joining alert process-command entities to Sysmon within the alert windows maps the 22:52:39 UTC shell to `/usr/bin/node`, PID 513067. The other matched events, at 01:33:27 and 02:27:55 UTC on 23 October, have `/tmp/flowise-healthcheck` parents, PIDs 521597 and 522978, and Perl wrapper children. StartTime and EndTime required conversion from strings before comparison.

**Interpret it.** The alerts describe suspicious activity but are wrong about application parentage in two of three cases. This is an attribution defect, not evidence that those two activities were benign. A tighter detector should verify the parent executable and application identity, with separate coverage for implant-spawned commands.

**Limit.** The original rule text was not exported. The debrief explains a loose flowise match in the parent command line; our independent evidence establishes the mismatch without proving the precise implementation. Exact-command joins can be ambiguous across repeated executions, so the host and rule-window restrictions matter.

**Evidence:** [CAP-41](../evidence/CAP-41_A-43_F11_shell-rule-alerts.webp) · [CAP-42](../evidence/CAP-42_A-43_F11_expanded-process-entity.webp) · [CAP-43](../evidence/CAP-43_A-44_F11_alert-parent-process-correlation.webp)

**Queries:** [A-43](../hunting-queries/A-43_shell-rule-alerts.kql) · [A-44](../hunting-queries/A-44_alert-parent-process-correlation.kql)

<a id="f12"></a>

## F12 — Terminal artifacts favor a human operator, not an autonomous-agent claim

**State it.** The first retained terminal-paste artifact on `lk-pg01` occurs at 2026-10-23 02:19:51.525 UTC under `deploy`.

**Show it.** A Python command-not-found invocation contains the collector’s literal `&#27[200~` marker before chmod. Snap command-advice processes repeat it at 02:19:51.609 and 02:19:53.357 UTC. Earlier evidence shows dependency troubleshooting, repeated sudo attempts and a change from pg_dump to psql.

**Interpret it.** Human-operated activity is the best-supported assessment (moderate confidence). The paste artifact and troubleshooting support a person using an interactive terminal and automated tooling. Flowise is the compromised AI platform; its presence is not evidence that an AI agent conducted the intrusion.

**Limit.** Terminal automation could imitate interactive input. No attacker-side agent log, model transcript or operator identity was available. Whether AI assisted with planning, command generation or research cannot be determined from these records.

**Evidence:** [CAP-17](../evidence/CAP-17_A-17_F3_node-pg-dependency-search.webp) · [CAP-31](../evidence/CAP-31_A-33_F5_client-projects-export-paths.webp) · [CAP-45](../evidence/CAP-45_A-46_F12_terminal-paste-artefact.webp)

**Queries:** [A-17](../hunting-queries/A-17_missing-library-search.kql) · [A-33](../hunting-queries/A-33_client-projects-export-paths.kql) · [A-46](../hunting-queries/A-46_terminal-paste-artefact.kql)
