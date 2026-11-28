---
name: pre-pr-review
description: Run a local pre-PR code review before opening or updating a pull request, using Gemini/Antigravity first via the `ai-review` CLI and automatically falling back to Claude on quota limits or errors. Use whenever preparing a branch for a PR, running a pre-PR review, or inside a `/create-pr` workflow.
---

# Pre-PR Review

Run a local code review on the current branch **before opening a pull request**, using **Gemini
(Antigravity subscription) as the primary reviewer** and **automatically falling back to Claude** if
Gemini hits a quota limit (HTTP 429) or fails.

## Prerequisites

- [`ai-review`](https://github.com/Quartel-Enterprise/ai-review) CLI installed (`v2.1.0+`):
  ```bash
  curl -fsSL https://raw.githubusercontent.com/Quartel-Enterprise/ai-review/main/install.sh | bash
  ```
- Authenticated `agy` CLI (Google subscription) and/or `claude` CLI (Claude subscription).

## Procedure

1. Verify `ai-review` is available (`command -v ai-review`). If missing, tell the user to install it
   with the command above.
2. Run the local review against the base branch (defaults to `origin/main` / `main` / `master`):
   ```bash
   ai-review --provider antigravity --fallback claude --effort high
   ```
   - To review against a specific base branch: add `--base <ref>`.
   - To review only staged changes before committing: add `--staged`.
3. Inspect every finding returned:
   - Fix all **🔴 Must fix** findings before opening the pull request.
   - Fix **🟡 Should fix** findings unless there is a clear reason to defer them (explain briefly in
     the PR description if deferred).
   - Address **⚪ Nitpick** findings at your discretion.
4. After applying fixes, re-run the project's local lint/test checks before committing and opening
   the PR.
5. Never post comments to GitHub during a pre-PR review (do not pass `--post`).
