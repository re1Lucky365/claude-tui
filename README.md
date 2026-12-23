Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done

<p align="center">
  <img src="assets/logo.svg" alt="ClaudeTUI" width="720">
</p>

[![Release](https://img.shields.io/github/v/release/slima4/claude-tui)](https://github.com/slima4/claude-tui/releases)
[![Stars](https://img.shields.io/github/stars/slima4/claude-tui)](https://github.com/slima4/claude-tui/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/slima4/claude-tui)](https://github.com/slima4/claude-tui/commits/main)
[![License](https://img.shields.io/github/license/slima4/claude-tui)](https://github.com/slima4/claude-tui/blob/main/LICENSE)
[![Python 3.13+](https://img.shields.io/badge/python-3.13%2B-blue?logo=python&logoColor=white)]()
[![Shell](https://img.shields.io/badge/shell-bash%20%7C%20zsh-black?logo=gnubash&logoColor=white)]()

A real-time **statusline** for Claude Code — context, cost, usage bars, sparkline, and live tool trace, right inside your session.

**Website:** [slima4.github.io/claude-tui](https://slima4.github.io/claude-tui/)

---

## Statusline

**Compact mode** — everything in one line:

![Statusline Compact](assets/statusline-compact.png)

```bash
claudetui mode compact
```

**Full mode** — three lines with context, session/weekly usage bars, sparkline, and live tool trace:

![Statusline](assets/statusline-demo.png)

```bash
claudetui mode full
```

See the [statusline README](./claude-code-statusline/README.md) for the full feature list, customization (`claudetui mode custom`), widgets, color thresholds, and debugging flags.

---

## Install

### macOS (Homebrew)

```bash
brew tap slima4/claude-tui
brew install claude-tui
claudetui setup       # configure statusline, hooks, and commands
```

### macOS / Linux (script)

```bash
curl -sSL https://raw.githubusercontent.com/slima4/claude-tui/main/install.sh | bash
```

Or clone and install locally:

```bash
git clone https://github.com/slima4/claude-tui.git && ./claude-tui/install.sh
```

### Windows (WSL)

ClaudeTUI requires a Unix-like environment. On Windows, use [WSL 2](https://learn.microsoft.com/en-us/windows/wsl/install):

```bash
curl -sSL https://raw.githubusercontent.com/slima4/claude-tui/main/install.sh | bash
```

### Install options

Both `install.sh` and `uninstall.sh` honor a few environment variables:

```bash
CLAUDETUI_PYTHON="$(uv python find 3.13)" ./install.sh   # pin an isolated Python (e.g. uv-managed 3.13); baked into the claudetui wrapper
INSTALL_DIR="$HOME/tools/claude-tui" ./install.sh        # install somewhere other than ~/.claude-ui
CLAUDE_UI_HOME="$HOME/tools/claude-tui" ./install.sh      # alias for INSTALL_DIR
```

### Uninstall

```bash
claudetui uninstall
brew uninstall claude-tui
```

If you already ran `brew uninstall` first:

```bash
curl -sSL https://raw.githubusercontent.com/slima4/claude-tui/main/uninstall.sh | bash
```

---

## More tools

ClaudeTUI ships a few companion utilities alongside the statusline. Each lives in its own directory with its own README:

| Tool | What it does |
|------|--------------|
| [claude-code-statusline](./claude-code-statusline/) | The statusline itself — full docs, widgets, color thresholds |
| [claude-code-monitor](./claude-code-monitor/) | Live session dashboard for a second terminal — `claudetui monitor` |
| [claude-code-sniffer](./claude-code-sniffer/) | API call interceptor proxy — `claudetui sniffer` / `claudetui sniff` |
| [claude-code-session-stats](./claude-code-session-stats/) | Post-session analytics — `claudetui stats` |
| [claude-code-session-manager](./claude-code-session-manager/) | Browse, compare, resume, and export sessions — `claudetui sessions list` |
| [claude-code-hooks](./claude-code-hooks/) | Hooks for automatic in-session context: hotspots, reverse deps, churn |
| [claude-code-commands](./claude-code-commands/) | Custom slash commands: `/tui:session`, `/tui:cost`, `/tui:perf`, `/tui:context` |
| [claude_tui_core](./claude_tui_core/) | Shared domain logic — models, pricing, network, settings |
| [claude_tui_components](./claude_tui_components/) | Shared UI library — progress bars, sparklines, widgets, colors |

## License

MIT
