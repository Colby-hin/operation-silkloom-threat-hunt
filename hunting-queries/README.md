# Hunting queries

46 saved investigation queries, indexed in investigative order. Each query retains its original KQL. The capture column links directly to the screenshot of the executed query and results; two negative searches are retained without screenshots. Proposed detections are separate.

| Query | Purpose | Finding / use | Evidence capture | Status |
|---|---|---|---|---|
| [A-01](A-01_azure-administrative-activity.kql) | Azure administrative activity | Triage / baseline | [CAP-01](../evidence/CAP-01_A-01_R1_azure-runcommand-caller.webp) | Executed; retained result evidence |
| [A-02](A-02_file-deletion.kql) | File deletion | Triage / baseline | [CAP-02](../evidence/CAP-02_A-02_R2_sysstat-log-deletion.webp) | Executed; retained result evidence |
| [A-03](A-03_deletion-process-correlation.kql) | Deletion process correlation | Triage / baseline | [CAP-03](../evidence/CAP-03_A-03_R2_rm-parent-xargs.webp) | Executed; retained result evidence |
| [A-04](A-04_sysstat-process-chain.kql) | Sysstat process chain | Triage / baseline | [CAP-04](../evidence/CAP-04_A-04_R2_sysstat-sa2-process-chain.webp) | Executed; retained result evidence |
| [A-05](A-05_ssh-file-creation.kql) | Ssh file creation | Triage / baseline | [CAP-05](../evidence/CAP-05_A-05_R3_ssh-known-hosts.webp) | Executed; retained result evidence |
| [A-06](A-06_nginx-password-reset-login.kql) | Nginx password reset login | F1 | [CAP-06](../evidence/CAP-06_A-06_F1_nginx-password-reset-login.webp) | Executed; retained result evidence |
| [A-07](A-07_flowise-shell-process.kql) | Flowise shell process | F1 | [CAP-07](../evidence/CAP-07_A-07_F1_flowise-shell-process.webp) | Executed; retained result evidence |
| [A-08](A-08_nginx-custommcp-499.kql) | Nginx custommcp 499 | F1 | [CAP-08](../evidence/CAP-08_A-08_F1_nginx-custommcp-499.webp) | Executed; retained result evidence |
| [A-09](A-09_second-callback.kql) | Second callback | F2 | [CAP-09](../evidence/CAP-09_A-09_F2_netcat-second-callback.webp) | Executed; retained result evidence |
| [A-10](A-10_python-payload-discovery.kql) | Python payload discovery | F2 | [CAP-10](../evidence/CAP-10_A-10_F2_python-encoded-command.webp) | Executed; retained result evidence |
| [A-11](A-11_python-payload-decode.kql) | Python payload decode | F2 | [CAP-11](../evidence/CAP-11_A-11_F2_python-decoded-payload.webp) | Executed; retained result evidence |
| [A-12](A-12_python-shell-binary.kql) | Python shell binary | F2 | [CAP-12](../evidence/CAP-12_A-12_F2_python-shell-binary.webp) | Executed; retained result evidence |
| [A-13](A-13_process-environment-read.kql) | Process environment read | F3 | [CAP-13](../evidence/CAP-13_A-13_F3_process-environment-read.webp) | Executed; retained result evidence |
| [A-14](A-14_flowise-process-identity.kql) | Flowise process identity | F3 | [CAP-14](../evidence/CAP-14_A-14_F3_flowise-process-identity.webp) | Executed; retained result evidence |
| [A-15](A-15_sudo-execution.kql) | Sudo execution | F3 | [CAP-15](../evidence/CAP-15_A-15_F3_sudo-privilege-escalation.webp) | Executed; retained result evidence |
| [A-16](A-16_root-script-execution.kql) | Root script execution | F3 | [CAP-16](../evidence/CAP-16_A-16_F3_root-script-execution.webp) | Executed; retained result evidence |
| [A-17](A-17_missing-library-search.kql) | Missing library search | F3, F12 | [CAP-17](../evidence/CAP-17_A-17_F3_node-pg-dependency-search.webp) | Executed; retained result evidence |
| [A-18](A-18_postgres-credential-store-query.kql) | Postgres credential store query | F3 | [CAP-18](../evidence/CAP-18_A-18_F3_postgres-credential-store-query.webp) | Executed; retained result evidence |
| [A-19](A-19_root-storage-credential-file.kql) | Root storage credential file | F8 | [CAP-19](../evidence/CAP-19_A-19_F8_root-storage-credential-file.webp) | Executed; retained result evidence |
| [A-20](A-20_ssh-publickey-authentication.kql) | Ssh publickey authentication | F4 | [CAP-20](../evidence/CAP-20_A-20_F4_ssh-publickey-authentication.webp) | Executed; retained result evidence |
| [A-21](A-21_ssh-fingerprint-extracted.kql) | Ssh fingerprint extracted | F4 | [CAP-21](../evidence/CAP-21_A-21_F4_ssh-fingerprint-extracted.webp) | Executed; retained result evidence |
| [A-22](A-22_sftp-implant-delivery.kql) | Sftp implant delivery | F4 | [CAP-22](../evidence/CAP-22_A-22_F4_sftp-implant-delivery.webp) | Executed; retained result evidence |
| [A-23](A-23_database-host-ssh-logins.kql) | Database host ssh logins | F6 | [CAP-23](../evidence/CAP-23_A-23_F6_database-host-ssh-logins.webp) | Executed; retained result evidence |
| [A-24](A-24_implant-c2-process.kql) | Implant c2 process | F7 | [CAP-24](../evidence/CAP-24_A-24_F7_implant-c2-process.webp) | Executed; retained result evidence |
| [A-25](A-25_implant-beacon-interval.kql) | Implant beacon interval | F7 | [CAP-25](../evidence/CAP-25_A-25_F7_implant-beacon-interval.webp) | Executed; retained result evidence |
| [A-26](A-26_database-implant-internal-pivot.kql) | Database implant internal pivot | F6 | [CAP-26](../evidence/CAP-26_A-26_F6_database-implant-internal-pivot.webp) | Executed; retained result evidence |
| [A-27](A-27_database-implant-first-launch.kql) | Database implant first launch | F6 | [CAP-27](../evidence/CAP-27_A-27_F6_database-implant-first-launch.webp) | Executed; retained result evidence |
| [A-28](A-28_post-reboot-syslog-search.kql) | Post reboot syslog search | F9 | — | Executed; no matching rows |
| [A-29](A-29_post-reboot-process-attempt.kql) | Post reboot process attempt | F9 | [CAP-28](../evidence/CAP-28_A-29_F9_post-reboot-shell-attempt.webp) | Executed; retained result evidence |
| [A-30](A-30_parent-process-search.kql) | Parent process search | F9 | — | Executed; no matching rows |
| [A-31](A-31_crontab-persistence.kql) | Crontab persistence | F9 | [CAP-29](../evidence/CAP-29_A-31_F9_crontab-persistence.webp) | Executed; retained result evidence |
| [A-32](A-32_client-projects-collection-attempts.kql) | Client projects collection attempts | F5 | [CAP-30](../evidence/CAP-30_A-32_F5_client-projects-collection-attempts.webp) | Executed; retained result evidence |
| [A-33](A-33_client-projects-export-paths.kql) | Client projects export paths | F5, F12 | [CAP-31](../evidence/CAP-31_A-33_F5_client-projects-export-paths.webp) | Executed; retained result evidence |
| [A-34](A-34_postgres-export-comparison.kql) | Postgres export comparison | F5 | [CAP-32](../evidence/CAP-32_A-34_F5_postgres-export-comparison.webp) | Executed; retained result evidence |
| [A-35](A-35_app-reader-authentication.kql) | App reader authentication | F5 | [CAP-33](../evidence/CAP-33_A-35_F5_app-reader-authentication.webp) | Executed; retained result evidence |
| [A-36](A-36_app-reader-source-correlation.kql) | App reader source correlation | F5 | [CAP-34](../evidence/CAP-34_A-36_F5_app-reader-source-correlation.webp) | Executed; retained result evidence |
| [A-37](A-37_storage-download-source-baseline.kql) | Storage download source baseline | F8 | [CAP-35](../evidence/CAP-35_A-37_F8_storage-download-source-baseline.webp) | Executed; retained result evidence |
| [A-38](A-38_storage-unique-blob-count.kql) | Storage unique blob count | F8 | [CAP-36](../evidence/CAP-36_A-38_F8_storage-unique-blob-count.webp) | Executed; retained result evidence |
| [A-39](A-39_storage-container-blob-count.kql) | Storage container blob count | F8 | [CAP-37](../evidence/CAP-37_A-39_F8_storage-container-blob-count.webp) | Executed; retained result evidence |
| [A-40](A-40_storage-signing-key-blast-radius.kql) | Storage signing key blast radius | F8 | [CAP-38](../evidence/CAP-38_A-40_F8_storage-signing-key-blast-radius.webp) | Executed; retained result evidence |
| [A-41](A-41_document-fetcher-baseline.kql) | Document fetcher baseline | Triage / baseline | [CAP-39](../evidence/CAP-39_A-41_R4_document-fetcher-baseline.webp) | Executed; retained result evidence |
| [A-42](A-42_storage-key-first-use.kql) | Storage key first use | F8 | [CAP-40](../evidence/CAP-40_A-42_F8_storage-key-first-use.webp) | Executed; retained result evidence |
| [A-43](A-43_shell-rule-alerts.kql) | Shell rule alerts | F11 | [CAP-41](../evidence/CAP-41_A-43_F11_shell-rule-alerts.webp) · [CAP-42](../evidence/CAP-42_A-43_F11_expanded-process-entity.webp) | Executed; retained result evidence |
| [A-44](A-44_alert-parent-process-correlation.kql) | Alert parent process correlation | F11 | [CAP-43](../evidence/CAP-43_A-44_F11_alert-parent-process-correlation.webp) | Executed; retained result evidence |
| [A-45](A-45_bash-history-file-creation.kql) | Bash history file creation | F10 | [CAP-44](../evidence/CAP-44_A-45_F10_bash-history-file-creation.webp) | Executed; retained result evidence |
| [A-46](A-46_terminal-paste-artefact.kql) | Terminal paste artefact | F12 | [CAP-45](../evidence/CAP-45_A-46_F12_terminal-paste-artefact.webp) | Executed; retained result evidence |

## Reproduction notes

The schema is specific to the Larkfield custom tables. Set the workspace time selector to allow the event-time range in the query. Use OriginalTime rather than ingestion time. Replaying against a different environment requires schema and time-range adaptation.

A-36 filters the right-hand connection rows to 10.8.0.10, so the source correlation is valid, but projects the empty left-side ClientHost. The proposed S-D4 detector uses an explicit SourceIP alias; it is not substituted into this historical query.

A-44 includes the corrected datetime conversions for alert lookback boundaries. It matches commands inside a bounded window; repeated identical commands can still require additional identity checks.

A-25 counts initiated network records and calculates the mean interval from the span divided by count minus one. It does not establish a fixed beacon setting. A-38 and A-39 use two-stage grouping for an exact distinct-object count rather than an approximate dcount.

A-42 deliberately uses the root credential-read timestamp already established in CAP-19. It is a cross-source calculation with an evidence-derived constant, not a dynamic join. The source capture remains necessary to support that constant.
