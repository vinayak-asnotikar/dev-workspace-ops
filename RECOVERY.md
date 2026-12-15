# Source recovery register

| Historical script | Transcript lines | Disposition |
| --- | --- | --- |
| sync-github-repos.sh | 41894–42123 | Inert archival text; clipped secret regex, preflight and file scan strings; public allowlist superseded. |
| release-playbook-v3.sh | 41689–41746 | Inert archival text; clipped commit message, assumes a complete eval harness and prior release state. |

Page headers and print formatting were removed; a warning header was added. No missing executable logic was reconstructed.

## Known deficiencies

The historical synchronization script iterates sibling folders; permits public repository creation; lacks immutable account-ID verification and robust remote/visibility checks; can stage arbitrary files; uses incomplete tracked-file scans; may print credential matches; and can proceed to other repositories after failures. Removing a file from tracking does not remove secrets from existing history. Do not use it to audit or upload a real workspace.

The historical release script treats file presence as readiness, relies on incomplete evaluation tooling, contains a damaged commit string and proposes release tags without verified acceptance. The current playbook has an explicitly blocked release gate. The archived filename for SOP-GOV-008 also differs from the recovered playbook path.

Current requirements supersede historical public-upload and release proposals. Neither fragment has been syntax-checked or executed. No local files, drives, repositories, remotes or tags were modified during this recovery.
