# Evidence and Detection Gaps

## Evidence Gaps

| ID | Evidence Gap | Security Implication | Recommended Action / Owner |
|---|---|---|---|
| G1 | Flowise session details and password-reset tokens | The exact account takeover mechanism remains inferred from correlated activity. | Application team: review request and session records. |
| G2 | Credential contents, source and transfer | Earlier credential access remains an alternative source of the compromised storage key. | Application and cloud teams: examine credential storage and account-key activity. |
| G3 | Origin of the app_reader password | The source of the working reporting credential remains unresolved. | Database team: investigate credential provenance and authentication history. |
| G4 | CSV contents, size and external transfer | Database collection is supported, but external transfer is unconfirmed. | Incident response and database teams: examine export artifacts and session records. |
| G5 | SSH key provenance | Successful public-key authentication is established. The origin and installation of the keys remain unresolved. | Identity and Linux teams: review authorized keys and authentication baselines. |
| G6 | Missing process ancestry | Incomplete parent metadata can affect process attribution and detection coverage. | SOC: correlate process identifiers, timestamps and command lines. |
| G7 | Persistence mechanism | Cron-based persistence is assessed at moderate confidence. Successful post-reboot execution is unconfirmed. | Linux team: examine scheduled tasks, startup mechanisms and post-reboot activity. |
| G8 | Internal relay and beacon characteristics | Internal relay is assessed at moderate confidence. Network protocol and encryption remain undetermined. | Network team: correlate both connection endpoints and analyze beacon intervals. |
| G9 | Bash history-file contents | Command-history cleanup is assessed at low confidence. Normal shell termination remains a plausible explanation. | Linux and incident response teams: examine historical file activity and surrounding commands. |
| G10 | Operator attribution | Terminal activity supports human operation at moderate confidence. | Incident response: assess additional operator evidence if available. |
| G11 | Endpoint visibility on lk-ops01 | Direct endpoint activity cannot be assessed from the available telemetry. | Infrastructure team: extend endpoint coverage and review network activity. |
| G12 | Cloud storage exposure | Retrieval of 55 client documents is confirmed. Total data volume and additional credential dependencies require assessment. | Cloud team: review storage operations, object inventory and key dependencies. |
| G13 | Eradication and recovery | A reboot or the cessation of beaconing does not establish eradication. | Incident response: verify persistence removal, credential rotation and system recovery. |

## Detection Gaps

| ID | Detection Gap | Supporting Evidence | Proposed Detection |
|---|---|---|---|
| D-G1 | Incorrect application-parent attribution | CAP-43 identifies two implant-parented events incorrectly attributed to Flowise. | [S-D1](../detections/S-D1_flowise_child_shell.kql) |
| D-G2 | Elevated interpreter activity targeting sensitive files | CAP-16 and CAP-19 record Node.js execution as root involving a temporary script and credential file. | [S-D2](../detections/S-D2_root_node_sensitive_execution.kql) |
| D-G3 | Network activity from temporary executables | CAP-24, CAP-25 and CAP-26 identify implant communication across internal and external endpoints. | [S-D3](../detections/S-D3_temporary_binary_network.kql) |
| D-G4 | Reporting account authentication from an unexpected source | CAP-34 identifies five successful app_reader authentications associated with the application host. | [S-D4](../detections/S-D4_reporting_role_remote_authentication.kql) |
| D-G5 | External storage account-key abuse | CAP-38 and CAP-40 establish unauthorized account-key activity and distinguish it from legitimate SAS requests. | [S-D5](../detections/S-D5_external_storage_account_key.kql) |

## Additional Detection Opportunities

| Opportunity | Recommended Improvement |
|---|---|
| Command-history monitoring | Extend file monitoring beyond /var/log to relevant shell-history files in user home directories. |
| Persistence monitoring | Correlate scheduled-task changes, startup activity and process execution. |
| Malware detection latency | Correlate agentless malware alerts with process and network telemetry to establish actual execution times. |

**Detection status:** Proposed, pending validation.

## Related Documentation

- [Investigation Findings](findings.md)
- [UTC Timeline](timeline.md)
- [Detection Engineering](../detections/)
- [MITRE ATT&CK Mapping](../mitre/attack-mapping.md)
- [Response and Recommendations](../docs/response-and-recommendations.md)
