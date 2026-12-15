# How Muse writes, edits and monitors this repo

## Writing
1. Repo: `FAUVEGH/MUSE-RULES-WORKFLOWS`, branch `main`.
2. Build/edit files locally under `~/workspace/github/muse-rules-workflows/`, then push with the GitHub connector (`push-files`). Never use tokens, PATs or `gh auth` in chat.
3. Keep the local snapshot sync record next to the source folder (`*.muse-github-snapshot-sync.json`) — it is never pushed.
4. After every push, read the file back on GitHub to verify it landed.

## Editing
- Small change: edit the one home file for that rule/template, push only changed paths, log it in `CHANGELOG.md`.
- Never overwrite a file whose remote version has changed since the last sync without reconciling first.
- No deletions via snapshot pushes (the connector cannot delete) — flag deletions for Fauve instead.

## Monitoring
- At the start of work covered by this repo, check for drift: local folder vs GitHub `main`.
- When Fauve states a new rule/preference in any chat, update: (1) memory, (2) this repo's home file, (3) CHANGELOG.
- Weekly spot-check (when asked or during goal reviews): broken links in INDEX, duplicate rules, stale project context.

## Scope gate (check before every push — Fauve, Dec 15, 2026)
This repo is for Muse only. No personal or private folders, files, or information — ever.
No SSNs, DOBs, addresses, account/contract/policy numbers, medical/legal/financial/school/case details,
no other people's names or details, no personal history, no credentials.
If in doubt, leave it out — it belongs only in Muse's private memory.
