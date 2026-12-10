# Scope, method and evidence handling

## Scope

| Item | Scope |
|---|---|
| Operation | SILKLOOM |
| Environment | Larkfield Consulting, LOG(N) Pacific Cyber Range |
| Workspace | LAW-HuntPractice, Microsoft Sentinel |
| Hunt window | 2026-10-22 21:00:00 to 2026-10-25 23:59:59 UTC |
| Baseline window | 2026-10-18 00:00:00 to 2026-10-22 20:59:59 UTC |
| Initial triage window | 2026-10-22 21:00:00 to 2026-10-23 04:00:00 UTC |
| Application host | `lk-flow01` (10.8.0.10), Flowise 3.0.4 behind nginx on Ubuntu 22.04 |
| Database host | `lk-pg01` (10.8.0.20), PostgreSQL 16 |
| Databases | `flowise` and `larkfield_clients` |
| Cloud storage | `caldermoordocs`, `client-documents` container |
| Coverage limitation | `lk-ops01` (10.8.0.30) lacks endpoint monitoring. Network-side investigation remains pending. |

**Hypothesis:** Exploitation of the internet-facing Flowise application enabled credential access, lateral movement to the PostgreSQL host and unauthorized collection of client data.

### ABLE Framework

| Element | Definition |
|---|---|
| Actor | Unattributed threat actor |
| Behavior | Application exploitation, privilege escalation, credential access, lateral movement, command and control, and data collection |
| Location | Application server, database server and Azure Storage |
| Evidence | Process, network, file, authentication, database, cloud and alert telemetry |

## Investigative path

1. Validated administrative activity, sysstat maintenance and SSH-related alerts against underlying telemetry.
2. Correlated password-reset and login requests with Flowise-parented shell execution and external callbacks.
3. Decoded the Python payload through static analysis and traced privilege escalation and credential access.
4. Investigated SSH authentication, SFTP implant delivery and lateral movement between the compromised hosts.
5. Examined database authentication, export commands and associated SQL statements.
6. Analyzed implant communication, internal relay activity and external C2 beacon intervals.
7. Confirmed external retrieval of 55 distinct client documents and identified the compromised storage signing key.
8. Investigated persistence, command-history activity, detection misattribution and operator behavior.

## Telemetry used and limitations

Coverage confidence reflects the usefulness of each telemetry source within the investigation.

| Data source | Coverage | Confidence | Limitation |
|---|---|---|---|
| `LarkfieldSysmonProcess_CL` | Process execution, accounts and process ancestry | High | Missing parent metadata and command output |
| `LarkfieldSysmonNetwork_CL` | Process-linked connections and communication intervals | Moderate | Ambiguous connection direction and duplicate records |
| `LarkfieldSysmonFile_CL` | File creation and deletion | Moderate | Limited visibility into file reads and existing-file modifications |
| `LarkfieldSyslog_CL` | nginx requests, SSH authentication and system activity | High | HTTP response bodies unavailable |
| `LarkfieldPostgres_CL` | Database authentication and SQL statements | High | Whole-second timestamps and separate session records |
| `LarkfieldStorageBlob_CL` | Storage operations, object retrieval and authentication | High | Object contents and total inventory unavailable |
| `LarkfieldAzureActivity_CL` | Administrative and control-plane activity | High | Limited visibility into underlying process execution |
| `LarkfieldSecurityAlert_CL` | Detection alerts and associated entities | Moderate | Alert generation time differs from execution time |
| `LarkfieldFileIntegrity_CL` | File integrity monitoring | Low | Coverage of the investigated history file remains unestablished |

## Workspace scoping

Queries use Larkfield-specific custom tables with explicit host, account, storage and time filters. The complete telemetry window covers 18–25 October 2026.

## Handling rules carried through the hunt

- All event timestamps use `OriginalTime` and UTC.
- Original commands and query results are preserved as recorded.
- Process identifiers are correlated using host identity and bounded time windows.
- PostgreSQL authentication and connection records are correlated using backend process identifiers and timestamps.
- Alert descriptions are validated against underlying telemetry.
- Network event counts are distinguished from unique sessions.
- Storage requests are grouped by object key to establish distinct document retrievals.
- Confidence ratings apply to analytical assessments rather than recorded facts.

## Evidence preservation

The investigation contains 46 original KQL hunting queries and 45 query-result screenshots. Evidence captures are indexed by capture ID, associated query, finding and SHA-256 hash.

## Related documentation

- [Investigation findings](../investigation/findings.md)
- [UTC timeline](../investigation/timeline.md)
- [Evidence and detection gaps](../investigation/gaps.md)
- [Evidence manifest](../evidence/MANIFEST.md)
- [Hunting queries](../hunting-queries/)
- [Full threat hunt report](../report/)
