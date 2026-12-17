---
description: Coordinate VS Code and GitHub Copilot restoration, updates, and recovery for new or existing machines.
agent: agent
---

# Restore or update VS Code and GitHub Copilot

Use [README.md](../../README.md), especially Section 19.5 and Sections 13–15, as the workflow reference. Adapt to the actual machine and the user's requested outcome.

## Determine the workflow

- Identify the repository, current branch and revision, Windows/WSL environment, intended account and VS Code profile.
- Check for local changes, incoming revisions and unfinished restoration evidence. If the checkout predates Section 19.5, review incoming documentation before proceeding with an approved fast-forward update.
- Select first-time restoration, existing-machine update, check-only, or recovery according to the user's request and observed state. Recovery takes precedence over starting another restore. For check-only requests, do not replace configuration.

## Execute supported operations

- Use the reviewed `Restore-Copilot.ps1`, `restore.sh` and `restore_files.py` interfaces described in README.md. Verify that any newer coordinator exists and is documented as supported before invoking it. Do not execute the planned `Update-Copilot.ps1` interface merely because it appears in the roadmap.
- Review the exact source revision, prerequisites, destination paths, extension scopes, hooks and MCP commands. Preserve existing files, machine-specific settings and rollback evidence.
- Follow actual approval gates. Do not simulate approval responses, bypass execution policy, install unapproved dependencies, restore credentials, discard local changes, push to GitHub or activate schedulers without applicable authorization.
- Continue safe authorized tasks in batches without repeating successful validations. Stop on conflicts, failed validation, missing implementation or genuine approval requirements.
- Skip restoration only when the approved revision and relevant active configuration are verified current and no unfinished transaction remains.

## Verify and report

Verify destination hashes, executable modes where relevant, configuration discovery and applicable runtime checks. Use the documented recovery or rollback path for interrupted operations. Keep the actual run directory and verification reports.

Report the selected repository revision and last successfully restored revision separately. Include completed, current, pending, skipped and failed activities, rollback evidence and the next actionable step. Do not claim unattended automation or successful runtime restoration without evidence.
