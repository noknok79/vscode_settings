# Unified VS Code + GitHub Copilot Backup, Verification and Restoration

> **Current verified Source Machine backup (19 November 2026)**
>
> Repository: `noknok79/vscode_settings`
>
> Branch: `main`
>
> Verified commit: `323992d3954a0ad63689e1e56218aa3c0fdf14ac`
>
> The existing historical checkpoints below are retained for
> audit and recovery history. Use the current verified commit
> when preparing a new recovery unless a newer approved
> commit has been independently verified.
>
> Source Machine validation: GitHub synchronization PASS;
> synthetic restoration and rollback PASS (9 files).
> Cross-machine restoration remains unverified.



**Updated:** 13 November 2026 (automated restoration quick-start edition)  
**Repository:** `noknok79/vscode_settings` (`main`)  
**Verified recovery commit:** `68c5b1bf2e8c6072116de552eab4e51a10c0daef`

**Target:** Windows VS Code Stable + WSL Ubuntu (selected WSL user's home)

**Purpose:** Recover approved Copilot customizations and the DevSecOps toolchain without restoring credentials or transient runtime data.

> **Safety and scope:** The sanitized repository was published and independently cloned from GitHub on 13 November 2026. Git integrity, 230 tracked files, and Gitleaks checks passed. This does **not** certify full restoration on a second PC or complete absence of confidential material. Never back up tokens, private keys, `~/.copilot/config.json`, session history, caches, or authentication state. Only use approved software sources and review employer-confidential content before publishing to a personal repository.

## Current operating model and verification (3 December 2026)

The public repository is `noknok79/vscode_settings`, branch `main`. **HP** is the primary backup/push machine. **Lenovo and future machines** may clone or pull and restore by default. A secondary machine may push only when its unique SSH public key is registered to the GitHub account, that account has repository write permission, **and** local publication authorization is separately granted. GitHub SSH authentication alone is not approval to push. No secondary-machine push scheduler should be enabled by default.

### Do not confuse the historical commits

| Date and evidence | Commit | Meaning |
|---|---|---|
| 13 November 2026 restoration edition | `68c5b1bf2e8c6072116de552eab4e51a10c0daef` | Historical recovery checkpoint in the existing README |
| 19 November 2026 Source Machine backup | `323992d3954a0ad63689e1e56218aa3c0fdf14ac` | Historical GitHub-synchronized checkpoint; nine-file synthetic restore/rollback passed |
| 3 December 2026 HP local read-only verification | `90b88e6038fa0b74ad8fcc5529a91cfe18a85650` | Clean local `main`; all 216 approved Copilot paths tracked and their Git blob SHA-256 matched the historical repository hashes |

**The December 3 commit is a verified local HP baseline, not a newly verified GitHub remote commit.** Do not silently substitute it for the historical published recovery commits. Before using a release for a new machine, independently verify its remote commit, exact manifest and approved scope.

### December 3 verified restore evidence

- Approved Copilot inventory: **216/216 paths** tracked in local HEAD, no excluded paths in the approved set, no missing files; **216/216 historical repository SHA-256 values** matched committed blobs.
- Draft manifest: `restore-manifest-8E3-DRAFT.json`, SHA-256 `d6da80274ba4bb4af04f3eb76fcaf2f6d51526d83dec52970492e365c222b463`. Its schema is `{ "files": [{"path": "copilot/...", "sha256": "..."}] }`. It does **not** itself contain the source commit, is not independently authenticated, and has **not** been published.
- Restore candidate: `restore_vscode_settings_8C2.py` (review-only). The HP preview processed all **216** entries with `{"mode":"preview","files":216,"decision":"NO_GO","git_push":false}`. It did not modify the target.
- Synthetic restore testing: Phase 8A **7/7**, 8B **5/5**, 8C interruption **3/3**, 8C-2 focused recovery scenario passed, and 8C-3 negative recovery **6/6**. These are not proof of safe unattended production restoration.
- Recovery limitations: journal authenticity, TOCTOU/symlink races, and interruption during recovery remain unresolved.
- HP backup/push: read-only detector and default-deny integration passed; local Git rehearsal, stale push rejection, and successful remote-tip reconciliation passed with disposable local repositories. Production copy, commit, push, and scheduler activation are **NO-GO**.

### Safe clone/pull on restore-only machines

A public repository can be cloned without a write-enabled SSH key:

```bash
git clone https://github.com/noknok79/vscode_settings.git
cd vscode_settings
git status --short --branch
git rev-parse HEAD
```

For later updates, after checking for local modifications:

```bash
git pull --ff-only
```

A pull updates the checkout, **not** active VS Code/Copilot settings. Keep the existing PowerShell `Restore-Copilot.ps1` / `restore.sh` / `restore_files.py` quick start in Sections 1–4 as the **historical launcher workflow**. Its full second-machine runtime restoration has not been verified. Do not silently replace that launcher with the newer experimental Python candidate.

### Optional reviewed preview for the new 216-file manifest (Linux/WSL)

Only after obtaining and independently reviewing the exact manifest and script for the selected checkout:

```bash
python3 restore_vscode_settings_8C2.py \
  --repo ./vscode_settings \
  --target "$HOME/.copilot" \
  --manifest ./restore-manifest.json
```

This is **preview only**. The command assumes the script and reviewed manifest are in the current directory and the clone is at `./vscode_settings`. **Do not use `--apply` on live settings.** A matching hash establishes byte consistency, not publisher authenticity or safe runtime behavior.

### Configuration scope and remaining mapping

| Configuration | Repository | Destination / limitation |
|---|---|---|
| Copilot agents, hooks, instructions, prompts, skills | `copilot/` | Selected WSL user's `~/.copilot/`; only approved release paths |
| Windows VS Code Stable settings | `vscode/` mapping needs verification | `%APPDATA%/Code/User/settings.json`; do not assume all profiles are covered |
| Linux/WSL VS Code settings | Mapping needs verification | `~/.config/Code/User/settings.json` when applicable |
| VS Code extensions | Separate approved extension manifest | Windows Local and WSL extensions have distinct installation scopes; verify IDs/versions before installing |

Four excluded paths remain outside automated restore: `copilot/skills/docker/.dockerignore`, `copilot/skills/docker/.gitignore`, `copilot/skills/docker/.ifcos_env`, `copilot/skills/kubernetes/references/backup-restore.md`. Never restore private keys, tokens, `~/.copilot/config.json`, sessions, caches, or authentication state.

### Planned automation and release gates

**HP backup:** read-only change detection → exact-byte and public-content clearance → Gitleaks → approved authorization policy → durable original-byte/journal recovery → explicit-path Git staging and staged-byte verification → non-force commit/push → remote reconciliation. The existing SEC-02 executor remains hard-deny; the HP-local reduced-independence model is a proposal, **not** an approved substitute for independent signer trust.

**Other-machine restore:** clone/pull → pin and authenticate selected release → verify reviewed manifest → preview changes → preserve local originals → separately approve replacements → restore and verify → retain rollback evidence. Fully unattended apply is not ready.

**PRODUCTION NO-GO:** No production copying, Git add/commit/push, live restoration, signing/enrollment, protected-state changes or scheduler activation has been authorized by this update. The public README and manifest are not yet published.

### Editorial reconciliation for the existing README

When merging into the actual `README.md`:

1. Keep all historical 13/15/19 November checkpoints and old-history remediation as **historical**; do not delete them.
2. Label the old “Current recovery checkpoint” at `68c5b1...` and 19 November “Current verified Source Machine backup” at `323992...` as dated, rather than asserting either is the current remote HEAD.
3. Keep Sections 1–14, especially the original launcher approval prompts, DevSecOps 7.1 toolchain instructions, Technical Writer, six-phase refactoring, maintenance and sign-off checklist.
4. Cross-link the new preview procedure from Sections 4, 13 and 14; distinguish it from the older PowerShell launcher and avoid promising unattended restoration.
5. Update Section 11 with separate checkboxes for 216-file local byte verification, manifest review, remote HEAD authentication, Lenovo full restore, and automation GO.
6. Update the maintenance note to say the December 3 local integrity evidence does not supersede independently verified GitHub publication or second-machine recovery.

## Operational quick start

This repository documents two related but distinct workflows:

1. **Private primary-machine maintenance.** The primary machine keeps a private
   workspace, manifest-based backups, scheduler configuration, private logs,
   and publication-clearance evidence. Its private orchestrator is not included
   in a fresh public clone.
2. **Public repository restoration.** A receiving machine downloads and verifies
   this public repository, then uses the published `Restore-Copilot.ps1`,
   `restore.sh`, and `restore_files.py` files after reviewing the target paths.

The primary machine is currently the HP host. Lenovo and future machines are
restore-oriented receivers until separate write access and publication clearance
are granted. This is the **Option C** operating model: backup and publication
authority remain on the primary machine, while other machines clone, verify,
stage, and restore approved content.

### Verification status (15 December 2026)

**VERIFIED** means operationally observed on the HP primary machine.
**PARTIAL** means observed with a stated gap. **NOT VERIFIED** means documented
from the implementation but not executed. **NOT IMPLEMENTED** means the
automation intentionally does not provide the capability.

| Capability | Status | Evidence or gap |
|---|---|---|
| `workflow` detection, validation, Gitleaks and recoverability | VERIFIED | Receipts on 14 December 2026 recorded `SKIP` with `ALREADY_SYNCHRONIZED`. The 15 December run validated 220 files with Gitleaks `PASS`. |
| Execution lock | VERIFIED | A concurrent run on 14 December 2026 was recorded as `BLOCKED` with the lock message. |
| Versioned private backup package | PARTIAL | The latest package has 220 manifest entries and every payload file matches its SHA-256. No retained receipt shows a change-triggered `BACKUP_CREATED` inside a scheduled run, because all recorded runs were unchanged. |
| Managed README block | PARTIAL | The block is identical in the private input README and the published README. Recent runs returned `README: SKIP` because content was unchanged. |
| Private isolated restoration (`restore-private`) | VERIFIED | All 220 restored files match the pinned manifest. Active settings were not modified. |
| Manual guarded publication | VERIFIED | Commit `ab1bb2c0d49cc710c67891abf311b681886a58fa` was pushed without force and confirmed with `git ls-remote`. |
| Linux systemd timer | VERIFIED | Timer enabled and active; user lingering enabled. |
| Windows Task Scheduler, Interactive logon | PARTIAL | After a Windows restart on 15 December 2026, the missed run started at logon, started WSL and ran the workflow. That run ended `BLOCKED` because the sync repository contained an uncommitted README draft, so a clean post-restart `SKIP` or `SUCCESS` has not been observed. |
| Logged-off Windows execution (`S4U`) | NOT VERIFIED | Registration failed with `0x80070569`. |
| Lenovo or other-machine restoration | NOT VERIFIED | No Lenovo operation has been executed. |
| Active Windows VS Code or WSL Copilot restoration | NOT VERIFIED | Covered by isolated tests only. |
| Fresh acquisition from active configuration | NOT IMPLEMENTED | The workflow reads only the private approved input. |
| Automatic commit or push | NOT IMPLEMENTED | Publication is a separate manual, clearance-gated procedure. |
| Adding, renaming or removing approved paths | NOT IMPLEMENTED | Requires a reviewed orchestrator, inventory and manifest change. |

### Primary-machine installation and dependencies

The private orchestrator is a single Python standard-library script. It is not
published in this repository, and installing it on another machine has not been
verified. The HP primary machine uses:

| Dependency | Purpose | HP evidence |
|---|---|---|
| WSL Ubuntu with systemd (`systemd=true` under `[boot]` in `/etc/wsl.conf`) | User-level service and timer | Enabled |
| Python 3 | Orchestrator runtime | 3.14.4 |
| Git | Remote assessment and manual publication | 2.53.0 |
| Gitleaks on `PATH` | Secret scanning in `validate`; the run fails without it | 8.30.1 |
| OpenSSH client | `github-noknok79` host alias | Installed |
| `jq` and `sha256sum` | Manual manifest verification commands in this README | Installed |

The orchestrator requires this private layout:

```text
<private-workspace>/          mode 0700, owned by the account running the workflow
├── bin/hp_personal_workspace_orchestrator.py
├── input/                    mode 0700; exactly the 220 approved files
├── sync-repository/          private Git clone used for publication candidates
├── backups/                  created by the first backup; mode 0700
├── automation/logs/          created by workflow; mode 0700
├── automation/receipts/      created by workflow; mode 0700
└── reconciliation-provenance.json   required only by restore-private
```

Set `PRIVATE_WORKSPACE` and `ORCHESTRATOR` as shown in
[Quick Start](#quick-start-back-up-all-approved-copilot-prompts-and-configurations),
then verify the dependencies and private modes:

```bash
command -v python3 git gitleaks ssh jq
python3 --version
gitleaks version
stat -c '%a %U %n' "$PRIVATE_WORKSPACE" "$PRIVATE_WORKSPACE/input"
python3 "$ORCHESTRATOR" --help
```

### GitHub SSH configuration

Remote assessment, manual publication and the published restoration launcher
use the SSH host alias `github-noknok79`. Configure it in the WSL account that
runs the workflow without replacing other GitHub identities:

1. Create a dedicated key by following
   [GitHub's SSH key generation guide](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent):

   ```bash
   ssh-keygen -t ed25519 -C '<key-label>' -f "$HOME/.ssh/<personal-backup-key>"
   ```

2. Add only the **public** key to the `noknok79` GitHub account. Never copy the
   private key into this repository or a backup.
3. Add the alias to `~/.ssh/config` and keep that file mode `0600`:

   ```text
   Host github-noknok79
     HostName github.com
     User git
     IdentityFile ~/.ssh/<personal-backup-key>
     IdentitiesOnly yes
   ```

4. Compare the first-connection host key with
   [GitHub's SSH key fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints),
   then confirm the identity:

   ```bash
   ssh -G github-noknok79 | grep -E '^(hostname|user|identitiesonly) '
   ssh -T git@github-noknok79
   ```

   `ssh -T` returns status 1 on success. The greeting must name `noknok79`.

The HP alias uses exactly these five settings. An account-level SSH key can
write to every repository the account owns. Under Option C, push authority comes
from publication clearance, not from possession of a key.

### Quick Start: Back Up All Approved Copilot Prompts and Configurations

Set the private workspace and installed orchestrator locations in the shell
without committing them to this repository:

```bash
PRIVATE_WORKSPACE=/path/to/private-workspace
ORCHESTRATOR=/path/to/private-workspace/bin/hp_personal_workspace_orchestrator.py
SYNC_REPOSITORY="$PRIVATE_WORKSPACE/sync-repository"
```

Run the complete recurring workflow:

```bash
python3 "$ORCHESTRATOR" \
  --workspace "$PRIVATE_WORKSPACE" \
  --mode workflow
```

The workflow acquires an exclusive execution lock, detects changes, updates the
managed README block when required, validates all approved files, runs
Gitleaks, creates a versioned backup only when content changed, checks backup
recoverability, and reports pending synchronization separately. It never
publishes uncleared content automatically.

The approved private inventory contains exactly 220 files:

| Content | Count |
|---|---:|
| Copilot agents, hooks, instructions, prompts and skills | 216 |
| README | 1 |
| VS Code settings and extension inventories | 3 |

Copilot chat/session history, credentials, private keys, authentication state,
and unrestricted active-system acquisition are not part of this inventory.

The complete workflow backs up the following approved categories together:

| Approved category | Repository location |
|---|---|
| Custom prompts | `copilot/prompts/` |
| Custom agents | `copilot/agents/` |
| Custom instructions | `copilot/instructions/` |
| Hooks | `copilot/hooks/` |
| Skills and supporting files | `copilot/skills/` |
| VS Code settings | `vscode/user/settings.json` |
| VS Code extension inventories | `vscode/extensions/` |
| Repository README | `README.md` |

The workflow operates on files already placed in the approved private
workspace. A new or modified approved file is detected on the next run. A new
path is not silently added to the inventory: it requires inventory
reconciliation, manifest review, and applicable approval.

Fresh acquisition from active Copilot, VS Code, or Windows configuration
directories is not enabled by this workflow. Chat/session conversation history
is excluded, even when local Copilot storage contains session databases or
history-state files.

### Private orchestrator command reference

Run the following commands only on the private primary machine. They require the
installed private orchestrator and its pinned, verified input workspace.

```bash
python3 "$ORCHESTRATOR" --workspace "$PRIVATE_WORKSPACE" --mode detect
python3 "$ORCHESTRATOR" --workspace "$PRIVATE_WORKSPACE" --mode update-readme
python3 "$ORCHESTRATOR" --workspace "$PRIVATE_WORKSPACE" --mode validate
python3 "$ORCHESTRATOR" --workspace "$PRIVATE_WORKSPACE" --mode backup
python3 "$ORCHESTRATOR" --workspace "$PRIVATE_WORKSPACE" --mode sync-dry-run
python3 "$ORCHESTRATOR" --workspace "$PRIVATE_WORKSPACE" --mode restore-dry-run
python3 "$ORCHESTRATOR" --workspace "$PRIVATE_WORKSPACE" --mode workflow
```

| Mode | Purpose | Mutating behavior |
|---|---|---|
| `detect` | Compare the approved 220-file input with the latest private backup by SHA-256. | Read-only |
| `update-readme` | Insert or refresh the managed block in the private input README (`input/README.md`). | Atomically rewrites only that private file; never edits the sync repository |
| `validate` | Check inventory shape, settings/extension syntax and Gitleaks. | Creates and removes a temporary private `.validation/` directory |
| `backup` | Create a new versioned private backup only when content changed. | Creates `backups/backup-<uuid>/`; may refresh the private input README |
| `sync-dry-run` | List every path that differs between the private input and the local sync-repository worktree. | Read-only; does not contact GitHub. Differences are normal because the public repository contains extra files and a longer README. |
| `restore-dry-run` | Verify that the latest backup can satisfy the manifest contract. | Read-only; copies nothing; refuses to run if `restore-preview/` exists |
| `workflow` | Run detect, README, validation, backup, recoverability and synchronization assessment in order. | May create a private backup; writes a log and receipt; contacts GitHub read-only; never commits or pushes |

Results and exit codes:

| Mode | Result | Exit code |
|---|---|---:|
| Any mode except `workflow` | JSON result printed to standard output | 0 |
| Any mode except `workflow` | `{"result":"BLOCKED","reason":"..."}` on any error | 2 |
| `workflow` | `SUCCESS` (content changed and processed) or `SKIP` (nothing pending) | 0 |
| `workflow` | `BLOCKED`: execution lock held, sync worktree not clean, remote unavailable or not a descendant, or publication pending | 2 |
| `workflow` | `FAILED`: inventory, validation, Gitleaks, backup or recoverability error | 1 |

Every mode also stops with exit code 2 unless the private workspace and its
`input/` directory are mode `0700` and owned by the account running the command.

Private restoration requires a separately issued, exact authorization:

```bash
python3 "$ORCHESTRATOR" \
  --workspace "$PRIVATE_WORKSPACE" \
  --mode restore-private \
  --destination restored \
  --restore-authorization '<EXACT-APPROVED-RESTORATION-AUTHORIZATION>'
```

`restore-private` is fixed to a private `restored` destination beneath the
private workspace. It refuses symlinks, path traversal, hard-linked source
files, unexpected inventory entries, manifest mismatches, unsafe modes, and a
pre-existing destination. It stages and verifies all files before atomic
destination promotion. Obtain the exact authorization value from the approved
operation record; do not infer, reuse, or publish it.

`restore-private` is a one-time, pinned operation. It restores only the
reviewed reconciliation package and refuses to run when:

- A newer backup package exists, because the latest package must be the pinned
  package.
- The manifest digest, the 220-file count or the reconciliation provenance
  record does not match.
- `$PRIVATE_WORKSPACE/restored` already exists. On HP it exists because the
  verified restoration completed on 14 December 2026. Do not delete it to make
  the command run again; restoring a different package requires a reviewed
  orchestrator change.

## Automated Prompt Backup and Update

Prompt files receive the same integrity treatment as agents, instructions,
hooks, skills, VS Code settings, and extension inventories:

1. `detect` computes SHA-256 values for the approved private workspace.
2. Unchanged content returns `SKIP`; no duplicate backup package is created.
3. `update-readme` preserves and updates the managed README markers.
4. `validate` checks the complete 220-file inventory and runs Gitleaks.
5. `backup` stages a changed snapshot, verifies it, and atomically promotes it.
6. `restore-dry-run` revalidates the latest package and its 220-entry manifest.
7. `workflow` records validation, backup, recovery, and synchronization results.

To add or update a personal prompt:

1. Place the reviewed file in the approved private prompt path, not in the
   public clone and not directly in an active Copilot directory.
2. Run `detect` to see the exact changed path.
3. Review file content for credentials, machine-specific paths, conversation
   history, employer-confidential content, and unintended dependencies.
4. If the path is already in the approved inventory, run `workflow`.
5. If the path is new, stop at inventory reconciliation. The orchestrator pins
   the 216 Copilot paths by an inventory digest, so `detect`, `backup` and
   `workflow` refuse any added, removed or renamed path. Adding a prompt
   therefore requires a separately approved change to the orchestrator
   inventory digest and the related manifest.
6. A successful backup does not clear publication. Copilot files are published
   only through the manual guarded procedure in
   [Guarded GitHub Synchronization](#guarded-github-synchronization).

## Complete Copilot Configuration Inventory

The following counts are the **verified historical-derived inventory**. They
must not be described as a fresh census of currently active configuration:

| Category | Historical-derived count |
|---|---:|
| Custom prompt files | 29 |
| Custom agent files | 21 |
| Custom instruction files | 16 |
| Hook files | 17 |
| Skill and supporting files | 133 |
| **Total Copilot files** | **216** |
| README | 1 |
| VS Code settings | 1 |
| Extension ID inventory | 1 |
| Extension version inventory | 1 |
| **Total backup files** | **220** |

The skill count includes `SKILL.md` files and approved supporting references,
scripts, templates, tests, and assets. Supporting files are not optional:
removing one can invalidate the approved inventory.

## Backup Operating Modes

Option C keeps HP as the primary backup and synchronization machine. Lenovo
and future machines use the verified backup and restore workflow.

| Mode | What starts it | Verification status |
| --- | --- | --- |
| Scheduled automatic | A configured systemd timer or Windows scheduled task | The HP systemd timer is configured for 02:00 and remains disabled. Recurring prompt intake is not connected. Scheduled backup of a changed prompt is not verified. |
| Event-triggered automatic | A file-change event or another non-scheduled event | Not verified. Change detection within a running workflow does not start the workflow. |
| Manual | The user starts the service or runs a documented backup command | On 16 December 2026, a controlled HP run created a fresh verified 220-file backup, automatically updated the private README, and generated a verified portable archive. The HP restore dry run passed for all 220 files. No active settings were restored. |

Backup execution does not authorize publication. GitHub publication is a
separate, manually reviewed step.

## Manual Backup Commands

Manual mode selection is useful for review and troubleshooting. Use the
complete workflow for normal maintenance.

```bash
python3 "$ORCHESTRATOR" --workspace "$PRIVATE_WORKSPACE" --mode detect
python3 "$ORCHESTRATOR" --workspace "$PRIVATE_WORKSPACE" --mode update-readme
python3 "$ORCHESTRATOR" --workspace "$PRIVATE_WORKSPACE" --mode validate
python3 "$ORCHESTRATOR" --workspace "$PRIVATE_WORKSPACE" --mode backup
```

For a manual review of publication and recovery status:

```bash
python3 "$ORCHESTRATOR" --workspace "$PRIVATE_WORKSPACE" --mode sync-dry-run
python3 "$ORCHESTRATOR" --workspace "$PRIVATE_WORKSPACE" --mode restore-dry-run
```

Do not manually concatenate the 220 files into an archive. The manifest,
per-file hashes, permissions, provenance, and atomic backup behavior are part
of the recovery control.

## Automatic Change Detection

`detect` first checks the input inventory, then compares the SHA-256 digest of
every approved path with the most recently modified private backup package:

| Condition | Result |
|---|---|
| All 220 files match the latest backup | `{"result":"SKIP","reason":"NO_CHANGES"}` |
| Content changed at one or more existing approved paths | `CHANGES` with reason `CONTENT_CHANGED`, `changed_paths` and `changed_count` |
| No backup package exists yet | `CHANGES` listing all 220 paths |
| A path was added, removed or renamed, or a file is a symbolic link, hard link, excluded path or larger than 10,000,000 bytes | Error: `BLOCKED` (exit 2) when run alone; `FAILED` (exit 1) inside `workflow` |

`detect` therefore reports modified content only. Added or missing approved
files stop the run for inventory review; they are never silently backed up or
published.

Even an unchanged private workspace continues to run synchronization assessment
through `workflow`; pending publication is not hidden by a duplicate-backup
skip.

## Automated README Inventory Updates

`update-readme` maintains only the managed block at the end of this README. The
block starts with an HTML comment containing `vscode_settings:backup:start` and
ends with an HTML comment containing `vscode_settings:backup:end`. The block
text is fixed by the orchestrator. When the block is already current, the mode
returns `SKIP` with `README_UNCHANGED`.

Existing documentation outside the managed block is preserved. The updater
requires one balanced pair and rejects duplicates or an unpaired marker. A
candidate README can also contain separately reviewed remote additions; those
changes must be reconciled without deleting unrelated published documentation.

Automated updates cannot overwrite the installation, backup, restoration or
troubleshooting documentation:

- The updater writes only the private input README, `input/README.md`. It never
  writes the sync-repository README or any public file.
- It replaces only the bytes from the start marker through the end marker and
  writes the result atomically. Every byte outside the block is kept.
- If no block exists, it appends one. If markers are duplicated or unbalanced,
  it stops without writing.
- Synchronization assessment compares only the managed block of the private
  and public README files, and requires exactly one marker pair in each.
- The public README changes only through the manual guarded publication
  procedure.

Never copy the complete marker comments into other parts of this README. A
second marker pair in this README makes synchronization assessment stop, and a
second pair in the private input README also makes README updates stop.

## Backup and validation controls

The recurring implementation uses the following controls:

- SHA-256 comparison identifies modified content at the 220 approved paths.
- The approved Copilot path inventory is checked for count and inventory hash;
  any added, removed or renamed path stops the run.
- Extension identifiers and version entries are syntax-checked, and every
  extension ID must have exactly one version entry.
- The VS Code settings document is validated as canonical sanitized JSON.
- Gitleaks scans the exact approved input on every `validate` and `workflow`
  run. It runs `gitleaks dir` with `--redact` and `--exit-code 1`, a 300-second
  timeout and a temporary report that is deleted after the scan. A finding
  stops the run before a backup is created.
- A versioned backup is skipped when the 220-file content is unchanged.
- Backup staging is private, manifest-verified, and atomically promoted.
- Each restored file must match its manifest SHA-256.
- A non-blocking `flock` prevents concurrent scheduled executions.
- Logs and machine-readable receipts record `SUCCESS`, `SKIP`, `BLOCKED`, or
  `FAILED`, including validation and synchronization summaries.

### Security safeguards

- The workspace and `input/` must be mode `0700` and owned by the account
  running the command. Logs, receipts and backups use `0700` directories and
  `0600` files, and the systemd service sets `UMask=0077`.
- Symbolic links, hard-linked files, path traversal, four explicitly excluded
  files in the Docker and Kubernetes skills and files over 10,000,000 bytes are
  refused.
- Gitleaks redacts finding values, and its temporary report is deleted.
- No automation commits or pushes. The sync-repository `origin` remote uses a
  disabled placeholder URL, so a plain `git push` cannot reach GitHub.
  Publication uses the explicit authorized remote, a non-force push and a
  separate clearance.
- Synchronization assessment fetches only `refs/heads/main` into a dedicated
  remote-tracking reference and blocks when local history is not an ancestor of
  remote `main`.
- The Windows task runs as the interactive user with limited privileges, not
  as `SYSTEM` or with stored credentials.
- Chat history, credentials, private keys and authentication state are outside
  the approved inventory. Personal and employer identities, repositories and
  credentials stay separate.
- `restore-private` requires an exact authorization value that must never be
  published, and it writes only to the private `restored/` directory.

### Backup locations

| Path below `$PRIVATE_WORKSPACE` | Content |
|---|---|
| `input/` | Approved 220-file source for every mode |
| `backups/backup-<uuid>/files/` | Versioned backup payload; `<uuid>` is a random identifier, not the transaction ID |
| `backups/backup-<uuid>/snapshot-manifest.json` | Schema `HP-personal-workspace-snapshot-v1`; one `path` and `sha256` entry per file |
| `restored/` | Result of the one-time private isolated restoration |
| `automation/logs/` | One text log per workflow run |
| `automation/receipts/` | One JSON receipt per workflow run |
| `sync-repository/` | Private clone used to prepare publication candidates |
| `.hp-personal-workspace.lock` | Execution lock file |

The newest backup is the package directory with the latest modification time.
`detect`, `restore-dry-run` and `restore-private` all use that package.

### Logs and execution receipts

Each `workflow` run uses a transaction ID in the form
`YYYYMMDDTHHMMSSZ-<12 hexadecimal characters>` and writes:

- `automation/logs/<transaction-id>.log`
- `automation/receipts/<transaction-id>.json`

A log contains one line per stage. Example from an unchanged run on HP:

```text
LOCK: ACQUIRED
DETECT: SKIP changed_paths=0
README: SKIP
VALIDATION: SUCCESS Gitleaks=PASS
BACKUP: SKIP
RECOVERABILITY: SUCCESS files=220
RESULT: BLOCKED reason=sync repository worktree is not clean
```

A receipt uses schema `HP-personal-recurring-workflow-receipt-v1` and contains
`result`, `reason`, `transaction_id`, `started_at`, `completed_at`,
`readme_update`, `validation`, `backup`, `recoverability`, `synchronization`,
`publication_executed`, `production`, `provenance`, `log_path` and
`receipt_path`.

Show the most recent receipt summary:

```bash
LATEST_RECEIPT=$(ls -1 "$PRIVATE_WORKSPACE"/automation/receipts/*.json | tail -n 1)
jq '{result, reason, transaction_id, completed_at, publication_executed}' "$LATEST_RECEIPT"
```

Private receipts may contain machine-specific paths and operational metadata.
Do not publish them.

## Linux systemd scheduling

The recurring workflow can be scheduled with a user-level service and timer.
The verified Linux schedule is daily at **02:00 AM PHT**, with up to five
minutes of randomized delay and persistent missed-run handling. The timer does
not replace the Windows trigger described below; both ultimately start the
same locked service workflow.

The HP unit files are in `~/.config/systemd/user/`. Private paths are shown as
`<private-workspace>`.

`hp-personal-workspace.service`:

```ini
[Unit]
Description=HP personal workspace recurring backup validation
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
UMask=0077
Environment=PYTHONDONTWRITEBYTECODE=1
WorkingDirectory=<private-workspace>
ExecStart=/usr/bin/python3 <private-workspace>/bin/hp_personal_workspace_orchestrator.py --workspace <private-workspace> --mode workflow
```

`hp-personal-workspace.timer`:

```ini
[Unit]
Description=Schedule HP personal workspace recurring validation

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true
RandomizedDelaySec=5m
Unit=hp-personal-workspace.service

[Install]
WantedBy=timers.target
```

The timer uses the WSL clock, which is Philippine Time (UTC+8) on HP.

Manual service execution:

```bash
systemctl --user start hp-personal-workspace.service
systemctl --user status hp-personal-workspace.service --no-pager
journalctl --user -u hp-personal-workspace.service
```

Inspect the timer:

```bash
systemctl --user list-timers --all | grep hp-personal-workspace
systemctl --user status hp-personal-workspace.timer
systemctl --user is-enabled hp-personal-workspace.timer
```

Enable or disable the timer:

```bash
systemctl --user enable --now hp-personal-workspace.timer
systemctl --user disable --now hp-personal-workspace.timer
```

Stop or start the timer for the current WSL session without changing whether
it is enabled:

```bash
systemctl --user stop hp-personal-workspace.timer
systemctl --user start hp-personal-workspace.timer
```

The service is a one-shot unit. A `BLOCKED` or `FAILED` workflow exits with a
non-zero code, so systemd marks the service `failed`. The timer stays active
and starts the next run on schedule. Read the reason from the newest receipt or
the journal:

```bash
systemctl --user show hp-personal-workspace.service \
  -p ActiveState -p Result -p ExecMainStatus
```

`ExecMainStatus=2` means `BLOCKED`; `ExecMainStatus=1` means `FAILED`.

After a unit-file installation or update:

```bash
systemctl --user daemon-reload
systemctl --user reset-failed hp-personal-workspace.service
```

For a WSL system that must continue running outside an interactive login, user
lingering requires separate system-administration approval:

```bash
loginctl enable-linger "$USER"
loginctl show-user "$USER" -p Linger
```

Lingering alone does not start WSL after a Windows restart. The Windows task or
an equivalent authorized startup action must start the intended distribution.

## Windows Task Scheduler operation

The verified Windows schedule runs daily at **02:10 AM PHT**. `StartWhenAvailable`
handles missed execution, and `MultipleInstances IgnoreNew` prevents a second
Windows task instance from starting while one is running. The WSL workflow also
uses its own exclusive lock, so Linux- and Windows-triggered overlap is safe.

| Setting | HP value |
|---|---|
| Task name | `HP Personal Workspace - Daily Automation` |
| Program | `C:\Windows\System32\wsl.exe` |
| Arguments | `-d <distribution> --user <wsl-account> --exec /usr/bin/systemctl --user start hp-personal-workspace.service` |
| Trigger | Daily at 02:10 local time (UTC+8) |
| Principal | Existing Windows user, `Interactive` logon, `Limited` run level |
| Multiple instances | `IgnoreNew` |
| Missed runs | `StartWhenAvailable` enabled |

The task starts the systemd service rather than Python directly, so both
triggers use the same unit, umask, lock, logs and receipts.

Run the existing task manually:

```powershell
Start-ScheduledTask -TaskName 'HP Personal Workspace - Daily Automation'
Get-ScheduledTaskInfo -TaskName 'HP Personal Workspace - Daily Automation'
```

Inspect the task and its action:

```powershell
Get-ScheduledTask -TaskName 'HP Personal Workspace - Daily Automation' |
  Format-List TaskName,State,Description

Get-ScheduledTask -TaskName 'HP Personal Workspace - Daily Automation' |
  Select-Object -ExpandProperty Actions
```

Enable or disable the task:

```powershell
Enable-ScheduledTask -TaskName 'HP Personal Workspace - Daily Automation'
Disable-ScheduledTask -TaskName 'HP Personal Workspace - Daily Automation'
```

Stop a running instance:

```powershell
Stop-ScheduledTask -TaskName 'HP Personal Workspace - Daily Automation'
```

Stopping the task ends the Windows-side process. It does not disable the
Linux timer. Use `systemctl --user stop hp-personal-workspace.timer` in WSL when
both triggers must be paused.

`LastTaskResult` reflects the exit code of `wsl.exe`, which returns the result
of `systemctl --user start`:

| `LastTaskResult` | Meaning |
|---:|---|
| 0 | The workflow ended `SUCCESS` or `SKIP`. |
| 1 | The service failed, because the workflow ended `BLOCKED` or `FAILED`. Read the newest receipt for the reason. |

Inspect Task Scheduler events:

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-TaskScheduler/Operational' |
  Where-Object Message -like '*HP Personal Workspace - Daily Automation*' |
  Select-Object -First 30 TimeCreated,Id,LevelDisplayName,Message
```

The currently verified task uses an existing Windows user with **Interactive**
logon. It starts WSL through the installed distribution and invokes the existing
user-level systemd service. It is intentionally not a `SYSTEM` task and does not
bypass Windows security policy.

An Interactive task depends on the authorized Windows account session. A
logged-off `S4U` configuration is not assumed and requires separate credential
and policy compatibility validation.

Restart observation on 15 December 2026: Windows booted at about 07:20, after
the 02:00 and 02:10 trigger times had passed with no run. After logon, the
missed Windows task started at 07:25, WSL started, and the workflow service
ran once at 07:26. The run ended `BLOCKED` because the
sync repository had an uncommitted README draft, so the task recorded
`LastTaskResult` 1. Missed-run catch-up therefore works at the trigger level.
A clean `SKIP` or `SUCCESS` after a restart has not yet been observed.

## Guarded GitHub Synchronization

The private workflow does not push. Its final stage, synchronization
assessment, is a detection and clearance step. A future publication requires a
separate exact-content review covering:

- Candidate commit and direct parent.
- Git tree.
- Four approved public payload paths.
- Source and manifest SHA-256 values.
- Gitleaks result.
- Remote baseline and ancestry.
- Preservation of unrelated remote README and repository content.
- Authorized target branch and non-force publication command.

Publish the exact verified commit, never mutable `HEAD`, and stop immediately if
the remote baseline no longer matches the authorization.

## GitHub synchronization and publication

Synchronization is an independent stage. A changed private backup does not
authorize GitHub publication.

The recurring workflow:

1. Requires a clean sync-repository worktree, including no untracked files.
   Any uncommitted change, such as a README draft, makes every run `BLOCKED`.
2. Reads the explicitly authorized remote URL.
3. Fetches `refs/heads/main` into a private tracking reference.
4. Rejects unrelated or unexpected history: local `HEAD` must be an ancestor of
   remote `main`. A local candidate commit that is not yet published therefore
   makes runs `BLOCKED` with `remote history is unrelated or local
   reconciliation is behind` until it is published or removed by an approved
   operation.
5. Compares only the four approved publication paths in the private `input/`
   directory with remote `main`: the managed README block,
   `vscode/user/settings.json`, `vscode/extensions/extensions.txt` and
   `vscode/extensions/extensions-versions.txt`.
6. Reports pending publication with `BLOCKED` and reason
   `PUBLICATION_CANDIDATE_PENDING`, or `SKIP` with `ALREADY_SYNCHRONIZED`.
7. Never commits, rewrites history, force-pushes, or publishes automatically.

Changes under `copilot/` are backed up privately but are not part of this
assessment. Publishing Copilot files is always a manual, separately reviewed
operation.

Before a separately cleared publication, set the exact values for that
operation in the sync repository:

```bash
cd -- "$SYNC_REPOSITORY"
AUTHORIZED_REMOTE='git@github-noknok79:noknok79/vscode_settings.git'
AUTHORIZED_BASELINE='<exact-approved-baseline-commit>'
```

The sync repository's `origin` remote is intentionally disabled, so every
remote command uses `$AUTHORIZED_REMOTE` explicitly. Check the remote baseline:

```bash
git ls-remote "$AUTHORIZED_REMOTE" refs/heads/main
git fetch --no-tags "$AUTHORIZED_REMOTE" \
  refs/heads/main:refs/remotes/authorized/main
git log --oneline "$AUTHORIZED_BASELINE..refs/remotes/authorized/main"
git diff --name-status \
  "$AUTHORIZED_BASELINE" \
  refs/remotes/authorized/main
```

The authorized baseline is a required exact value supplied for that operation.
Stop if the remote result differs. Preserve all unrelated remote files and any
README content added remotely. Reconcile overlapping README changes deliberately
before creating a replacement candidate.

Create the candidate commit from the explicitly approved paths only:

```bash
git add -- README.md vscode/user/settings.json
git diff --cached --check
git diff --cached --stat
git commit -m '<reviewed commit message>'
VERIFIED_CANDIDATE=$(git rev-parse --verify 'HEAD^{commit}')
git show --no-patch --format='commit %H%ntree %T%nparent %P' "$VERIFIED_CANDIDATE"
gitleaks git . --log-opts="-1 $VERIFIED_CANDIDATE" --redact=100 --no-banner
```

Replace the `git add` paths with the exact paths in the clearance. Record the
commit, tree and parent, and confirm that the parent is the authorized
baseline and Gitleaks reports no leaks before requesting publication
clearance.

Use an exact verified commit, never `HEAD`, for a normal publication:

```bash
git push "$AUTHORIZED_REMOTE" \
  "$VERIFIED_CANDIDATE:refs/heads/main"
```

Do not add `--force` or `--force-with-lease`. Verify the result immediately:

```bash
git ls-remote "$AUTHORIZED_REMOTE" refs/heads/main
```

Publication clearance must identify the exact candidate commit, parent, tree,
manifest hashes, disclosure review, Gitleaks result, remote baseline, target
branch, and authorized publisher. A successful backup or restoration receipt is
not publication approval.

## Restoration models

### HP private, isolated restoration

Use the private `restore-private` mode only after exact authorization. It copies
the pinned 220-file private backup into the separate private destination and
does not modify active Windows VS Code or WSL Copilot directories. On HP this
restoration completed and was verified on 14 December 2026; see the constraints
in [Private orchestrator command reference](#private-orchestrator-command-reference).

Preview the verified private package first:

```bash
python3 "$ORCHESTRATOR" \
  --workspace "$PRIVATE_WORKSPACE" \
  --mode restore-dry-run
```

Verify the restored file count and compare every restored file with the
manifest of the latest backup package:

```bash
LATEST_BACKUP=$(find "$PRIVATE_WORKSPACE/backups" -mindepth 1 \
  -maxdepth 1 -type d -name 'backup-*' -printf '%T@ %p\n' |
  sort -n | tail -n 1 | cut -d' ' -f2-)

find "$PRIVATE_WORKSPACE/restored" -type f | wc -l
jq '.entries | length' "$LATEST_BACKUP/snapshot-manifest.json"
jq -r '.entries[] | "\(.sha256)  \(.path)"' "$LATEST_BACKUP/snapshot-manifest.json" |
  (cd "$PRIVATE_WORKSPACE/restored" && sha256sum --check --quiet --strict)
```

Both counts must be `220`, and the last command must exit `0` without output.
Any `FAILED` line is a content difference to investigate, not to overwrite.

The private backup and public Git tree are distinct sources. In particular, a
public README may contain remote additions that are absent from the private
backup README. Validate each source against its own manifest or Git tree.

### HP active-configuration restoration

Restoring into the active HP Windows VS Code profile or the WSL `~/.copilot`
directory uses the published launcher described in
[Windows and WSL restoration](#windows-and-wsl-restoration). It has not been
run against active HP configuration and remains disabled pending separate
destination, backup, rollback and runtime-acceptance approval. Use the private
`restored/` copy only as an inspection source.

### Restoring prompt files on another machine

On a receiving machine, begin with the reviewed public clone and pinned commit.
Restore only prompt files into an isolated staging directory first:

```bash
mkdir -m 0700 -p "$HOME/prompt-restore-preview/copilot"
cp -a vscode-settings-source/copilot/prompts \
  "$HOME/prompt-restore-preview/copilot/"
```

Verify copied bytes against the pinned Git tree:

```bash
git -C vscode-settings-source ls-tree -r HEAD -- copilot/prompts
git diff --no-index \
  vscode-settings-source/copilot/prompts \
  "$HOME/prompt-restore-preview/copilot/prompts"
```

The `diff --no-index` command returning `0` indicates byte-identical restored
prompt files; a nonzero result must be reviewed as content difference rather
than ignored.

Promotion into active Copilot prompt locations remains a separate operation and
requires destination, backup, rollback, and runtime-acceptance approval. Merely
downloading or staging prompts does not import credentials or chat history.

### Public repository download and verification

A receiving machine can pin the reviewed commit:

```bash
git clone --no-checkout \
  https://github.com/noknok79/vscode_settings.git \
  vscode-settings-source

git -C vscode-settings-source checkout --detach \
  ab1bb2c0d49cc710c67891abf311b681886a58fa

git -C vscode-settings-source rev-parse HEAD
git -C vscode-settings-source fsck --full --no-reflogs
git -C vscode-settings-source status --short --branch
```

Inspect the published restoration implementation:

```bash
python3 -m py_compile vscode-settings-source/restore_files.py
bash -n vscode-settings-source/restore.sh
sha256sum \
  vscode-settings-source/Restore-Copilot.ps1 \
  vscode-settings-source/restore.sh \
  vscode-settings-source/restore_files.py
```

### Windows and WSL restoration

`Restore-Copilot.ps1` coordinates the published Bash and Python helpers. Run it
from Windows PowerShell in the downloaded repository, not inside WSL. Its
supported parameters are `-Distro` (default `Ubuntu`), `-CodeCommand` (default
`code.cmd`), `-RestoreCliSettings` and `-Mode`:

| `-Mode` | Actions |
|---|---|
| `Audit` | Read-only environment and health audit |
| `Restore` | Prerequisite check, then prepare, review, apply and verify configuration files |
| `Install` | Prerequisite check, then the approved Copilot CLI installation step |
| `Full` | `Restore`, `Install` and the interactive Windows Local extension step |
| Omitted | Legacy behavior: `Full` with the WSL `root` account |

Every mode except `Audit` checks for missing Ubuntu packages and installs them
only after you type `INSTALL`. With `-Mode`, the launcher targets the default
WSL user, or `root` when only `root` has a `~/.copilot` directory, and asks when
both have one.

Its audit mode is read-only:

```powershell
.\Restore-Copilot.ps1 -Distro Ubuntu -Mode Audit
```

The published `Restore` mode requires interactive review and later writes to
active configuration targets:

```powershell
.\Restore-Copilot.ps1 -Distro Ubuntu -Mode Restore
```

`Restore` authenticates through the `github-noknok79` SSH alias, clones the
**current** remote `main` into `$HOME/copilot-restore-<32 hexadecimal
characters>/source`, writes a file plan, and asks you to type `PREPARE` and
then `RESTORE`. It does not use the commit pinned in
[Public repository download and verification](#public-repository-download-and-verification).
Compare the printed `Prepared commit` with the reviewed commit and cancel if
they differ.

On a new machine, stop before this command until all of these are separately
approved:

- Backup of existing Windows and WSL configuration.
- Exact Windows VS Code User directory.
- Intended WSL account and canonical `HOME`.
- Intended Copilot destinations.
- Remote source commit and generated file plan.
- File replacement and rollback scope.
- Separate CLI/extension installation decisions.

No extension inventory should be interpreted as permission to install an
extension. Windows Local extensions and WSL extensions have distinct scopes.

After approved restoration, verify hashes and functionality before removing the
rollback inventory:

```bash
python3 vscode-settings-source/restore_files.py verify "$RUN_DIRECTORY"
```

The exact run directory is printed by the launcher and must be preserved. Refer
to Section 4 for its documented rollback command.

### Lenovo and other machine restoration

No Lenovo operation has been executed. Under Option C, a secondary machine is a
read-only restoration consumer. Use this order and stop at any failed check:

1. Confirm the machine runs Windows with WSL Ubuntu 22.04 or newer, VS Code
   stable, and Python 3.9 or newer in WSL, and that `COPILOT_HOME` is not set.
2. Configure the `github-noknok79` SSH alias as described in
   [GitHub SSH configuration](#github-ssh-configuration). The launcher stops
   unless the greeting names `noknok79`.
3. Download and pin the reviewed commit as described in
   [Public repository download and verification](#public-repository-download-and-verification),
   then run the syntax checks and record the script hashes.
4. Optionally stage and compare prompt files as described in
   [Restoring prompt files on another machine](#restoring-prompt-files-on-another-machine).
5. Run `.\Restore-Copilot.ps1 -Distro <distribution> -Mode Audit` from the pinned
   clone and review every `NOT VERIFIED` item.
6. Obtain separate approval for the active targets, backups and rollback scope
   listed above.
7. Close VS Code, pause Settings Sync, then run `-Mode Restore`. Confirm the
   printed `Prepared commit` and review every file in the plan before typing
   `RESTORE`.
8. Run `verify`, complete the runtime acceptance in Section 11, and keep the run
   directory until sign-off.

A secondary machine must not run the private orchestrator, commit or push.

### VS Code settings and extensions

| Backup path | Restored target | Notes |
|---|---|---|
| `vscode/user/settings.json` | Windows `%APPDATA%\Code\User\settings.json` (default profile) | Required by the launcher |
| `vscode/user/keybindings.json` | Windows `%APPDATA%\Code\User\keybindings.json` | Restored when tracked |
| `vscode/user/snippets/` | Windows `%APPDATA%\Code\User\snippets\` | Restored when tracked |
| `vscode/remote/settings.json` | WSL `~/.vscode-server/data/Machine/settings.json` | Restored when tracked |
| `vscode/extensions/extensions.txt` | Not copied; used as the extension inventory | 103 extension IDs |
| `vscode/extensions/extensions-versions.txt` | Not used by the launcher | 103 `id@version` records for reference |

Only `-Mode Full` offers extension installation. It lists the inventory and
installs only the Windows Local extension IDs you type, using
`code --install-extension`, then confirms each ID with `code --list-extensions`.
The inventory has no scope metadata, so WSL or remote extensions must be
reviewed separately. Pinned versions are not installed. Rollback restores
configuration files only and never uninstalls software or extensions.

### GitHub Copilot configuration restoration

| Backup path | Restored target in the selected WSL account |
|---|---|
| `copilot/agents/`, `copilot/instructions/`, `copilot/prompts/`, `copilot/skills/`, `copilot/hooks/` | Same folders below `~/.copilot/` |
| `copilot/config/mcp-config.json` | `~/.copilot/mcp-config.json` |
| `copilot/config/settings.json` | `~/.copilot/settings.json`, only with `-RestoreCliSettings` |

The launcher refuses a backup that lacks `mcp-config.json`, the VS Code
settings file or any of the five Copilot categories. The MCP configuration is
restored from the public repository's tracked copy; the private 220-file backup
does not contain `copilot/config/`. It also stops when a
mapped file looks like a secret or uses a credential, key, session-state, cache
or authentication filename or directory. Paths outside the mapping, such as
chat history, are never restored. Restored files do not sign you in.
Authenticate Copilot CLI and VS Code with the intended account separately.

After restoration, confirm discovery with the published health check:

```bash
python3 -B vscode-settings-source/scripts/copilot-health-check.py --home "$HOME/.copilot"
```

Review MCP server commands and hooks before first use. Hash equality does not
prove that MCP servers, hooks or the Copilot account work.

## Multi-machine operating model (Option C)

```mermaid
flowchart LR
  A[HP primary backup machine] -->|validate and private backup| B[Private versioned backup]
  A -->|separate exact-content clearance| C[Public GitHub snapshot]
  C -->|pin and verify commit| D[Lenovo restoration machine]
  C -->|pin and verify commit| E[Future restoration machines]
  D --> F[Isolated restore destination]
  E --> G[Isolated restore destination]
  F -->|separate approval| H[Active Lenovo configuration]
```

- **HP:** backup, validation, receipt retention and separately cleared
  publication.
- **Lenovo:** read-only download, verification, isolated staging and restoration
  unless separate write/publication authority is granted.
- **Future machines:** use the same pin, verify, stage, approve and restore
  sequence.
- **Option C:** no secondary machine receives implicit publication or active
  configuration authority.

## Operational status and troubleshooting

| Status/symptom | Meaning | Action |
|---|---|---|
| `SKIP` with no changes | Input matches the latest backup and no approved publication difference is pending. | Review receipts; no duplicate backup is needed. |
| `BLOCKED` pending publication | Content differs from an approved remote state. | Preserve the remote changes, reconcile, and obtain new exact-candidate clearance. |
| `BLOCKED` lock message | Another workflow execution owns the lock. | Do not delete the lock; allow the active execution to finish and inspect its receipt. |
| `BLOCKED`: `sync repository worktree is not clean` | The sync repository has uncommitted or untracked files, such as a README draft. Every scheduled run exits 2, the systemd service shows `failed`, and the Windows task records `LastTaskResult` 1. | Publish the change through the guarded procedure, or move the draft to a private location outside the sync repository. Never discard it with `git reset` or `git clean`. |
| `BLOCKED`: `remote history is unrelated or local reconciliation is behind` | Local `HEAD` is not an ancestor of remote `main`, for example after an unpublished local commit. | Stop. Inspect both commits; publish the cleared candidate or reconcile without force push. |
| `BLOCKED`: `authorized remote main unavailable` or a Git fetch error | GitHub, SSH or the host alias is unavailable. | Check `ssh -T git@github-noknok79` and network access; rerun later. |
| Remote main divergence | Remote baseline changed after authorization. | Stop. Fetch, inspect ancestry and reconcile without force push. |
| `FAILED`: inventory error | A path was added, removed or renamed, or a file is a symbolic link, hard link, excluded file or oversized. | Restore the approved file set; new paths require a reviewed inventory change. |
| `FAILED`: `validation workspace already exists` | A previous validation was interrupted and left `.validation/` behind. | Inspect it, confirm no workflow is running, then move it out of the workspace for review. |
| `FAILED`: `settings are not canonically sanitized` | `input/vscode/user/settings.json` is not sorted, two-space indented JSON with a final newline. | Reformat through the approved source and rerun. |
| Gitleaks finding | Candidate content is not cleared. | Stop; inspect the redacted finding and remediate through the approved source. |
| Manifest mismatch | Source file bytes, inventory or manifest hash differ. | Stop and preserve the package; do not modify hashes to make validation pass. |
| `restore-dry-run`: `restore preview must be new` | `restore-preview/` exists in the workspace. | Inspect and move that directory; the dry run copies nothing. |
| Exit 2: `workspace must be mode 0700` or `workspace owner mismatch` | The workspace or `input/` is not mode `0700` or not owned by the current account. | Correct ownership and mode; do not widen permissions. |
| Windows `LastTaskResult` 1 | The workflow ended `BLOCKED` or `FAILED`. | Read the newest receipt; the task itself started correctly. |

### Backup verification and common failures

Inspect the latest private manifest and automation results:

```bash
LATEST_BACKUP=$(find "$PRIVATE_WORKSPACE/backups" -mindepth 1 \
  -maxdepth 1 -type d -name 'backup-*' -printf '%T@ %p\n' |
  sort -n | tail -n 1 | cut -d' ' -f2-)

sha256sum "$LATEST_BACKUP/snapshot-manifest.json"
jq -r '.entries[] | "\(.sha256)  \(.path)"' "$LATEST_BACKUP/snapshot-manifest.json" |
  (cd "$LATEST_BACKUP/files" && sha256sum --check --quiet --strict)
find "$PRIVATE_WORKSPACE/automation/logs" -type f -printf '%T@ %p\n' |
  sort -n | tail -n 5
find "$PRIVATE_WORKSPACE/automation/receipts" -type f -printf '%T@ %p\n' |
  sort -n | tail -n 5
```

The `sha256sum --check` command verifies every backed-up file against the
manifest and must exit `0` without output. It was verified on HP on
15 December 2026 for all 220 files.

If validation stops:

1. Preserve the failed receipt and log.
2. Confirm the 220-file inventory and each manifest hash.
3. Inspect Gitleaks output without exposing a detected value.
4. Check for symlinks, missing paths, unexpected paths, or non-private backup
   directories.
5. Resolve the source or approval issue and rerun validation.
6. Never change a manifest hash to match altered content.

Execution lock files are not status signals to delete. Their ownership and mode
must remain private. A `BLOCKED` lock result means a concurrent run owns the
lock; inspect the active process and wait for its receipt.

### Saved prompt files versus conversation history

A saved prompt file is a reviewed file under `copilot/prompts/`, such as a
`.prompt.md` definition that can be copied and versioned. A chat conversation
is runtime history stored outside the approved prompt inventory.

The backup and restoration model intentionally excludes:

- Chat transcript files and conversation databases.
- Session-state directories and sidebar session state.
- Authentication tokens, account credentials, and OAuth state.
- Copilot permissions, MCP secrets, caches, and transient runtime data.

Saving a prompt definition is therefore not the same as exporting a prior
conversation. Do not copy a session database into a prompt folder or publication
candidate.

### Windows Task Scheduler error `0x80070569`

This error indicates a logon-type failure, commonly encountered when a task
configured for a Service-for-User (`S4U`) or logged-off launch cannot authenticate
the principal. Do not bypass security policy or repeat credential attempts.
Use the verified Interactive task configuration if that is the applicable
authorization model.

### WSL unavailable

Check registration and startup:

```powershell
wsl.exe --list --verbose
wsl.exe -d Ubuntu --user root --exec /usr/bin/systemctl is-system-running
```

If the distribution is stopped, the Windows task action starts it by invoking
the selected distribution. If WSL registration, Windows update state, or the
distribution is damaged, preserve the evidence and repair it through an
approved Windows/WSL procedure before retrying the workflow.

## Current operational limitations

- The managed workspace can be historical-derived reconciliation rather than a
  fresh acquisition from active settings. The workflow must not relabel it as
  fresh.
- Chat/session history is excluded and must not be restored.
- Every future publication requires a new exact-content review and authorization.
- Active Windows or WSL configuration restoration requires a separate target,
  rollback and runtime-acceptance approval.
- Logged-off Windows execution is not assumed; the verified Windows task uses
  Interactive logon.
- Missed-run catch-up after a Windows restart started the workflow on
  15 December 2026, but that run ended `BLOCKED` because of an uncommitted
  README draft. A clean post-restart `SKIP` or `SUCCESS` has not been observed.
- No automation commits or pushes. Synchronization assessment covers only the
  managed README block, the VS Code settings file and the two extension
  inventories; Copilot file changes are not reported as pending publication.
- Adding, renaming or removing an approved path requires a reviewed
  orchestrator inventory change.
- Hash equality and isolated file verification do not prove runtime
  authentication, MCP behavior, hook behavior, extension compatibility, or
  user-facing Copilot functionality.
- Actual private isolated restoration has passed. Active VS Code or Copilot
  restoration remains disabled pending separate destination and rollback
  approval.
- Lenovo execution has not occurred.

Sections 1–14 below and the 3 December 2026 section above are the earlier
restoration and maintenance runbook. They remain for reference. Where they
differ from the operational sections, the operational sections govern. In
particular, the backup update procedure in Section 10 is superseded by
[Guarded GitHub Synchronization](#guarded-github-synchronization), and the
`restore_vscode_settings_8C2.py` helper named in the 3 December 2026 section is
not part of this repository.

## 1. Choose your workflow

| Goal | Sections |
|---|---|
| **Start a fresh-machine restoration** | **Quick Start**, then 2–4 and 11 |
| Restore Windows VS Code and WSL Copilot configuration | 2–6, 11 |
| Restore DevSecOps skill **and applications** | 2–3, 7, **7.1**, 11 |
| Restore Technical Writer | 2–3, 8, 11 |
| Use six-phase script/pipeline refactoring | 9 |
| Maintain and back up future changes | 10 |

## Quick Start: Efficient Installation and Restoration

One **Windows PowerShell entry point** coordinates the existing Bash/Python restoration scripts. The new mode flow has isolated tests but has not been validated on a second Windows/WSL machine. The launcher does not install the complete DevSecOps toolchain; use Section 7.1 for separately approved tools.

### Quick Start A. Prepare Windows and WSL

1. Install Windows VS Code Stable, WSL Ubuntu, and the VS Code WSL extension using official installers and authorized package sources. On a new Windows machine, install WSL using the supported `wsl --install` procedure if not already present. Restart when prompted.
2. Open standalone Windows PowerShell and check the installed WSL distribution and VS Code command:

```powershell
wsl.exe --list --verbose
Get-Command code.cmd -ErrorAction SilentlyContinue
$PSVersionTable.PSVersion
```

3. Select the actual distro name, for example `Ubuntu` or `Ubuntu-24.04`, and verify the default Linux account:

```powershell
wsl.exe --distribution Ubuntu --exec whoami
wsl.exe --distribution Ubuntu --exec printenv HOME
```

4. Set up the approved `github-noknok79` SSH identity in the selected WSL account without overwriting another GitHub identity. Verify the published GitHub host-key fingerprint and repository access. Do not copy private keys or OAuth tokens from Git.

### Quick Start B. Obtain the restoration scripts

The launcher requires `Restore-Copilot.ps1`, `restore.sh`, and `restore_files.py` together in a **Windows-accessible working directory**. Include `scripts/copilot-health-check.py` for the optional health check. You may obtain them from the reviewed sanitized repository, but inspect their content before executing anything. The repository's `copilot/`, `vscode/`, and `wsl/` directories are the backup payload, not a substitute for the launcher.

If cloning from WSL, use the verification procedure in Section 3. For a Windows PowerShell launcher, select a reviewed directory that Windows can access, such as a folder on the Windows filesystem or an accessible WSL share. **Do not assume a Linux `/root/...` path is a native Windows PowerShell path.**

### Quick Start C. Run the PowerShell launcher

From **standalone Windows PowerShell**, in the directory containing the three scripts:

```powershell
$Required = @('Restore-Copilot.ps1','restore.sh','restore_files.py')
foreach ($Name in $Required) {
    if (-not (Test-Path -LiteralPath (Join-Path (Get-Location) $Name) -PathType Leaf)) {
        throw "Missing restoration file: $Name"
    }
}
.\Restore-Copilot.ps1 -Distro Ubuntu -Mode Full
```

Replace `Ubuntu` with the exact distro name. Follow the actual prompts:

1. If required packages are missing, type **`INSTALL`** only after approving the displayed package list. Non-root accounts need authorized `sudo` access.
2. Type **`PREPARE`** only after reviewing prerequisites, source identity, and clone plan.
3. Inspect the generated file plan, source commit, target paths, hooks, MCP commands, and existing files from a separate terminal. Type **`RESTORE`** only after approving replacements. Preserve the printed run directory.
4. If Copilot CLI is missing, type **`INSTALL`** only if authorized; Enter defers it. Enter only approved extension IDs, or Enter to defer. Extension scope matters: Windows Local and WSL are different.
5. Read the verification report. Do not claim runtime success from matching file hashes alone.

**Failure rule:** Stop on an error, retain the run directory, review `rollback.json`, and use the documented rollback path. Never bypass enterprise PowerShell execution policy or automatically delete a working configuration.

### Quick Start D. Install DevSecOps applications in WSL

The launcher restores configuration, but the published baseline **does not include a verified all-in-one DevSecOps installer**. Follow Section **7.1** for approved installation of missing Bash, Python, ShellCheck, Terraform, TFLint, Checkov, Trivy, Gitleaks, Helm, kubectl, and Azure CLI tools as applicable.

Use the read-only dependency audit in Section 7.1.12 **before installing**. Install only missing, project-required tools, one vendor-supported method at a time. Never assume Docker, PowerShell, Bicep, or every optional scanner is required.

### Quick Start E. Verify functionality

After restoration:

- Confirm the WSL user, Copilot account, VS Code profile, and Windows/WSL extension scopes.
- Compare restored files to the selected Git snapshot with SHA-256.
- Check executable modes and run relevant Bash/Python syntax tests.
- Confirm agents, prompts, instructions, and skills are discoverable in the **intended** Copilot runtime.
- Test `/simplify-pipeline` on a safe sample and verify that it stops after the proposal.
- Run a non-destructive DevSecOps fixture and inspect the actual JSON report and exit code.
- Exercise approved MCP and hook checks separately; do not restore credentials.
- Complete Section 11 before declaring the machine restored.

### Operating modes

```powershell
.\Restore-Copilot.ps1 -Distro Ubuntu -Mode Audit
.\Restore-Copilot.ps1 -Distro Ubuntu -Mode Install
.\Restore-Copilot.ps1 -Distro Ubuntu -Mode Restore
.\Restore-Copilot.ps1 -Distro Ubuntu -Mode Full
```

| Mode | Behavior |
|---|---|
| Audit | Read-only checks of the selected account's environment and available health checker; does not clone, install or restore. Starting WSL may start the distribution. |
| Restore | Approve any missing core Ubuntu packages, then prepare, review and restore files with rollback and hash verification. No CLI or extension installation. |
| Install | Approve missing core packages and, separately, missing Copilot CLI. Does not clone or restore configuration. |
| Full | Audit, restore, then check/install Copilot CLI and optionally install selected Windows Local extensions. |

Omitting `-Mode` preserves the legacy Full workflow and root target: `.\Restore-Copilot.ps1 -Distro Ubuntu`. Explicit modes discover the default WSL user; if only root has an existing Copilot configuration, root is selected. If both have one, select the intended account. The selected account's `HOME` must match its account database entry, be owned by the user, and be a canonical path without symlinks. `COPILOT_HOME` overrides and non-Ubuntu or pre-22.04 distributions are not supported.

The launcher prints PASS, FAIL, SKIPPED and NOT VERIFIED results and stops on failures. The health checker requires Python and PyYAML; it is NOT VERIFIED if unavailable. A failed pre-restore health check stops the launcher; investigate before proceeding. The audit does not authenticate or prove repository access, subscription, software compatibility, or runtime behavior. The optional CLI installer records its download's SHA-256 but that hash is not publisher authentication. Existing core packages and Copilot CLI are not upgraded; VS Code may update explicitly selected extensions.

Environment PASS means the audited tools, PyYAML, VS Code command and default-profile directory were available at audit time, not that authentication or runtime functionality was verified. Unavailable audit items produce NOT VERIFIED without stopping other modes; the standalone `restore.sh audit` returns 3 in that case. The Windows profile must be a canonical path on a mounted local Windows drive; custom WSL automount roots are supported, but network shares and unrecognized mount types are rejected.

The isolated regression suite defaults to PowerShell 7 (`pwsh`) for launcher tests. From WSL, set `TEST_PWSH_RUNTIME=windows-powershell-5.1` to select `powershell.exe` explicitly; `TEST_PWSH` optionally specifies its executable path. The suite checks the runtime identity and reports launcher tests as NOT VERIFIED if the runtime is unavailable or Windows PowerShell execution policy is Restricted. It never changes or bypasses execution policy.

### Manual fallback

If the PowerShell launcher is unavailable or blocked by approved policy, use the verified Git clone from Section 3, the conservative selective restoration in Section 5, and the per-tool installation procedures in Section 7.1. Do not copy all of `/root/.copilot` wholesale or import authentication state.

---

## 2. Prerequisites and identities

- Windows VS Code Stable, WSL Ubuntu 22.04+, Windows PowerShell, Git, SSH, and Python 3.
- The legacy launcher targets `root`; explicit modes select a WSL account as described above. Set up the backup SSH alias for that account.
- Keep personal backup `noknok79`, Copilot CLI `dbg-mark-villanueva`, and corporate GitHub `mark-a-b-villanueva_accent` separate. Verify GitHub's official SSH host-key fingerprint before trusting it.
- Git SSH, Copilot subscription, and MCP authentication are different identities.
- Before full restoration, review the scripts, close VS Code/Copilot CLI, and pause Settings Sync.

```bash
whoami
printf 'HOME=%s\nCOPILOT_HOME=%s\n' "$HOME" "${COPILOT_HOME:-<unset>}"
cat /etc/os-release | grep -E '^(NAME|VERSION_ID|VERSION_CODENAME)='
dpkg --print-architecture
git --version
python3 --version
ssh -T git@github-noknok79
```

A successful GitHub SSH greeting may return status 1. Verify the greeting identifies `noknok79`.

## 3. Download and verify the current GitHub snapshot

**Current recovery checkpoint:** `68c5b1bf2e8c6072116de552eab4e51a10c0daef`. The old history was replaced. Historical commits `6cc087d`, `8c073e6`, and `271f691` are **not** current restoration targets.

```bash
bash --noprofile --norc <<'SCRIPT'
set -euo pipefail
REMOTE='git@github-noknok79:noknok79/vscode_settings.git'
EXPECTED='68c5b1bf2e8c6072116de552eab4e51a10c0daef'
CLONE="/root/vscode_settings_review_$(date +%Y%m%d-%H%M%S)"
git clone --branch main --single-branch "$REMOTE" "$CLONE"
test "$(git -C "$CLONE" rev-parse HEAD)" = "$EXPECTED"
test "$(git ls-remote --exit-code "$REMOTE" refs/heads/main | awk '{print $1}')" = "$EXPECTED"
git -C "$CLONE" fsck --full --no-reflogs
test -z "$(git -C "$CLONE" status --porcelain)"
test "$(git -C "$CLONE" ls-files | wc -l)" -eq 230
gitleaks git "$CLONE" --redact=100 --no-banner --no-color
printf 'PASS: verified clone %s at %s\n' "$CLONE" "$EXPECTED"
SCRIPT
```

This verifies the pinned commit, Git integrity, inventory count, and scanner results, not runtime functionality. If `main` legitimately advances, review and record the new approved checkpoint instead of silently bypassing the pinned check.

## 4. Full automated restoration

Keep these three restore implementation files together at the chosen working-directory root:

```text
Restore-Copilot.ps1
restore.sh
restore_files.py
scripts/copilot-health-check.py  # optional, requires PyYAML
```

The launcher clones the separate payload (`copilot/`, `vscode/`, `wsl/`). Review script-relative paths and the restoration allowlist. From standalone Windows PowerShell in the directory containing the three files:

```powershell
$Required = 'Restore-Copilot.ps1','restore.sh','restore_files.py'
foreach ($Name in $Required) {
    if (-not (Test-Path -LiteralPath (Join-Path (Get-Location) $Name) -PathType Leaf)) {
        throw "Missing: $Name"
    }
}
.\Restore-Copilot.ps1 -Distro Ubuntu -Mode Full
```

Use the exact installed WSL distribution name. Follow the launcher's approval gates:

1. **INSTALL:** separately approve any missing packages, then **PREPARE** to approve cloning, not file replacement.
2. Review the plan, commit, destinations, hooks, MCP definitions, and machine-specific settings.
3. **RESTORE:** authorize only reviewed replacements; preserve the printed run directory and rollback inventory.
4. **INSTALL (optional):** authorize a missing Copilot CLI or select Windows-local extensions separately. WSL extensions need their own scope review.
5. Inspect `verification.json`, `rollback.json`, and other reports. File hashes alone do not establish runtime success.

Do not bypass PowerShell execution policy, overwrite authentication, run `rm -rf ~/.copilot`, or use `rsync --delete`.

Explicit rollback from a WSL shell running as the same selected account, substituting the actual script and run paths:

```bash
bash /path/to/restore.sh rollback "$HOME/copilot-restore-<actual-run-id>"
```

Type `ROLLBACK` only after reviewing the inventory. Rollback checks hashes and refuses conflicting changes; it does not automatically reverse installed applications or extensions. If apply failed partway through, keep the run directory and inspect `rollback.json` before deciding whether to roll back. The full launcher has not been verified end-to-end on a second machine.

## 5. Manual selective restoration

Use when only a few reviewed files are missing. Reject symlinks, preserve differing destinations, and verify bytes and executable modes. Set `CLONE` to the verified checkout from Section 3:

```bash
SRC="$CLONE/copilot/skills/devsecops-validation/SKILL.md"
DST="$HOME/.copilot/skills/devsecops-validation/SKILL.md"
test -s "$SRC"
if [ -e "$DST" ]; then
  cmp -s "$SRC" "$DST" || { echo 'STOP: Existing file differs'; exit 1; }
else
  mkdir -p "$(dirname "$DST")"
  cp -p "$SRC" "$DST"
fi
cmp -s "$SRC" "$DST" && echo 'PASS: File bytes match'
```

Never blindly restore SSH configuration, shell profiles, corporate settings, MCP credentials, or machine-specific Windows paths.

## 6. Sanitized inventory and security model

**230 tracked files** at the verified commit, including:

| Definition category | Verified count |
|---|---:|
| Agents (`*.agent.md`) | 21 |
| Instructions (`*.instructions.md`) | 16 |
| Prompts (`*.prompt.md`) | 27 |
| Skills (`SKILL.md`) | 46 |
| Hook JSON configurations | 10 |

These 120 definitions are part of the 230 files, alongside scripts, references, settings, and restoration files. Compare against the selected Git commit, not older inventory counts.

Excluded from the new history: session-state, sidebar sessions, session databases, logs, lock files, caches, Python bytecode, the `#.agent.md` placeholder, and Windows `Zone.Identifier`/GUID metadata. Markdown permissions were normalized; required executable scripts retained executable modes.

**History remediation (13 November 2026):** Old `main` at `271f691` was replaced with the isolated sanitized history ending at `31ddb70`. A fresh GitHub clone passed `git fsck`, 230-file inventory, and Gitleaks with zero findings. Old Git objects may still exist in GitHub caches, other refs, or clones. Rotate confirmed exposed credentials and follow applicable reporting procedures.

Private old-history artifacts, **never republish**:

```text
/root/copilot-git-recovery-20261113-232147/repository.git
/root/copilot-git-recovery-20261113-232147/recovery.bundle
/root/vscode_settings_old-20261113-234030
```

Active configuration `/root/.copilot` was not modified by Git history migration. Current clean backup checkout: `/root/vscode_settings_clean`.

## 7. DevSecOps validation skill

**Destination:** `~/.copilot/skills/devsecops-validation/`  
**Backup:** `copilot/skills/devsecops-validation/`

```text
devsecops-validation/
├── SKILL.md
├── references/validation-policy.md
└── scripts/
    ├── validate.sh
    ├── results.sh
    ├── report.py
    └── publish.py
```

The original-machine validator baseline SHA-256 was `261bbbe26e32097be09162989ca957b0e6aeca991bd28f48426d98c70ac191bf`. Check this only when restoring that exact content. Six files were previously hash-verified, and 16 isolated regression scenarios passed. The sanitized backup retained the validator and executable mode.

The skill supports applicable Bash, Terraform, IaC, Kubernetes, Helm and secret scanning. A skipped or unavailable scanner is **not** a pass. The external toolchain must be installed separately using Section 7.1.


### Phase 7: DevSecOps Validation Optimization (15 November 2026)

**Status:** Completed, validated, and installed globally.

The optimization consolidated three result-recording implementations
into a shared function, `devsecops_record_result()`.

Existing interfaces remain unchanged:

- `record_mode_result()`
- `record_validation_result()`
- `record_security_result()`

The refactoring reduced `validate.sh` by 23 lines
(7 insertions and 30 deletions).

#### Validation Results

| Test Category | Passed |
|---|---:|
| Initial regression tests | 14 |
| Behavioral comparisons | 3 |
| Recording-function comparisons | 16 |
| Gitleaks integration | 2 |
| Helm integration | 3 |
| Checkov integration | 2 |
| Trivy integration | 2 |
| Production smoke tests | 2 |
| **Total** | **44/44** |

All completed tests passed. Tested JSON outputs and exit codes
remained consistent between the original and optimized implementations.

Concurrent publishing, interruption recovery, and exhaustive scanner
failure scenarios remain outside the verified scope.

#### Installed Validator

Global location:

`/root/.copilot/skills/devsecops-validation/scripts/validate.sh`

Backup repository location:

`copilot/skills/devsecops-validation/scripts/validate.sh`

Production rollback backup:

`/root/.copilot/skills/devsecops-validation/scripts/validate.sh.pre-phase7-promotion`

Optimized SHA-256:

`b0ad4932f9bb8ef7c2a137d4b48bfb84eda6fff77eac710bd12b265a207a77cc`

Historical SHA-256:

`261bbbe26e32097be09162989ca957b0e6aeca991bd28f48426d98c70ac191bf`

#### Verification and Recovery

Verify the active validator and repository backup using `sha256sum`.
Run `bash -n`, ShellCheck, and functional regression tests after changes.

Preserve the original rollback backup until recovery verification
is complete. Never automatically deploy, commit, or push changes.

## 7.1 DevSecOps Toolchain Installation and Restoration

### 7.1.1 Principles and installation order

The backup contains **configuration and scripts, not installed Linux packages**. After a PC reformat, first install WSL Ubuntu and restore the configuration, then audit installed tools, install only the missing approved dependencies, and run safe fixture tests.

**Recommended order:**

1. Confirm Ubuntu release and architecture (`/etc/os-release`, `dpkg --print-architecture`).
2. Install core Ubuntu packages.
3. Install Terraform and ShellCheck.
4. Install TFLint, Checkov, Trivy, Gitleaks and Helm as required.
5. Install kubectl and Azure CLI only for relevant workflows.
6. Install Docker, PowerShell, Bicep CLI or additional scanners only when needed.
7. Record versions and run the non-destructive acceptance checks below.

Do not blindly reinstall tools that already work. Use signed vendor repositories or verified release binaries; do not run unreviewed `curl | bash`. Pin compatible versions when projects require them. All commands below are **manual examples**, not an unattended installer. Review each before running; commands that install packages or write under `/etc` or `/usr/local/bin` change the machine.

### 7.1.2 Core Ubuntu packages

**Read-only preflight:**

```bash
cat /etc/os-release | grep -E '^(NAME|VERSION_ID|VERSION_CODENAME)='
dpkg --print-architecture
id -u
command -v apt-get
```

**Install (requires approval; root WSL shown):**

```bash
apt-get update
apt-get install -y ca-certificates curl wget gnupg git python3 python3-venv \
  python3-pip pipx jq shellcheck unzip tar lsb-release
```

If not running as root, use `sudo` for the `apt-get` commands. Do not run a general `apt upgrade` as part of restoring one toolchain without separate approval.

**Verify:**

```bash
bash --version | head -n 1
python3 --version
git --version
shellcheck --version
jq --version
pipx --version
```

### 7.1.3 Terraform CLI (HashiCorp signed APT repository)

Review the current [HashiCorp installation instructions](https://developer.hashicorp.com/terraform/install) and signing-key fingerprint before installation. The following is an Ubuntu APT pattern:

```bash
# As root in WSL Ubuntu; skip if Terraform is already installed and approved.
install -d -m 0755 /usr/share/keyrings
curl -fsSL https://apt.releases.hashicorp.com/gpg \
  | gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
# Verify the key fingerprint against HashiCorp's current official documentation.
CODENAME=$(. /etc/os-release; echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
printf 'deb [arch=%s signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com %s main\n' \
  "$(dpkg --print-architecture)" "$CODENAME" \
  > /etc/apt/sources.list.d/hashicorp.list
apt-get update
apt-get install -y terraform
terraform version
```

If the Ubuntu release is unsupported, stop and use the vendor's verified binary method. Never substitute another Ubuntu codename without reviewing compatibility.

### 7.1.4 TFLint (verified release asset)

The TFLint project publishes binary archives, checksums and GitHub artifact attestations. Select the asset matching the WSL architecture and a reviewed version from [TFLint releases](https://github.com/terraform-linters/tflint/releases). For an **amd64** system, the project documents this release-asset workflow:

```bash
# Run in an empty temporary directory; inspect the release and asset names first.
mkdir -p /tmp/tflint-install-review
cd /tmp/tflint-install-review
curl -fL -O https://github.com/terraform-linters/tflint/releases/latest/download/tflint_linux_amd64.zip
curl -fL -O https://github.com/terraform-linters/tflint/releases/latest/download/checksums.txt
# If GitHub CLI is installed, verify the publisher attestation:
gh attestation verify checksums.txt -R terraform-linters/tflint
sha256sum --ignore-missing -c checksums.txt
unzip -o tflint_linux_amd64.zip
# After checksum and publisher verification, and with approval:
install -m 0755 tflint /usr/local/bin/tflint
tflint --version
```

For arm64 or other architectures, select the corresponding verified asset. Plugin initialization (`tflint --init`) may download plugins and should be run only for an approved project and ruleset.

### 7.1.5 Checkov (isolated Python installation)

Use [Checkov's official installation guide](https://www.checkov.io/2.Basics/Installing%20Checkov.html). Avoid modifying the system Python environment with `pip --break-system-packages`.

```bash
# Root WSL example: pipx provides an isolated application environment.
pipx ensurepath
pipx install checkov
# Start a new shell if the pipx bin directory was just added to PATH.
checkov --version
```

If `pipx` is not suitable, create an explicit Python virtual environment and install Checkov inside it. Checkov version and Python compatibility must be checked before installation. Use approved local IaC fixtures for testing; no Azure login is needed for basic static scans.

### 7.1.6 Trivy (Aqua Security signed APT repository)

Review [Trivy's official installation guide](https://trivy.dev/docs/latest/getting-started/installation/). Ubuntu repository example:

```bash
# As root, after reviewing the publisher's signing key.
curl -fsSL https://aquasecurity.github.io/trivy-repo/deb/public.key \
  | gpg --dearmor -o /usr/share/keyrings/trivy.gpg
printf '%s\n' \
  'deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main' \
  > /etc/apt/sources.list.d/trivy.list
apt-get update
apt-get install -y trivy
trivy --version
```

The first vulnerability database download may require network access and disk space. Do not treat a missing database or failed update as a successful scan.

### 7.1.7 Gitleaks (official release and checksum)

Use the [official Gitleaks releases](https://github.com/gitleaks/gitleaks/releases) and the matching checksum file. Select the reviewed release version and architecture rather than hardcoding a stale download. Example for **Linux x86-64**, with an explicit approved version:

```bash
# Set VERSION to a reviewed version from the official releases page.
VERSION='8.30.1'
mkdir -p /tmp/gitleaks-install-review
cd /tmp/gitleaks-install-review
curl -fL -O "https://github.com/gitleaks/gitleaks/releases/download/v${VERSION}/gitleaks_${VERSION}_linux_x64.tar.gz"
curl -fL -O "https://github.com/gitleaks/gitleaks/releases/download/v${VERSION}/gitleaks_${VERSION}_checksums.txt"
grep "gitleaks_${VERSION}_linux_x64.tar.gz" "gitleaks_${VERSION}_checksums.txt" | sha256sum -c -
tar -xzf "gitleaks_${VERSION}_linux_x64.tar.gz" gitleaks
# After reviewing the asset and checksum:
install -m 0755 gitleaks /usr/local/bin/gitleaks
gitleaks version
```

For other architectures, use the matching official release archive. Never display raw secret findings in shared logs; use `--redact=100`.

### 7.1.8 Helm (official verified binary)

The [Helm installation guide](https://helm.sh/docs/intro/install/) documents official binaries and verification. Choose the major version compatible with the projects you maintain. Do not assume Helm 4 is compatible with every existing Helm 3 workflow.

1. Select the desired official Helm release and Linux architecture.
2. Download the binary archive and its checksum/signature files from the official release instructions.
3. Verify checksum and publisher signature as documented.
4. Extract and install the verified `helm` binary into `/usr/local/bin`.
5. Verify:

```bash
helm version --short
helm lint /path/to/approved/test-chart
```

Do not run `helm install` or `helm upgrade` merely to test the CLI; those can modify clusters.

### 7.1.9 kubectl (Kubernetes verified binary)

Use the [official kubectl Linux guide](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/). Choose a version within **one minor version** of the target cluster. Example for Linux **amd64** (adjust architecture and version as required):

```bash
mkdir -p /tmp/kubectl-install-review
cd /tmp/kubectl-install-review
KVER=$(curl -fsSL https://dl.k8s.io/release/stable.txt)
curl -fL -o kubectl "https://dl.k8s.io/release/${KVER}/bin/linux/amd64/kubectl"
curl -fL -o kubectl.sha256 "https://dl.k8s.io/release/${KVER}/bin/linux/amd64/kubectl.sha256"
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
# After compatibility and checksum review:
install -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
```

Installing `kubectl` does not install a Kubernetes cluster. Do not restore kubeconfig secrets from the personal backup; configure cluster access separately through approved authentication.

### 7.1.10 Azure CLI (Microsoft signed APT repository)

Follow the current [Microsoft Learn Azure CLI Ubuntu instructions](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-linux). Confirm the Ubuntu release is supported. The signed-repository pattern is:

```bash
# As root; review Microsoft signing key and supported Ubuntu codename first.
install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://packages.microsoft.com/keys/microsoft.asc \
  | gpg --dearmor -o /etc/apt/keyrings/microsoft.gpg
CODENAME=$(. /etc/os-release; echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
printf 'deb [arch=%s signed-by=/etc/apt/keyrings/microsoft.gpg] https://packages.microsoft.com/repos/azure-cli/ %s main\n' \
  "$(dpkg --print-architecture)" "$CODENAME" \
  > /etc/apt/sources.list.d/azure-cli.list
apt-get update
apt-get install -y azure-cli
az version
```

Do not copy `$HOME/.azure` authentication caches into the GitHub backup. Sign in interactively only when a workflow actually requires Azure access.

### 7.1.11 Optional tools

These were not all installed in the previously audited environment and are **not universally required**:

| Tool | Install only when | Official source |
|---|---|---|
| Docker Engine/Desktop | Container build/run or local image tests are needed | [Docker Ubuntu installation](https://docs.docker.com/engine/install/ubuntu/) |
| PowerShell (`pwsh`) | PowerShell validation or Pester/PSScriptAnalyzer is needed | [Microsoft Learn PowerShell on Ubuntu](https://learn.microsoft.com/en-us/powershell/scripting/install/install-ubuntu) |
| Bicep CLI | Direct Bicep validation is needed; Azure CLI also has Bicep integration | [Microsoft Learn Bicep CLI](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/install) |
| Semgrep | SAST rules require it | [Semgrep installation](https://semgrep.dev/docs/getting-started/quickstart) |
| Hadolint | Dockerfile linting requires it | [Hadolint releases](https://github.com/hadolint/hadolint/releases) |
| kubeconform | Kubernetes schema checks require it | [Kubeconform releases](https://github.com/yannh/kubeconform/releases) |
| tfsec | Legacy workflow explicitly depends on it | [tfsec repository](https://github.com/aquasecurity/tfsec) |

Do not install optional tools merely to eliminate a `MISSING` label. First verify which scanners the actual skill invokes.

### 7.1.12 Read-only installed-tool audit

Run this **before** and **after** installation:

```bash
bash --noprofile --norc <<'SCRIPT'
set -euo pipefail
TOOLS=(bash python3 git jq shellcheck terraform tflint checkov trivy gitleaks helm kubectl az docker pwsh bicep semgrep hadolint kubeconform)
found=0; missing=0
for tool in "${TOOLS[@]}"; do
  if command -v "$tool" >/dev/null 2>&1; then
    printf 'AVAILABLE: %-14s %s\n' "$tool" "$(command -v "$tool")"
    ((found+=1))
  else
    printf 'MISSING: %s\n' "$tool"
    ((missing+=1))
  fi
done
printf 'Available=%d Missing=%d Total=%d\n' "$found" "$missing" "${#TOOLS[@]}"
SCRIPT
```

**Version inventory:** run only for tools actually installed, and keep the output local. Typical commands:

```bash
python3 --version
shellcheck --version
terraform version
tflint --version
checkov --version
trivy --version
gitleaks version
helm version --short
kubectl version --client
az version
jq --version
```

Record versions in a local maintenance log. Do not commit environment-variable dumps, authentication output, or tokens.

### 7.1.13 Post-installation acceptance and troubleshooting

1. Verify each required executable is on the WSL `PATH` and note its installed version.
2. Confirm Python reporting dependencies can be imported, if required by the skill scripts.
3. Run `bash -n` and ShellCheck on the validator.
4. Execute only approved **non-destructive** fixtures relevant to the enabled scanners.
5. Inspect JSON reports, per-check `PASS`/`FAIL`/`SKIPPED`, and exit codes. Missing tools are not passes.
6. Confirm the skill is discoverable in Copilot CLI and in the intended VS Code WSL harness separately.
7. Record any unverified integration, and do not claim a complete second-machine restore until actual runtime acceptance passes.

```bash
SKILL="$HOME/.copilot/skills/devsecops-validation"
test -s "$SKILL/SKILL.md"
test -x "$SKILL/scripts/validate.sh"
bash -n "$SKILL/scripts/validate.sh"
if command -v shellcheck >/dev/null 2>&1; then
  shellcheck -x -P "$SKILL/scripts" "$SKILL/scripts/validate.sh"
else
  echo 'SKIPPED: ShellCheck not installed'
fi
```

**Troubleshooting:**

- `command not found`: check `PATH`, installation scope, `pipx ensurepath`, and whether the terminal is in Windows or WSL.
- APT signing error: stop and recheck the vendor's current signing key; never disable signature checks.
- Unsupported Ubuntu codename: stop and use the vendor's documented supported distribution or verified binary method.
- Python externally-managed environment: use `pipx` or a virtual environment; do not force system-wide pip changes.
- Scanner requires network/database: distinguish an unavailable database from a successful scan.
- Docker CLI installed but daemon unavailable: CLI presence does not establish container-runtime functionality.
- `kubectl` installed but no cluster access: this is a separate authentication/context setup, not a failed binary installation.

## 8. Technical Writer components

```text
copilot/agents/technical-writer.agent.md
copilot/prompts/runbook.prompt.md
copilot/skills/runbook/SKILL.md
copilot/skills/technical-documentation/SKILL.md
```

These are retained in the sanitized backup. The historical `/runbook` prompt used `agent: agent`, not automatic `technical-writer` selection. Verify agent/prompt/skill discovery in the intended VS Code harness and generate a safe sample runbook.

## 9. Global scripting standards and six-phase refactoring

```text
~/.copilot/instructions/bash.instructions.md
~/.copilot/instructions/powershell.instructions.md
~/.copilot/instructions/azure-pipelines.instructions.md
~/.copilot/instructions/devops-global.instructions.md
~/.copilot/prompts/simplify-pipeline.prompt.md
```

The `/simplify-pipeline` workflow uses `devops-engineer` for Bash, PowerShell, Python and Azure DevOps YAML:

1. **Audit:** root cause, dependencies, Git baseline, interfaces and security controls.
2. **Propose:** smallest safe changes, documentation for version-dependent behavior and risks. **Stop for approval.**
3. **Implement:** only approved files, backups and rollback readiness.
4. **Validate:** relevant syntax, lint, unit and security checks.
5. **Compare:** behavior, outputs, exit codes, external calls and approvals.
6. **Report:** diff, line counts, acceptance results, skipped checks and unresolved risks.

Never automatically commit, push, deploy, delete images, bypass approvals, or execute destructive infrastructure operations. The prompt is included in the sanitized backup. Fresh-machine discovery remains untested.

The `python-to-azure-pipeline` workflow is represented by a skill in the backup. Do not assume a corresponding slash-command prompt file exists unless verified in the selected snapshot.

## 10. Maintain and update the backup safely

**Active configuration:** `/root/.copilot`  
**Approved backup checkout:** `/root/vscode_settings_clean`  
**Remote:** `git@github-noknok79:noknok79/vscode_settings.git`

1. Modify only the intended active customization.
2. Validate metadata, dependencies, and behavior; preserve unrelated work.
3. Compare against the backup and copy only approved changes.
4. Exclude sessions, databases, logs, caches, tokens and credentials. Review employer-confidential content.
5. Run Gitleaks, `git diff --check`, and inspect the staged diff. Stage explicit paths, not `git add .`.
6. Commit and push normally after review. **Never force-push routine updates.**
7. Verify remote SHA, fresh-clone recovery and changed-file hashes; update this README's checkpoint.

```bash
cd /root/vscode_settings_clean || exit 1
git status -sb
git remote -v
git diff --check
# After copying, reviewing, and explicitly staging approved changes:
# git diff --cached --check
# git diff --cached
# git commit -m "Update approved Copilot customizations"
# git push origin main
# git ls-remote origin refs/heads/main
```

A matching Git commit does not prove `/root/.copilot` is identical to the backup. Compare hashes for the actual changed files. Validate after every change, check drift weekly, audit compatibility monthly, and verify recovery before PC reformat.

### Isolated recovery verification (15 November 2026)

- Recovery commit: `68c5b1bf2e8c6072116de552eab4e51a10c0daef`.
- Fresh GitHub clone matched the local recovery commit.
- Git object integrity and tracked-file inventory passed.
- All tracked file contents matched the source checkout.
- Isolated restore prepared 233 files and 5 extension IDs.
- All 233 restored files passed SHA-256 verification.
- Isolated rollback completed successfully.
- The active Copilot configuration was not used as a restore target.
- Full Windows/WSL runtime recovery remains unverified.
- This historical check did not verify existing-file rollback or second-machine recovery. Current isolated tests cover existing-file rollback; second-machine recovery remains unverified.

### Routine Copilot Configuration Maintenance

Run the existing maintenance wrapper from WSL Ubuntu:

~~~bash
bash /root/vscode_settings_clean/scripts/copilot-maintenance.sh
~~~

The wrapper performs:

1. Copilot configuration health validation.
2. Active-versus-backup configuration drift detection.
3. Git working-tree verification.
4. Gitleaks security scanning.

#### Recommended maintenance schedule

| Frequency | Activity |
|---|---|
| After configuration changes | Run maintenance and investigate drift |
| Weekly | Execute the maintenance wrapper |
| Monthly | Review CLI, agents, skills, hooks, and tool compatibility |
| Quarterly | Verify a fresh GitHub clone and isolated recovery |
| Before laptop reformat | Perform full recovery-readiness verification |

#### Interpreting results

- PASS: Validation succeeded.
- INFO: Reviewed backup-only prompts retained intentionally.
- WARN: Investigate unexpected configuration differences.
- FAIL: Resolve validation failures before updating the backup.

The 11 reviewed backup-only prompts are informational.
Unexpected drift continues to generate warnings.

#### Security precautions

- Review Git changes before committing.
- Preserve the existing pre-commit hook and Gitleaks checks.
- Never back up credentials, tokens, SSH private keys, or session state.
- Preserve separate personal and corporate GitHub identities.
- Do not disable security controls to eliminate warnings.
- Validate recovery after significant configuration changes.

The maintenance wrapper does not automatically commit, push,
deploy, synchronize, or restore configuration.


### Phase 8: Automated Maintenance and Reporting

The maintenance framework includes 11 regression suites and 54 validated scenarios covering DevSecOps, prompt validation, and isolated restoration.

Run full validation:

    bash /root/vscode_settings_clean/scripts/copilot-maintenance.sh --full

Run full validation with persistent reporting:

    bash /root/vscode_settings_clean/scripts/copilot-maintenance-report.sh --full

Reports are stored under ~/.copilot/reports/maintenance/ with private permissions (directories 700, files 600). The latest JSON and Markdown reports are available through the latest pointer.

The tested recovery snapshot verified 233 restored files and isolated rollback. Full recovery on a second machine remains unverified.

Maintenance and reporting never automatically commit, push, deploy, or overwrite active Copilot configuration.

## 11. Runtime acceptance and sign-off

- [x] Sanitized GitHub `main` published at `31ddb70dbffba778d85082afb88436152b32d353`.
- [x] Fresh GitHub clone, Git integrity, 230 tracked files and Gitleaks checks passed on the original machine.
- [x] Local backup checkout rebuilt from sanitized GitHub history.
- [ ] Confirm target Windows profile, WSL user/home, extension scopes and tool versions.
- [ ] Install and verify required DevSecOps tools using Section 7.1.
- [ ] Run approved restore; inspect hashes, rollback inventory and reports.
- [ ] Confirm agents, prompts, instructions and skills load in the intended VS Code/Copilot CLI runtime.
- [ ] Execute a safe DevSecOps fixture and verify JSON output and exit code.
- [ ] Test `/simplify-pipeline` approval gate.
- [ ] Exercise an authorized MCP tool call and safe hook test if configured.
- [ ] Confirm user-level customizations in a second workspace.
- [ ] Complete a full second-machine restoration before claiming cross-device success.

**Four separate proofs:** Git integrity, byte equality, static validation, and runtime behavior. Passing one does not imply the others.

## 12. Troubleshooting

| Symptom | Safe response |
|---|---|
| Wrong SSH identity | Check `ssh -G github-noknok79` and GitHub greeting; preserve other identities. |
| `fetch first` | Fetch and review divergence; do not force-push routine changes. |
| Prompt missing in VS Code | Check profile, WSL extension host, harness and supported prompt location. |
| Skill exists but not loaded | Check `SKILL.md`, metadata, scope and runtime discovery. |
| Scanner missing | Use Section 7.1, install only approved required tools, rerun fixtures. |
| MCP running but tools absent | Verify policy, authentication and actual tool-call trace. |
| PowerShell execution policy blocks restore | Follow approved signing/policy process; do not bypass. |
| Hash mismatch | Preserve rollback state; compare source commit and destination paths. |
| Old-history clone detected | Do not push from it; use a fresh sanitized clone. |
| Historical exposure concern | Review credential rotation and GitHub's sensitive-data removal guidance. |

## Official references

- [VS Code prompt files](https://code.visualstudio.com/docs/agent-customization/prompt-files)
- [VS Code WSL development](https://code.visualstudio.com/docs/remote/wsl)
- [VS Code Profiles](https://code.visualstudio.com/docs/configure/profiles)
- [VS Code Settings Sync](https://code.visualstudio.com/docs/configure/settings-sync)
- [GitHub Copilot agent skills](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills)
- [GitHub Copilot CLI setup](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli)
- [GitHub SSH verification](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection)
- [GitHub secret scanning](https://docs.github.com/en/code-security/concepts/secret-security/secret-scanning)
- [GitHub removing sensitive data](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
- [HashiCorp Terraform installation](https://developer.hashicorp.com/terraform/install)
- [TFLint installation](https://github.com/terraform-linters/tflint)
- [Checkov installation](https://www.checkov.io/2.Basics/Installing%20Checkov.html)
- [Trivy installation](https://trivy.dev/docs/latest/getting-started/installation/)
- [Gitleaks releases](https://github.com/gitleaks/gitleaks/releases)
- [Helm installation](https://helm.sh/docs/intro/install/)
- [kubectl installation](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)
- [Azure CLI Linux installation](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-linux)
- [Microsoft WSL commands](https://learn.microsoft.com/en-us/windows/wsl/basic-commands)
- [PowerShell Get-FileHash](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash?view=powershell-5.1)

---

**Maintenance note:** This README documents the sanitized GitHub recovery baseline verified on 13 November 2026. Update the checkpoint and toolchain version evidence after future approved backups. Do not republish the private historical recovery mirror or bundle.


## 13. First-Time Setup on a New Machine

Use this procedure when installing the configuration on a new Target Machine running Windows.

### 13.1 Install prerequisites

Install Windows VS Code Stable, Git, Python 3, and WSL Ubuntu.

Verify from Windows PowerShell:

```powershell
git --version
python --version
wsl --list --verbose
```

Verify from WSL Ubuntu:

```bash
git --version
python3 --version
whoami
```

Configure personal GitHub SSH authentication without replacing other identities.

### 13.2 Clone the repository

From the intended WSL Ubuntu account:

```bash
git clone git@github-noknok79:noknok79/vscode_settings.git ~/vscode_settings_clean
cd ~/vscode_settings_clean
git status --short
git rev-parse HEAD
```

Record the selected commit.

Verified Source Machine checkpoint:

```text
323992d3954a0ad63689e1e56218aa3c0fdf14ac
```

This checkpoint is historical after newer commits are published.

### 13.3 Prepare restoration

From standalone Windows PowerShell, use a reviewed Windows-accessible directory containing:

- `Restore-Copilot.ps1`
- `restore.sh`
- `restore_files.py`

Check the installed WSL distribution:

```powershell
wsl.exe --list --verbose
```

Start with the read-only audit:

```powershell
.\Restore-Copilot.ps1 -Distro Ubuntu -Mode Audit
```

Replace `Ubuntu` with the installed distribution name.

The supported modes are:

| Mode | Purpose |
|---|---|
| Audit | Inspect prerequisites |
| Install | Install separately approved dependencies |
| Restore | Prepare and restore configuration |
| Full | Combined workflow with approval prompts |

### 13.4 Preserve existing settings

Before restoration:

1. Back up Windows VS Code settings.
2. Back up existing WSL Copilot configuration.
3. Record current file hashes.
4. Close VS Code and Copilot CLI.
5. Pause Settings Sync if appropriate.
6. Review the destination paths.

Never restore credentials, SSH private keys, tokens, or session databases.

### 13.5 Restore and verify

After reviewing the scripts and prerequisites:

```powershell
.\Restore-Copilot.ps1 -Distro Ubuntu -Mode Restore
```

Follow the launcher's approval prompts.

Review the generated `plan.json` before authorizing file replacement.

After restoration, verify:

- File SHA-256 hashes
- VS Code settings
- GitHub Copilot authentication
- Agents, prompts, instructions, and skills
- Required DevSecOps tools
- Hook and MCP behavior where applicable

Preserve `rollback.json` and verification reports.

Do not claim complete recovery until runtime checks pass.

---

## 14. Updating an Existing Machine

Use this procedure when the machine already has the repository and existing VS Code or Copilot settings.

### 14.1 Inspect the existing repository

From WSL Ubuntu:

```bash
cd ~/vscode_settings_clean
git branch --show-current
git rev-parse HEAD
git status --short
```

If local changes exist, preserve them before updating.

### 14.2 Check GitHub for updates

```bash
git ls-remote origin refs/heads/main
```

Compare the remote commit with:

```bash
git rev-parse HEAD
```

If the commits match, no repository update is required.

### 14.3 Back up existing configuration

Before applying newer configuration:

- Preserve Windows VS Code settings and keybindings.
- Preserve WSL Copilot customizations.
- Record file hashes.
- Preserve machine-specific configuration.
- Keep rollback evidence outside the directories being replaced.

### 14.4 Update safely

Only after confirming a clean working tree:

```bash
git fetch origin main
git log --oneline --left-right HEAD...origin/main
```

If the update is a safe fast-forward:

```bash
git merge --ff-only origin/main
```

If Git reports divergence, stop and investigate.

Never use `git reset --hard` to force synchronization.

### 14.5 Review and apply configuration updates

A newer Git checkout does not automatically update active VS Code or Copilot settings.

Use the restoration launcher:

```powershell
.\Restore-Copilot.ps1 -Distro Ubuntu -Mode Audit
```

Then, after reviewing the update scope:

```powershell
.\Restore-Copilot.ps1 -Distro Ubuntu -Mode Restore
```

Review the generated plan and approve only intended replacements.

### 14.6 Verify and roll back

After applying updates:

1. Verify restored file hashes.
2. Confirm VS Code launches.
3. Confirm Copilot authentication.
4. Verify prompts, agents, skills, and instructions.
5. Run relevant DevSecOps validation.
6. Preserve the restoration reports.

If restoration fails, use the documented rollback workflow from Section 4.

Do not manually delete configuration directories.

---

### Current Source Machine Backup Checkpoint

The following commit was verified and pushed from the Source Machine WSL Ubuntu:

```text
Repository: noknok79/vscode_settings
Branch: main
Commit: 323992d3954a0ad63689e1e56218aa3c0fdf14ac
```

The Source Machine validation included:

- Successful GitHub push and remote verification.
- Clean Git working tree.
- Gitleaks validation.
- Synthetic restoration of nine files.
- Synthetic verification and rollback.

Cross-machine restoration remains unverified until completed on the destination machine.

<!-- vscode_settings:backup:start -->
Personal workspace snapshot
- Approved inventory SHA-256: `eeb01f65074d3e0dd15cb215d771ae2b239097e5f3a1b8f05e37594ee5ca3fa1`
- Scope: owner-supplied personal workspace only
- Publication authorized: no
<!-- vscode_settings:backup:end -->


---

## 15. Automated Repository Synchronization and Restoration

**Updated: 17 December 2026.** This guide supplements Sections 3, 4, 13 and 14. Earlier pinned commits are historical evidence, not necessarily the latest approved recovery revision. Git synchronization and active configuration restoration are separate operations.

### 15.1 New clone (Windows PowerShell)

Install prerequisites from Sections 2 and 13. Public HTTPS downloads need no GitHub write access or SSH key.

```powershell
Set-Location $HOME
git clone --branch main --single-branch https://github.com/noknok79/vscode_settings.git
if ($LASTEXITCODE -ne 0) { throw 'Clone failed' }
Set-Location vscode_settings
git rev-parse HEAD
git fsck --full --no-reflogs
if ($LASTEXITCODE -ne 0) { throw 'Integrity check failed' }
```

Review the selected commit, launcher and payload. Run the Gitleaks check in Section 3 against the selected checkout. Stop on failure. Continue to Section 15.3 after approval. A Windows-accessible clone keeps all three launcher files together. Alternatively, clone in WSL and use a Windows-accessible WSL share.

### 15.2 Existing clone (WSL Ubuntu)

Run from the existing repository root, using the intended account. Review `git remote -v` and confirm origin is the intended public repository.

```bash
git status --short
git branch --show-current
git remote -v
git fetch origin main
git log --oneline --left-right HEAD...origin/main
git diff --stat HEAD..origin/main
```

Review the incoming commit and changes before running this guarded update:

```bash
(
  set -eu
  test "$(git branch --show-current)" = main
  test -z "$(git status --porcelain)"
  git merge --ff-only origin/main
  test "$(git rev-parse HEAD)" = "$(git rev-parse origin/main)"
  git status --short
)
```

Stop if the checkout is dirty, ahead, divergent or not on main. Do not force-reset or discard local changes. Review and scan the resulting checkout using Section 3, substituting the newly approved commit and its inventory rather than assuming historical counts. If Git is current but restoration has not completed, continue to Section 15.3.

### 15.3 Assisted automated restoration (new and existing machines)

From standalone Windows PowerShell, enter the reviewed Windows-accessible directory containing `Restore-Copilot.ps1`, `restore.sh` and `restore_files.py`.

```powershell
wsl.exe --list --verbose
.\Restore-Copilot.ps1 -Distro Ubuntu -Mode Audit
```

Replace Ubuntu with the actual distro. Close VS Code and Copilot CLI, pause Settings Sync as appropriate, preserve existing settings and review destination paths. For configuration-only restoration:

```powershell
.\Restore-Copilot.ps1 -Distro Ubuntu -Mode Restore
```

For a first-time combined installation and restoration:

```powershell
.\Restore-Copilot.ps1 -Distro Ubuntu -Mode Full
```

Use Install mode only for separately approved dependencies. Follow the INSTALL, PREPARE and RESTORE prompts described in Section 4. The launcher prepares its own payload; confirm its selected source commit matches the approved revision before authorizing replacement. Review hooks, MCP commands, machine-specific settings, extension scopes and the generated plan. Do not automate the approval prompts. Install missing DevSecOps applications separately using Section 7.1.

### 15.4 Recurring synchronization and unattended restoration design

Recommended cadence: check for updates daily, validate drift weekly, review compatibility monthly and rehearse recovery quarterly. The intended recurring job must:

1. Check unfinished transactions and acquire its shared execution lock.
2. Verify repository identity, branch and clean working tree; fetch without executing downloaded scripts.
3. Compare the remote commit with the last **successfully restored** commit.
4. Skip only when restoration is complete and no recovery or relevant drift is pending.
5. Review and validate the exact candidate revision; permit only approved fast-forward updates.
6. Preserve destination files and rollback state before applying authorized replacements.
7. Verify restored hashes and runtime acceptance, then record the restored commit.
8. On failure retain evidence and resume or roll back before starting a new transaction.

This is the intended scheduler contract, not an installed unattended restore service. The current launcher is interactive. Scheduled restoration and live recurring backup remain pending operational acceptance; no timer activation or unattended approval bypass is documented as supported.

### 15.5 Verification and recovery

Keep the actual run directory, plan.json, verification.json and rollback.json. Verify selected commit, destination hashes, Windows profile, WSL account, extensions, Copilot agents/hooks/instructions/prompts/skills, and relevant safe DevSecOps fixtures. Use Section 4 for rollback and Section 11 for runtime sign-off. Never restore tokens, private keys, sessions or authentication caches.

## 16. Multi-machine operating model summary

The primary machine is responsible for backup generation, cumulative dated README updates and guarded publication. Additional machines primarily clone, pull and restore. Anyone may read the public repository; only authorized accounts may push. Each publishing machine using SSH needs its own registered key and local authorization. Never distribute private keys, force-push routine changes or equate repository synchronization with configuration restoration.

## 17. Automation implementation status

| Capability | Status |
|---|---|
| Public clone / fast-forward update | Supported Git operations |
| PowerShell and WSL restoration launcher | Available; interactive approvals |
| Backup, README generation, restart recovery | Validated in isolation |
| Isolated restore and rollback | Validated |
| Live recurring backup and scheduler | Pending operational acceptance |
| Automated GitHub publication | Pending operational acceptance |
| Unattended cross-machine restoration | Not verified |
| Full second-machine runtime recovery | Not verified |

## 18. Documentation changelog

### 17 December 2026

Added new-clone and existing-clone synchronization procedures, assisted automated restoration, recurring update design, duplicate prevention, rollback guidance and the multi-machine operating model. Preserved all historical documentation and distinguished validated workflows from pending deployment.


---

## 19. GitHub Copilot-Assisted Automated Repository Updates and Restoration

**Updated: 17 December 2026.** Open the reviewed repository in VS Code and use GitHub Copilot Agent mode with the prompts below. Select the actual WSL distro instead of assuming Ubuntu. Copilot coordinates supported tools; it does not replace their approval gates or guarantee unattended execution.

### 19.1 New machine

> Read README.md Sections 13 and 15 and coordinate first-time restoration. Identify Windows, WSL distro, intended account, VS Code profile and missing prerequisites. Review the approved source revision and restore applicable settings, extensions, agents, hooks, instructions, prompts and skills using existing scripts. Preserve existing files, review the plan before replacement, and report completed, skipped, failed and pending checks. Never restore credentials or unrelated configuration.

After prerequisite and source review, use standalone Windows PowerShell in the reviewed directory containing the three restoration scripts:

```powershell
.\Restore-Copilot.ps1 -Distro Ubuntu -Mode Full
```

### 19.2 Existing machine

> Read README.md Sections 14 and 15. Check for incoming Git revisions, local modifications and unfinished restores. Review and synchronize approved fast-forward updates only. Preserve machine-specific settings, coordinate approved restoration and verify destination hashes and runtime behavior. Skip unnecessary restoration only when the revision and active configuration are verified current.

After repository synchronization and review, use:

```powershell
.\Restore-Copilot.ps1 -Distro Ubuntu -Mode Restore
```

### 19.3 Check for updates

> Compare the local repository commit with remote main and the last verified restoration evidence. Identify incoming changes, drift and unfinished restoration. Report the next action without replacing configuration, discarding changes or executing newly downloaded scripts.

Use the Git inspection steps in Section 15.2 and the existing Audit mode for target prerequisites. Audit alone does not check remote updates.

### 19.4 Interrupted restoration and recovery

> Read Sections 4 and 15.5. Locate the actual interrupted run, inspect its plan, verification and rollback evidence, and preserve that evidence. Coordinate the documented recovery or rollback for the same account and run directory. Stop for conflicts or missing evidence; do not create duplicate restore transactions or restart the whole workflow unnecessarily.

### 19.5 Universal GitHub Copilot restoration prompt (recommended)

> Read README.md and determine the appropriate workflow for this machine: first-time restoration, existing repository update, update check or interrupted restoration. Identify the actual operating environment and use only supported scripts present in the reviewed revision. Verify prerequisites, source identity and approved scope. Preserve existing configuration and machine-specific settings. Follow all approval gates and never simulate approval responses. Continue safe authorized tasks in batches without repeatedly asking routine questions or rerunning successful checks. Stop on conflicts, failed validation, missing implementations or genuine authorization requirements. Report the selected and successfully restored revisions separately, completed/current/pending/skipped/failed steps, rollback evidence and remaining runtime checks. Do not claim unattended automation or successful restoration without evidence.

### 19.6 Windows Task Scheduler integration

Intended recurring workflow: check unfinished transactions, detect remote updates, compare with the last successfully restored revision, skip only verified current configurations, validate and preserve destination files, apply authorized changes, verify results and retain recovery evidence. Do not enable unattended restoration or automate interactive approval prompts until a supported coordinator and recovery controls pass operational acceptance. Existing scheduling guidance is not proof of deployment on this machine.

### 19.7 Restoration validation and rollback

Verify the repository revision, working tree, destination SHA-256 hashes, Windows profile, WSL user, extension scopes, Copilot customization discovery and applicable DevSecOps runtime fixtures. Preserve the actual restoration run directory, plan.json, verification.json and rollback.json. Follow Section 4 for rollback and Section 11 for runtime sign-off. Never restore credentials, private keys, sessions or authentication caches. Git synchronization alone is not restoration success.

### 19.8 Unified restoration coordinator roadmap

**Planned interfaces only. The Update-Copilot.ps1 coordinator is not implemented in the verified baseline. Do not execute these commands or schedule them until implemented and validated.**

```powershell
# New machine
.\Update-Copilot.ps1 -Distro Ubuntu -Mode Plan
# Existing machine
.\Update-Copilot.ps1 -Distro Ubuntu -Mode Update
# Check for updates
.\Update-Copilot.ps1 -Distro Ubuntu -Mode Check
# Interrupted restoration
.\Update-Copilot.ps1 -Distro Ubuntu -Mode Recover
```

| Capability | Acceptance status |
|---|---|
| Existing Restore-Copilot.ps1 launcher | Available, interactive approval gates |
| Copilot-assisted coordination | Instructions provided; runtime acceptance pending |
| Unified update and recovery coordinator | Implementation pending |
| Unattended scheduled restoration | Pending acceptance |
| Second-machine runtime restoration | Pending acceptance |

**Documentation changelog (17 December 2026):** Added scenario-specific and universal Copilot prompts, supported launcher guidance, recovery and scheduler boundaries, and clearly labeled planned coordinator interfaces. Existing historical documentation retained.

### 19.9 Reusable GitHub Copilot restoration prompt

**Updated: 17 December 2026**

The repository provides a reusable workspace prompt:

[restore-vscode.prompt.md](.github/prompts/restore-vscode.prompt.md)

Open the repository in VS Code and select GitHub Copilot Agent
mode. Where workspace prompt discovery is supported, invoke:

    /restore-vscode

Optional scenario-specific requests:

| Scenario | Prompt |
|---|---|
| New machine | `/restore-vscode Restore this new machine.` |
| Existing machine | `/restore-vscode Update my existing configuration.` |
| Check for updates | `/restore-vscode Check for updates without applying changes.` |
| Interrupted restoration | `/restore-vscode Recover my interrupted restoration.` |
| Universal workflow | `/restore-vscode Determine the appropriate workflow and proceed.` |

The reusable prompt references Section 19.5 and the applicable
restoration procedures instead of duplicating their instructions.

For an existing repository, review and synchronize approved
incoming revisions before invoking the latest workspace prompt.

If the slash command is not discovered, use this fallback:

> Read README.md, follow Section 19.5, and determine the appropriate
> restoration or update workflow for this machine.

The prompt uses supported repository scripts and preserves their
approval, verification and rollback requirements.

Prompt-file availability does not establish runtime discovery,
unattended restoration or successful cross-machine recovery.
