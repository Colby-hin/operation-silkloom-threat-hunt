# Impact, root cause and response

Response priorities are based on the [investigation findings](../investigation/findings.md), [evidence gaps](../investigation/gaps.md) and [UTC timeline](../investigation/timeline.md).

## 08 — Impact, dwell time and containment

| Question | Assessment |
|---|---|
| What was compromised? | Root-level execution on `lk-flow01` and deploy-level access and implant execution on `lk-pg01`. F1, F3, F6. |
| What data was exposed? | Azure Storage recorded successful external retrieval of 55 distinct client documents from `client-documents`. F8. |
| What was collected locally? | The `client_projects` COPY operation targeted `/tmp/.pg_cache.csv`. Local data staging is assessed at high confidence. External transfer remains unconfirmed. F5. |
| Which credentials were exposed? | The attacker targeted the Flowise process environment, encrypted credential store and storage credential file. Unauthorized use of storage key1 is confirmed. F3, F8. |
| How long did C2 activity persist? | Implant PID 522978 generated 5,904 initiated network records over approximately 48 hours and 35 minutes, ending at 2026-10-25 02:46:59.382 UTC. F7. |
| How quickly was the storage key used? | Approximately 82 seconds elapsed between the root command targeting the storage credential file and the first observed external AccountKey request from the attacker-associated source, assuming no material clock skew. F8. |
| How quickly was the activity detected? | Approximately 31 minutes and 45 seconds elapsed between the first Flowise-parented shell and its corresponding PW-LARK-0001 alert. This represents rule-specific detection latency. F11. |
| What is the recovery status? | A post-reboot implant launch attempt remained visible on 25 October. Eradication requires further verification. F9, G13. |

## 09 — Root cause and contributing conditions

**Application compromise.** The password-reset and login sequence followed by application-parented shell execution supports exploitation of Flowise at high confidence. The activity is consistent with CVE-2025-58434 and CVE-2025-59528. [Technical references](references.md#r1).

**Privilege and credential exposure.** The compromised `lkadmin` account invoked sudo to execute Node.js as root. Subsequent activity targeted application credentials and the storage credential file. The file is assessed as the source of the compromised storage key at moderate confidence. Earlier credential harvesting remains an alternative explanation. [F3](../investigation/findings.md#f3), [F8](../investigation/findings.md#f8).

**Trust relationships.** Public-key SSH access and reporting-role authentication from the compromised application host expanded the intrusion to the database server. [F5](../investigation/findings.md#f5), [F6](../investigation/findings.md#f6).

**Detection coverage.** Two alerts incorrectly attributed implant activity to Flowise. Existing log-deletion monitoring also excluded shell-history files in user home directories. [F10](../investigation/findings.md#f10), [F11](../investigation/findings.md#f11).

## 10 — Containment priorities

| Priority | Recommended action | Security justification |
|---|---|---|
| Immediate | Isolate `lk-flow01` and `lk-pg01` while preserving controlled forensic access. | Interrupt attacker access and lateral movement. Address the suspected internal C2 relay alongside external communications. |
| Immediate, in parallel | Regenerate compromised storage key1 and replace dependent legitimate authorization. | Prevent continued external access using the compromised key. |
| Immediate | Revoke attacker-associated SSH authorization and terminate related sessions. | Prevent continued access through compromised accounts and keys. |
| Immediate | Preserve endpoint, database, storage and authentication telemetry, scheduled tasks and implant artifacts. | Support scope determination and forensic analysis. |
| After containment | Rotate affected application, database and deployment credentials and invalidate compromised sessions. | Prevent reuse of exposed credentials. |

Regenerating key1 would also invalidate the legitimate document fetcher's SAS. Coordinate replacement authorization without delaying revocation. Review potential key2 exposure before relying on it for recovery. [Storage key references](references.md#r4).

## 11 — Eradication

- Rebuild the root-compromised application server from a trusted baseline.
- Investigate or rebuild the database server based on the recovered implant scope.
- Remove malicious implants, unauthorized SSH access and persistence mechanisms.
- Review user and system crontabs, service units and other startup locations on both hosts.
- Upgrade Flowise to a supported, fully patched release.
- Remove unnecessary sudo permissions that allow general-purpose interpreters to execute as root.
- Separate application, reporting and deployment identities using least-privilege access controls.

## 12 — Recovery and validation

| Recovery objective | Verification |
|---|---|
| Host integrity | Trusted system rebuilds and verified endpoint monitoring. |
| Persistence removal | Scheduled-task inspection and clean restart observations. |
| C2 containment | Sustained monitoring for unauthorized internal and external connections. |
| Credential security | Verified credential rotation and rejection of revoked credentials. |
| Business continuity | Successful document-fetcher and reporting operations using approved replacement authorization. |
| Data exposure assessment | Inventory and sensitivity review of the 55 retrieved documents, alongside examination of database export artifacts. |

## 13 — Lessons learned

Correlating endpoint and cloud telemetry established the relationship between the credential-file command and subsequent external storage access.

Process ancestry proved essential when validating alerts. Two detections identified malicious activity but incorrectly attributed the execution to the Flowise application.

Baseline analysis distinguished legitimate administrative activity, routine system maintenance and document retrieval from attacker behavior.

Authentication source, process identity and execution context provided stronger discriminators than account names or alert descriptions alone.

## 14 — Prioritized recommendations

| Priority | Recommendation | Responsible team | Completion evidence |
|---|---|---|---|
| P0 | Isolate compromised hosts and revoke storage key1 and attacker-associated SSH access. | Incident response / Cloud / Linux | Containment and revocation records. |
| P1 | Rebuild affected systems, patch Flowise and rotate affected credentials. | Application / Linux / Database | System integrity and access-control verification. |
| P1 | Replace long-lived storage keys with scoped, short-lived authorization where feasible. | Cloud / Application | Least-privilege access validation. |
| P1 | Validate and tune the five proposed detection rules against malicious and benign activity. | Detection engineering | Backtest results and tuning decisions. |
| P2 | Improve process ancestry, scheduled-task and shell-history monitoring. | SOC / Infrastructure | Verified telemetry coverage and detection testing. |
| P2 | Extend endpoint monitoring to `lk-ops01`. | Infrastructure | Endpoint onboarding and telemetry verification. |
| P2 | Assess client document exposure and additional credential compromise. | Data owner / Incident response | Documented impact assessment. |

## Related documentation

- [Investigation findings](../investigation/findings.md)
- [UTC timeline](../investigation/timeline.md)
- [Evidence and detection gaps](../investigation/gaps.md)
- [Detection engineering](../detections/)
- [Full threat hunt report](../report/)
