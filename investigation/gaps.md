# Evidence gaps and detection gaps

The observations are strong enough to establish compromise without claiming that every action, credential or outcome is visible. The following boundaries apply to the findings.

## G-: evidence gaps

| ID | What is missing or limited | Consequence |
|---|---|---|
| G1 | HTTP bodies, reset tokens and authenticated Flowise session details | F1’s exact account-takeover mechanism is correlated with public research and the case debrief, not a recovered token. |
| G2 | Command stdout and plaintext credential output | Environment access and credential-table queries do not identify every exposed or decrypted secret. F3, F8. |
| G3 | Source of the working app_reader password | Earlier file access, environment access and credential-store activity are candidates; none is proven as the source. F5. |
| G4 | CSV contents, final size and transfer off the host | Local collection is supported; external exfiltration of client_projects is not established by the retained captures. F5. |
| G5 | Installed SSH-key entry and key-file provenance | Successful public-key use is observed. A newly appended authorized_keys entry is not independently established. F4, F6. |
| G6 | Complete process parentage and immutable identifiers in every capture | Some parents are '-', and PIDs can be reused. Correlation is restricted by host, time and available process context. F3, F9, F11. |
| G7 | Crontab stdin contents and successful post-reboot implant execution | Cron persistence is assessed; the exact scheduling line and restored C2 are not proven. F9. |
| G8 | Network contents, full protocol evidence and fully deduplicated sessions | Do not call port 4443 mTLS, equate all event counts with unique sessions, or treat SourcePort 0 / Initiated=false rows as reliable direction evidence. F6, F7. |
| G9 | File contents and size for .bash_history | Event ID 11 identifies the targeted path; it does not prove existing history was erased. F10. |
| G10 | Attacker identity, AI transcript and operator-side records | Human operation is an assessment, not personal attribution or proof that no AI assistance occurred. F12. |
| G11 | Endpoint telemetry from lk-ops01 | The briefing explicitly places this host outside endpoint onboarding. No clean or compromised verdict is made for it. |
| G12 | Full storage object contents, all dependent SAS users and contents of caldermoor.env | The 55 unique downloads are established. Total data volume, every dependent workload and the safety of key2 are not. F8. |
| G13 | Complete response verification and final eradication state | The hunt did not perform containment. A reboot and an end to one event sequence do not establish a clean environment. |

## D-: detection gaps demonstrated or indicated

| ID | Issue | Evidence | Improvement |
|---|---|---|---|
| D-G1 | Two of three AI-shell alerts named the wrong parent application | CAP-43 shows implant parents rather than Node.js | Verify parent executable and application identity; retain separate coverage for implant-spawned commands. |
| D-G2 | The stated /var/log deletion rule does not cover home-directory history | CAP-44; rule scope supplied by the case | Cover history-file access/creation/change and shell context; do not equate a normal history save with wiping. |
| D-G3 | Exact implant-name Syslog search missed the post-reboot attempt | CAP-28 process evidence after a negative Syslog search | Correlate task installation, CRON sessions and process starts; avoid name-only message searches. |
| D-G4 | External cloud credential use is visible at the service, not necessarily the stolen-key host | CAP-19 and CAP-40 establish an 82-second interval | Alert on unusual external AccountKey use as well as on local credential access. |
| D-G5 | Agentless malware detection time can lag execution | CAP-27 versus the later alert time reported in the debrief | Use process and network telemetry for execution time; do not use scan time as infection time. |

The replacement detections in `../detections/` are proposals. The existing investigation results do not constitute a backtest of newly written rules.
