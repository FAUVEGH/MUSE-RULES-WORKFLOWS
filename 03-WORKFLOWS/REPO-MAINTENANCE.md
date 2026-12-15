# Repo maintenance workflow (twice daily)

**Schedule (set Dec 15, 2026, at Fauve's request):** every day at **midnight and noon**, America/New_York.
Jobs: `muse-repo-scan-midnight` (00:00) and `muse-repo-scan-noon` (12:00), reporting to the GitHub side chat.

Each run:
1. Scan every chat thread (main + all side chats, including archived) for new rules, workflows, templates, specs, PC workflows and corrections since the last run; also check MEMORY.md, AGENTS.md, SOUL.md and custom skills.
2. File each item in its one home file; apply corrections in place.
3. De-duplicate: one rule, one home — cross-reference instead of repeating. Remove redundancy, fix errors, broken links, stale entries.
4. Scope gate: remove any personal or private information found — this repo is for Muse only (see 09-MEMORIES/MEMORY-SYNC-PROTOCOL.md).
5. Log changes in 00-START-HERE/CHANGELOG.md, push to GitHub `main`, read back to verify.
6. Report only what changed, or a blocker; one short line if nothing changed.
