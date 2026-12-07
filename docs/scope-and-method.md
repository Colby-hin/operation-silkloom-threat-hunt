# Scope, method and evidence handling

## Scope

| Item | Scope used |
|---|---|
| Exercise | Operation SILKLOOM, LOG(N) Pacific; Larkfield Consulting is the case environment |
| Workspace | LAW-HuntPractice, Microsoft Sentinel |
| Initial window | 2026-10-22 21:00:00 to 2026-10-23 04:00:00 UTC |
| Baseline and follow-through | Available telemetry from 18–25 October 2026; queries use an upper bound of 26 October 00:00 UTC where needed |
| Application host | lk-flow01, 10.8.0.10; briefing inventory: Flowise 3.0.4 behind nginx on Ubuntu 22.04 |
| Database host | lk-pg01, 10.8.0.20; briefing inventory: PostgreSQL 16, flowise and larkfield_clients databases |
| Cloud data | caldermoordocs storage account, client-documents container |
| Known blind spot | lk-ops01, 10.8.0.30, is not endpoint-onboarded in the briefing |

**Hypothesis:** the unusual external traffic on lk-flow01 was part of a compromise of Flowise that enabled credential access, movement to lk-pg01 and unauthorized access to client data. Administrative maintenance and ordinary document fetching were tested as competing explanations.

**ABLE:** Actor unattributed; behavior application exploitation, credential access and collection; location two Linux hosts and Azure Storage; evidence correlated process, network, file, authentication, database, storage and alert records.

## Investigative path

1. Triage administrative Run Command, sysstat deletion and the SSH-key alert against underlying activity.
2. Link reset/login requests, the CustomMCP route, a Flowise-parented shell and external callbacks.
3. Decode the Python payload as text; trace environment access, root Node.js execution and database queries.
4. Follow accepted SSH logins, SFTP writes and implant connections across the two hosts.
5. Separate the attempted SQL dump from the supported CSV collection path; establish app_reader’s source by backend PID and time.
6. Count distinct successful cloud object reads, identify key1 and measure the 82-second read-to-use interval.
7. Evaluate persistence, rule misattribution, history-file activity and the human/agent assessment without treating alert text as proof.

## Telemetry used and limitations

| Source | Used for | Important limit |
|---|---|---|
| LarkfieldSysmonProcess_CL | Execution, user, command, ancestry | No general command stdout; lost parents; shell built-ins may lack separate process events |
| LarkfieldSysmonNetwork_CL | Process-linked endpoints and timing | Duplicate/ambiguous records, SourcePort 0, direction anomalies, IPv4-mapped IPv6 |
| LarkfieldSysmonFile_CL | File creation and deletion | Creation does not establish overwrite/truncation of an existing file; contents not recorded |
| LarkfieldSyslog_CL | nginx requests and sshd logins | HTML escaping and missing semicolons; nginx records a completed/abandoned request later than execution can occur |
| LarkfieldPostgres_CL | Authentication, session source, SQL | Whole-second timestamps; source and account may be on separate rows; multiline statements can split |
| LarkfieldStorageBlob_CL | Direct service requests, objects, signing credential | Endpoint logs alone do not cover external use; count objects separately from requests |
| LarkfieldAzureActivity_CL | Run Command caller | Management-plane caller is not proof that all underlying activity is legitimate |
| LarkfieldSecurityAlert_CL | Rule evidence and attribution | Generation time differs from event time; StartTime/EndTime may be strings and describe a lookback |
| LarkfieldFileIntegrity_CL | Tested for history-file changes | No matching row; monitored coverage of that file was not established |

## Handling rules carried through the hunt

Use OriginalTime for event windows. Preserve commands as logged: semicolons were removed from Sysmon/syslog fields by the collector, including HTML escape endings; do not silently repair evidence text. Pair process IDs with a host and a bounded time, or use ProcessGuid where available. Join PostgreSQL connection and authentication rows by backend PID within a tight time window. Treat command-line matches across an alert lookback as correlations, not guaranteed unique identifiers. Network event counts are not automatically unique sessions.

The retained package contains 45 query/result screenshots and 46 original KQL files. SHA-256 hashes were checked against the working archive. That check establishes file consistency, not a legal chain of custody or independent collection from the live workspace. The case briefing, data dictionaries and answer-confirmation screenshots are excluded from the repository.

**Source distinction:** findings cite query/result captures. Case-debrief-only details are labeled. Public advisories explain mechanisms and version ranges; they do not prove what happened in this environment. New detection logic is proposed and was not run in the workspace.
