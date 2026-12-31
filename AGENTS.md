# Repository Agent Instructions

Baseline engineering and governance rules for AI coding agents working in this repository (GitHub Copilot, Antigravity, Kiro, Claude, and compatible tools).

## Environment-Aware Execution

- Detect the host OS before running commands.
- On **Linux** (including Remote VMs and CI runners), use POSIX `bash` with `set -euo pipefail`. Invoke `pwsh` only when running `.ps1` scripts.
- On **Windows**, prefer PowerShell 7+ with `$ErrorActionPreference = 'Stop'`, using WSL2 only for Linux-native tooling.

## Security is Foundational (Rule 0)

- Enforce least privilege, secure defaults, and credential hygiene.
- Every GitHub Actions workflow must declare minimal `permissions`, a `concurrency` group, SHA-pinned third-party actions, and `persist-credentials: false` on checkout where write access is unnecessary.
- Never commit secrets, API keys, tokens, local `file://` URIs, personal user profile paths, or machine-specific drive paths. Use repo-relative POSIX paths for same-repo Markdown links, GitHub URLs for cross-repo links, and environment variables or gitignored local config for machine paths.

## Code Quality & Pre-Push Gate

- Enforce UK English (`en-GB`) across documentation and comments; keep `words` in `cspell.json` sorted alphabetically (case-insensitive) and deduplicated.
- Follow `.editorconfig`, `.prettierrc`, `.markdownlint.json`, and `.trunk/trunk.yaml`.
- Before **every** `git commit` or `git push`, run `npx prettier --check "."` and `npx cspell "**"` (or `trunk check`) in the repository root.
- After pushing, run `gh run list --limit 5` to confirm all remote GitHub Actions workflows succeed.
