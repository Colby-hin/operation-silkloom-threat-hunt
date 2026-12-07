# What I ruled out

R- entries are look-alikes or overstated alerts. N- entries are bounded negative searches. AH- entries are alternative explanations. None means that the whole environment is clean.

## R-: look-alike activity and overstated outcomes

| ID | Lead | What the evidence supports | Evidence |
|---|---|---|---|
| R1 | Pre-incident administrative activity | Azure Activity identifies it.admin@larkfield.local as the Run Command caller. The case explains the related maintenance alerts. This does not make every later Run Command event benign by default. | CAP-01 |
| R2 | Log-deletion alert on lk-pg01 | sa2 → xargs → rm removed an old sysstat file after a retention search. This is a benign positive, not the attacker’s history cleanup. | CAP-02–CAP-04 |
| R3 | Alert alleging authorized_keys creation | The underlying file event shows /usr/bin/ssh creating deploy’s known_hosts. It does not establish that all SSH activity was benign or exclude changes to an existing key file. | CAP-05 |
| R4 | Frequent root curl reads from the storage account | Baseline document requests use `-o /dev/null` and print an HTTP status. The behavior predates the intrusion; it is assessed as the routine document fetcher. It is distinct from external AccountKey downloads. | CAP-39, CAP-35 |
| R5 | Two successful client-table dump files | The SQL-file command is an attempt; reviewed PostgreSQL records do not show its table export. The CSV command and matching COPY are the supported collection path. The debrief reports the SQL utility’s version mismatch and CSV creation. | CAP-31–CAP-32 |
| R6 | All three PW-LARK-0001 alerts prove Flowise spawned a process | Only one has the Flowise Node.js parent. The other two have an implant parent; they remain suspicious for a different reason. | CAP-43 |

## N-: negative searches and their boundaries

| ID | Search actually performed | Result | Meaning |
|---|---|---|---|
| N1 | lk-flow01 Syslog containing flowise-healthcheck, 25 October 02:45–03:00 UTC | No matching rows | That string was absent from that query’s messages; process telemetry still shows the launch attempt. A-28. |
| N2 | lk-flow01 process creation for PID 549 or an image ending /cron, 25 October 02:45–02:49:21 UTC | No matching rows | The parent was unresolved in this process window. It does not show that cron was absent. A-30. |
| N3 | lk-pg01 process command containing history, 23 October 01:35–04:00 UTC | No matching rows | A shell can perform a write without a separately logged command line naming the destination. |
| N4 | lk-pg01 Event ID 23 deletion of a history path, 22 October 21:00–26 October 00:00 UTC | No matching rows | No matching deletion, not no history manipulation. A later Event ID 11 search found the file. |
| N5 | lk-pg01 monitored file-integrity paths/names containing history in the same extended window | No matching rows | Coverage of that file was not established. This is not evidence that the file was unchanged. |

Only useful query/result captures are in the evidence folder. Syntax-error and empty-grid images are not included. The two retained negative-query files document the reboot investigation without turning the final report into a troubleshooting transcript.

## AH-: alternatives checked

| ID | Alternative | Assessment |
|---|---|---|
| AH1 | CustomMCP returned 499, so exploitation failed | Rejected: a Flowise-parented shell and its callback are independently recorded. F1–F2. |
| AH2 | Root curl traffic proves document theft | Rejected for the recurring fetcher pattern: response bodies go to /dev/null and the behavior predates the attack. F8 / R4. |
| AH3 | Different authentication methods mean different underlying storage keys | Rejected: AccountKey and SAS records name the same key1 identifier. F8. |
| AH4 | Network silence at the database host’s external edge disproves C2 | Not supported: reviewed implants connect to the compromised application host on port 1234. Exact forwarding is assessed, not directly decoded. F6. |
| AH5 | A compromised AI application proves an AI-operated attack | Rejected: the target’s purpose is not actor attribution. Terminal artifacts favor human operation, with AI assistance unresolved. F12. |
| AH6 | The post-reboot shell proves the implant and C2 survived | Not established: the observed shell is a launch attempt, not a successful implant start or network recovery. F9. |
