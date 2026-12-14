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
