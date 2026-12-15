# Developer Workspace Operations

Private archival recovery of two Git Bash automation proposals: workspace repository synchronization and packaging the applied computing playbook.

**Neither script is executable or approved for use.** The original synchronization proposal conflicts with the current private-only and workspace-isolation requirements. Both source extracts are truncated. See [RECOVERY.md](RECOVERY.md) for the source ranges and known deficiencies.

## Recovered references

- [Workspace synchronization fragment](recovery-fragments/sync-github-repos.sh.txt): historical dry-run and apply modes, ignore-file updates, heuristic credential screening, repository creation and pushes.
- [Playbook release fragment](recovery-fragments/release-playbook-v3.sh.txt): historical file-presence checks, evaluation-harness build/test commands, commit and tag proposal.

## Requirements for a future replacement

Operate only in an explicitly authorized, uniquely isolated workspace. Verify the resolved root and intended repository, account identity, remote URL, private visibility and branch before any write. Never enumerate or mutate unrelated directories. Do not create public repositories, stage arbitrary changes, push tags automatically or bypass rate-limit restrictions. A read-only preview must not modify the filesystem. Require review of exact files, staged changes and relevant history; credential screening is not a guarantee of absence. Report findings without printing matched secret values. Stop on failures. Require independently verified tests and explicit release authorization before creating a tag.

These are design requirements, not implemented safeguards. No automated synchronization, release, tag, local scan or filesystem operation has been performed.
