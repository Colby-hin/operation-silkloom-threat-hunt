# Impact, root cause and response

This is a response plan derived from the hunt, not a record of containment performed by the analyst. The case includes later response activity; the retained evidence does not establish complete eradication. Findings F1–F12 are in [findings](../investigation/findings.md), with [gaps](../investigation/gaps.md) and a [UTC timeline](../investigation/timeline.md).

## 08 — Impact, dwell time and containment

| Question | Supported position |
|---|---|
| What was compromised? | Flowise on lk-flow01, root-level execution on that host, and deploy-level execution on lk-pg01. F1, F3, F6. |
| What left the environment? | The storage service records 55 successful external reads of 55 distinct blobs in client-documents. F8. |
| What was collected locally? | The client_projects COPY command targeted /tmp/.pg_cache.csv; full contents, size and transfer off the host were not captured. F5. |
| What secrets were at risk? | Flowise environment variables, its encrypted credential table, and the storage credential file. key1’s external use is observed; all decrypted outputs are not. F3, F8. |
| How long did C2 persist? | PID 522978 has 5,904 initiated network records over 48h34m54.93s, ending at 2026-10-25 02:46:59.382 UTC. This is an event span, not a proven continuous session. F7. |
| How quickly was the storage key used? | About 82 seconds from the root file-read command to the first external AccountKey operation. F8. |
| Was detection immediate? | The first reviewed Flowise-shell event preceded its associated PW-LARK-0001 alert by about 31m45s. No incident-wide MTTD is asserted. F11. |
| Is the estate clean? | Not established. A post-reboot launch attempt remained visible on 25 October; the hunt did not verify every host, account or persistence mechanism. F9, G11, G13. |

The collection of cloud documents and the attempted/table-directed collection on the hosts are separate impact statements. Do not convert “COPY requested” into a confirmed off-host database dump.

## 09 — Root cause and contributing conditions

**Application compromise.** The observed reset/login sequence and application-parented shell fit the documented password-reset disclosure and CustomMCP injection chain. The case identifies CVE-2025-58434 and CVE-2025-59528. The password-reset advisory includes versions through 3.0.5; the CustomMCP advisory lists 3.0.5 while Rapid7 documents a broader vulnerable range. The asset version and HTTP status alone are not sufficient attribution. [R1–R3](references.md#r1)

**Privilege and secret exposure.** lkadmin could start Node.js as root, and the root process was used against a script in /tmp and the storage credential file. The exact sudo policy was not captured. Storage account-key material accessible on the compromised host enabled use from an external system. [F3](../investigation/findings.md#f3), [F8](../investigation/findings.md#f8).

**Trust relationships.** Public-key access from the application host reached deploy on the database host. The reporting database role also accepted a connection from the compromised application host. These relationships expanded impact beyond the initially exposed service. [F5](../investigation/findings.md#f5), [F6](../investigation/findings.md#f6).

**Visibility and attribution.** The rule name overstated the parent process in two alerts. The stated log-deletion coverage omitted a home-directory history file, and a narrow Syslog search missed the post-reboot process attempt. [F9–F11](../investigation/findings.md#f9).

## 10 — Containment priorities

| Priority | Recommended action | Reason / dependency |
|---|---|---|
| Immediate | Isolate lk-flow01 and lk-pg01 from unnecessary ingress, egress and lateral paths; preserve forensic access through a controlled channel. | Two compromised hosts and an internal relay are evidenced. Blocking only the external C2 address does not remove the internal listening path. |
| Immediate, in parallel | Regenerate compromised storage key1 and monitor rejected/continued attempts. Coordinate replacement authorization for legitimate workloads. | The stolen key works outside the hosts. Do not leave it valid while waiting for the application repair. The document fetcher’s key1-signed SAS will also stop working. |
| Immediate | Revoke the attacker-associated SSH authorization, terminate related sessions and investigate key reuse on both hosts. | Account-key rotation does not remove SSH access. Preserve authorized_keys and session evidence before alteration. |
| Immediate | Preserve process/network exports, PostgreSQL logs, storage logs, alert entities, relevant scripts and scheduled-task configuration. | Capture the information needed to establish scope and response success before destructive cleanup. |
| After access is controlled | Rotate exposed database/application credentials and invalidate relevant application sessions through a trusted administration path. | New credentials must not be delivered back to an attacker-controlled process. Credential rotation is separate from rebuilding the hosts. |

Microsoft documents that regenerating an account key invalidates SAS signed with it. The dependency is directly supported for the fetcher in CAP-38; the range also names a reporting workflow, which needs its own verification. Use managed identities or user-delegation SAS where feasible. Do not assume key2 is safe without checking what the exposed credential file contained. [R4–R5](references.md#r4)

## 11 — Eradication

Rebuild the root-compromised application host from a trusted baseline. Investigate or rebuild the database host according to recovered implant scope. Remove the implant files, unauthorized SSH access and persistence configuration from trusted recovery tooling rather than relying on process termination alone. Examine user and system crontabs on both hosts, plus service units and other startup locations not exhausted by this hunt.

Repair the application vulnerabilities and reduce the exposed attack surface before restoring service. The advisories’ historical fix is 3.0.6 for the two identified flaws; this report does not prescribe that historical release as a currently supported target. Select a supported, fully patched release and validate the vulnerable routes are no longer exploitable. [R1–R3](references.md#r1)

Remove unnecessary privilege to run general-purpose interpreters as root. Separate application, reporting and deployment identities, and limit their permitted source hosts, database rights and SSH reach.

## 12 — Recovery and validation

| Required check | Evidence needed before declaring success |
|---|---|
| Hosts are trustworthy | Rebuild/forensic validation record and verified endpoint telemetry on both hosts. |
| Persistence is gone | Saved task configuration, removal evidence and clean restart observations; no unwanted implant launch attempt. |
| External and internal C2 are contained | Sustained network monitoring for the known destinations and broader suspicious behavior, not only a one-time process check. |
| Stolen credentials are unusable | Key-rotation/session-revocation records, controlled negative tests and absence of continued successful unauthorized use. |
| Business workloads still work | Valid document-fetcher and reporting requests using approved replacement authorization, with no dependence on the revoked key. |
| Data impact is bounded | Object inventory and sensitivity review for the 55 blobs; recovery of the CSV and relevant filesystem artifacts where available. |

These checks were not executed as part of this write-up. A final clean bill of health requires evidence beyond the last visible event.

## 13 — Lessons learned

The strongest conclusion came from combining different sources: endpoint execution exposed the credential-reading action, while storage-service logs exposed use of the key from outside the estate. Alert labels required verification; an accurate maliciousness verdict did not guarantee accurate process attribution. Normal root-level automation and genuine attacker activity coexisted on the same host and storage account.

The investigation also corrected its own paths: string timestamps needed conversion before the alert join; a displayed ClientHost remained empty after a join even though the right-hand filter established the source; history deletion searches missed an Event ID 11 creation. These are investigation constraints, not reasons to manufacture missing records.

## 14 — Prioritized recommendations

| Priority | Recommendation | Owner to assign | Completion evidence |
|---|---|---|---|
| P0 | Isolate affected hosts, revoke key1 and attacker SSH authorization; preserve evidence. | Incident response / cloud / Linux operations | Containment and revocation records plus workload checks. |
| P1 | Rebuild affected systems, patch Flowise, remove interpreter-level sudo exposure, rotate affected application/database credentials. | Application / Linux / database teams | Approved rebuild and access-policy changes. |
| P1 | Replace long-lived storage account-key dependencies with scoped, short-lived authorization where feasible. | Cloud / application teams | Revised identity design and tested least-privilege access. |
| P1 | Test the five proposed detection candidates against attack and benign baselines before deployment. | Detection engineering | Query results, expected-positive/negative cases and tuning decisions. |
| P2 | Improve monitoring for file changes, scheduled tasks, process identity and missing endpoint coverage. | SOC platform / infrastructure | Coverage measurements, monitored-file inventory and onboarding verification. |
| P2 | Review the sensitivity of the 55 downloaded blobs and scope any additional secret exposure. | Data owner / incident lead | Documented impact assessment with source evidence. |
