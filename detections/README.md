# Detection candidates S-D1–S-D5

**Status: proposed, not executed, not backtested, not deployed.** The hunt queries were run by the analyst and have retained evidence. These five new detection candidates were written afterward. Their matching logic has not been validated against the workspace, and no false-positive rate is claimed.

| Rule | Detects | Source | ATT&CK | Tuning caveat |
|---|---|---|---|---|
| [S-D1](S-D1_flowise_child_shell.kql) | Flowise Node.js spawns a shell or interpreter | `LarkfieldSysmonProcess_CL` | T1059.004 | Legitimate custom tools may launch interpreters; strict parent fields miss lost-parent events. |
| [S-D2](S-D2_root_node_sensitive_execution.kql) | Root Node.js executes a temporary script or reads an environment file | `LarkfieldSysmonProcess_CL` | T1548.003; T1552.001 | Administrative Node.js automation can match; require actor, change and parent context. |
| [S-D3](S-D3_temporary_binary_network.kql) | A binary in a temporary location generates network activity | `LarkfieldSysmonNetwork_CL` | T1105; T1090.001 (context) | Installers and diagnostic tools can match. Records are not automatically unique sessions. |
| [S-D4](S-D4_reporting_role_remote_authentication.kql) | Reporting-role authentication from outside the expected local source | `LarkfieldPostgres_CL` | T1078 | Maintain the expected-source list. PID/time matching is still a correlation, not an immutable session ID. |
| [S-D5](S-D5_external_storage_account_key.kql) | Successful storage account-key access from a non-private or unparsed source | `LarkfieldStorageBlob_CL` | T1530 | External backup/partner clients can match. Review unparsed IPv6 separately; tune approved sources, not broad suppressions. |

## Test plan

Run each candidate over the full 18–25 October capture, retain matching rows, and compare with both known attack artifacts and routine operations. Confirm field types and empty-value behavior. S-D1 must distinguish the real Flowise parent from the similarly named implant. S-D2 must include the observed root script and file-read commands while reviewing legitimate administration. S-D3 must include internal as well as external destinations. S-D4 must surface the joined source address and preserve benign baseline context. S-D5 must include the first ListBlobs use, not only later downloads.

The expected behaviors above are acceptance criteria, not backtest results. Only after a successful replay should a separate live version be scheduled with ingestion-delay handling, an approved lookback and deduplication strategy, entity mappings and response ownership. The hard-coded event-time windows here are for historical analysis, not production scheduling. No deployment-ready Sentinel YAML is claimed or included.

## Why these are separate from hunting queries

The original query library preserves the actual investigative path, including fixed PIDs and addresses where those were evidence-driven pivots. Detection candidates instead express reusable behavioral ideas. Their appearance in this repository must not be mistaken for evidence that the original analytics rules detected those behaviors correctly.
