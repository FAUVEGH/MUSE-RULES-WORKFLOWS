# Automations inventory — Muse's scheduled jobs (id, cadence, purpose only)

Purpose: check this list before creating ANY new schedule or watch — never duplicate an existing one.

| Job id | Cadence | Purpose |
|---|---|---|
| muse-repo-scan-midnight | Daily 00:00 ET | Scan all sources, update/clean/push this repo |
| muse-repo-scan-noon | Daily 12:00 ET | Same as midnight run |
| oxygen-mask-morning-question | Daily ~07:20 ET | Morning reflection question (user's chosen practice) |
| marketplace-buyer-messages-hourly | Hourly | Watch for buyer messages on the user's listings |
| marketplace-vehicle-deals-hourly | Hourly | Watch vehicle listings against set criteria |
| wellcare-pcp-reminder | One-off, Dec 21, 2026 | Single reminder call task |

System jobs (feed pulses, heartbeat, profile image) are runtime-managed and not listed in detail.
This file is maintained by the twice-daily repo scan (source D). No personal details — ids and purposes only.
