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

## Push interruptions (mirrors the custom skill `privacy_scrubbed_external_publishing` — keep the two in step)
- Treat an interrupted push as an unknown outcome, not a failure to retry at once. Check the remote head and the changed files first to see whether anything landed or half-landed, and whether an approval was denied, timed out unapproved, or never reached, before naming a cause.
- Save the exact audited pending set before the first push attempt, with the remote version it was checked against and an attempt ledger naming the phase, the count and the time. Increment the ledger and write it to disk before each attempt, never after, so a restart cannot erase the count and make a second attempt look like the first.
- Read the ledger at the start of the scheduled worker and again when its result is delivered. Count attempts across both phases together — they are one run to the user — and treat a phase that already shows one attempt as spent for that run.
- Name the ledger path and the phase counts in the worker report. On delivery, open that exact file and check the counts on disk before any attempt, rather than trusting the counts in the report prose.
- Make no delivery attempt when the ledger is missing, unnamed, unreadable, or its counts do not match the report. Leave the pending set for the next scheduled run and report the count as unverified, instead of reconstructing it from memory.
- Read the incremented ledger back before the attempt it counts. Make no attempt when the write or the read-back fails.
- Make at most one push attempt in the worker and at most one more when its result is delivered. If either attempt is interrupted, stop for that phase even when the interruption looks transient, leave the pending record as the handoff, and leave the next attempt to the next scheduled run. A brief that says push or retry does not reset the count.
- Stop after a denied approval and report the pending set as unpushed. After a timed-out approval, wait for a moment when the user can actually tap rather than generating more cards.
- Clear the pending record only after the read-back matches the pushed files.

## Put the push gate inside the scheduled job itself (mirrors the same skill)
- Write the ledger procedure into the body of every recurring publish job, not only into the skill. A scheduled worker and its delivery run from the job body, and a skill listed in the prompt does not prove either of them read it.
- Name in the job body the fixed pending-set and ledger paths beside each other and the report fields the worker must return, and state the ledger and attempt rules above in the body itself.
- Check the job body with `cron.view` when the job is created, when this procedure changes, and after any run that saved a pending set under an ad hoc name or reported no ledger. Update the body and read it back before the next scheduled run when the gate is missing.
- Treat a worker report with no ledger path and phase counts as a job-body failure to repair, not only a delivery to hold. Holding the delivery stops the extra attempt; fixing the body stops the next run repeating it.
