# Pilot status & test log

Prompts are only as good as their worst run. This page records what's been tested, with what, and what broke.

## Status by AI tool

| AI tool | Conversation steps (00–04, 07, 08) | Data connection (03) | Scheduled delivery (05–06) | Last tested | Notes |
|---|---|---|---|---|---|
| Claude (web / desktop / mobile) | ✅ Tested | ✅ Tested (Tier 1 & Tier 3, Garmin) | ✅ Tested (scheduled task + Gmail connector) | Dec 2026 | Original setup |
| ChatGPT | ⬜ Not piloted | ⬜ | ⬜ | — | Expected to work for conversation steps; check its current connector and scheduled-task features |
| Gemini | ⬜ Not piloted | ⬜ | ⬜ | — | As above |
| Microsoft Copilot (personal) | ⬜ Not piloted | ⬜ | ⬜ | — | As above. Never use a firm-licensed Copilot for this |
| Claude Code / Cursor (Option B) | ⬜ Not piloted | ⬜ | ⬜ | — | — |

Legend: ✅ tested and working · ⚠️ works with caveats · ❌ doesn't work · ⬜ not yet tested

## Run a pilot (about 45 minutes)

1. Follow the README, Option A, from `00-kickoff.md` through `06-build-and-schedule.md`.
2. Note every place where:
   - the agent asked something confusing or skipped something,
   - an instruction didn't match what you saw on screen,
   - the agent claimed it could do something it couldn't (or vice versa),
   - the first report contained anything wrong or made up.
3. Let the schedule run for at least 3 days.
4. Report back with the template below (open an issue, or send it to the maintainer). **Don't include personal data** — describe problems, not your numbers.

```
AI tool + plan:
Devices:
Connection tier used:
Delivery method:
Steps completed (00–08):
What worked:
What broke or confused (step + description):
Anything wrong/made up in a report (describe, no personal numbers):
Time taken:
```

## Exit criteria for marking a tool ✅
- Completed 00–06 without the maintainer's help
- Connection test (step 03) passed
- At least 3 scheduled reports delivered on time with no invented data
