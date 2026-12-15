# Repo maintenance workflow (twice daily)

**Schedule (set Dec 15, 2026, at Fauve's request):** every day at **midnight and noon**, America/New_York.
Jobs: `muse-repo-scan-midnight` (00:00) and `muse-repo-scan-noon` (12:00), reporting to the GitHub side chat.

Each run:
1. Scan ALL sources (A–H): every chat thread (corrections first), MEMORY/AGENTS/SOUL/TOOLS files, custom skills,
   existing automations (keep AUTOMATIONS-INVENTORY current, never duplicate a job), connected-services
   capability map, approval-history patterns, approved-as-right documents (structure only), and goal/workspace structure.
2. File each item in its one home file; apply corrections in place.
3. Structure check: does any new folder or file need to be created? Create one when a new kind of rule/workflow/template/spec has no fitting home, when a file mixes two topics and should split, or when a recurring topic keeps landing in the wrong folder. Check the tree and INDEX first so nothing duplicates. Update INDEX + README in the same run. Remove empty/superseded files whose content has a confirmed new home.
4. De-duplicate: one rule, one home — cross-reference instead of repeating. Remove redundancy, fix errors, broken links, stale entries.
4. Scope gate: remove any personal or private information found — this repo is for Muse only (see 09-MEMORIES/MEMORY-SYNC-PROTOCOL.md).
5. Log changes in 00-START-HERE/CHANGELOG.md, push to GitHub `main`, read back to verify.
6. Report only what changed, or a blocker; one short line if nothing changed.
