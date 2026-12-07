# Operation SILKLOOM: Threat Hunt

**A compromised AI application. Two Linux hosts. A storage key used outside the estate in 82 seconds.**

A Microsoft Sentinel investigation by **Colby Hinchy**, completed on 6 December 2026 in the LOG(N) Pacific cyber range. I followed the evidence from Flowise exploitation to root execution, SSH lateral movement, an internal C2 relay and 55 external document downloads. This is a simulated case, not a claim of responding to a production incident.

[Impact, root cause and response](docs/response-and-recommendations.md) · [Word report](report/SILKLOOM_Threat_Hunt_Report.docx) · [Findings](investigation/findings.md) · [Evidence](evidence/MANIFEST.md)

## Investigation Overview

| Question | Finding |
|---|---|
| **Impact** | Two Linux hosts were compromised. Root execution was observed on lk-flow01; deploy-level implant execution and SSH access were observed on lk-pg01. [F1–F6](investigation/findings.md) |
| **Initial access** | Repeated Flowise reset/login requests were followed by a Flowise-parented shell and a CustomMCP request. The chain is consistent with the case’s CVE-2025-58434 / CVE-2025-59528 attribution. [F1](investigation/findings.md#f1) |
| **Client data** | Azure Storage recorded **55 successful reads of 55 distinct blobs** from client-documents by the external attacker source. The database COPY targeted a local CSV; its external transfer is not established. [F5](investigation/findings.md#f5), [F8](investigation/findings.md#f8) |
| **Timing** | The first external account-key request followed the root credential-read command by **82 seconds**. The principal implant produced **5,904 initiated C2 records**, averaging about **30 seconds** apart over more than 48 hours. [F7–F8](investigation/findings.md#f7) |
| **Persistence** | Crontab activity preceded a post-reboot shell attempt to start the implant. That attempt does not prove a successful implant restart. [F9](investigation/findings.md#f9) |
| **Detection quality** | Only **one of three** AI-shell alerts had the real Flowise process as parent. The other two attributed implant activity to the application. [F11](investigation/findings.md#f11) |
| **Operator assessment** | Likely human-operated, **moderate confidence**. Terminal paste artifacts and troubleshooting support the judgment; AI assistance remains unknown. [F12](investigation/findings.md#f12) |
| **Response priority** | Isolate both hosts and revoke compromised key1 and attacker SSH access. Replace legitimate key1-dependent authorization in parallel; do not postpone revocation to preserve the old SAS. This is a recommendation, not an action performed in the hunt. [Response plan](docs/response-and-recommendations.md) |

The main hunt window was **22 October 21:00 to 23 October 04:00 UTC**, with baseline and follow-through telemetry from **18–25 October 2026**. The last visible event is not treated as the end of attacker access.

## Detection Engineering

| Rule | Catches | Data source | Status | Main tuning caveat |
|---|---|---|---|---|
| [S-D1](detections/S-D1_flowise_child_shell.kql) | Real Flowise Node.js parent spawning a shell/interpreter | Process events | **Proposed** | Legitimate custom tools; missing-parent coverage |
| [S-D2](detections/S-D2_root_node_sensitive_execution.kql) | Root Node.js targeting a temporary script or environment file | Process events | **Proposed** | Administrative automation can match |
| [S-D3](detections/S-D3_temporary_binary_network.kql) | Network activity from temporary-location binaries | Network events | **Proposed** | Installers, diagnostics and duplicate records |
| [S-D4](detections/S-D4_reporting_role_remote_authentication.kql) | Reporting role used from an unexpected remote source | PostgreSQL | **Proposed** | Maintain the source baseline; bounded PID joins |
| [S-D5](detections/S-D5_external_storage_account_key.kql) | Successful non-private/unparsed-source AccountKey access | Storage service | **Proposed** | Approved external clients and IPv6 parsing |

These five candidates were written after the investigation and **have not been executed, backtested or deployed**. They are separate from the 46 saved queries actually used in the hunt. [Test plan and limitations](detections/README.md).

## Attack Chain Analysis

```mermaid
flowchart LR
    A["Flowise reset/login abuse · F1"] --> B["Application shell and callbacks · F1–F2"]
    B --> C["Environment and root Node.js access · F3"]
    C --> D["Credential-store query · F3"]
    B --> E["SSH and SFTP implant delivery · F4"]
    E --> F["Reporting-role access / CSV collection · F5"]
    E --> G["SSH to database host · F6"]
    G --> H["Database implants → internal relay · F6"]
    E --> I["External C2 and crontab activity · F7 / F9"]
    C --> J["Storage credential targeted · F8"]
    J --> K["External key use → 55 blob reads · F8"]
```

The most useful pivots were separating a legitimate sysstat deletion from later history-file activity, checking the real parent behind the AI-shell alert, distinguishing a requested database export from proven external cloud retrieval, and correlating the storage key across AccountKey and SAS authentication. [What I ruled out](investigation/what-i-ruled-out.md).

## How I investigated

1. **Triage:** checked Azure administration, the sysstat deletion and the authorized_keys alert against underlying events.
2. **Execution:** correlated nginx, process ancestry and network callbacks; decoded the Python payload without running it.
3. **Credentials and movement:** traced root execution, database queries, SSH authentication and SFTP file creation.
4. **Collection:** compared pg_dump and COPY activity, then counted distinct successful cloud object reads.
5. **Judgment:** tested baseline automation, persistence, alert misattribution, history-file activity and operator style.

[Timeline](investigation/timeline.md) · [Scope and method](docs/scope-and-method.md) · [ATT&CK](mitre/attack-mapping.md) · [Query library](hunting-queries/README.md)

## Evidence and query navigation

Every capture links to the original KQL and its associated finding or ruled-out lead in the [evidence manifest](evidence/MANIFEST.md). For example, [CAP-07](evidence/CAP-07_A-07_F1_flowise-shell-process.webp) records Flowise launching a shell; [A-07](hunting-queries/A-07_flowise-shell-process.kql) is the corresponding query, and [F1](investigation/findings.md#f1) explains the finding.

## Repository structure

| Path | Contents |
|---|---|
| `report/` | Formal threat hunt report |
| `investigation/` | Findings, UTC timeline, evidence gaps, ruled-out leads and human/agent assessment |
| `docs/` | Overview, scope, impact/root cause/response and public technical references |
| `detections/` | Five proposed KQL detection candidates and a test plan; no production validation claimed |
| `hunting-queries/` | 46 original investigation queries and their index |
| `evidence/` | 45 original query/result captures, linked query/finding IDs and SHA-256 manifest |
| `mitre/` | Evidence-graded ATT&CK mapping, including claims not established |

## Skills demonstrated

KQL · Microsoft Sentinel · Linux process/network analysis · PostgreSQL session correlation · Azure Storage investigation · Alert validation · Baseline analysis · Evidence handling · Detection design with explicit validation status

## AI disclosure

ChatGPT assisted with query development, public-source research, interpretation and drafting. I ran the investigation queries in the range and supplied the result screenshots and selected exports. The write-up distinguishes those results from case-debrief context and analyst assessments. The five proposed detection rules have not been backtested or deployed.

## License

No new license has been assigned to this package. Source captures retain their original provenance. See [references](docs/references.md).
