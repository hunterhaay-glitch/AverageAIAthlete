# AverageAIAthlete

**Audit-Ready Athlete prompts: a guided set of prompts that turns your AI assistant into a personal training analyst, built for people who work in Big 4 tech risk / IT audit.**

You paste these prompts into your AI agent (Claude, ChatGPT, etc.) one at a time. The agent interviews you, figures out which of your devices it can actually reach, helps you connect them, and then builds you a recurring report — a daily brief, a weekly recap, a busy-season survival mode — delivered the way you want it.

No code required for the default path. Code-friendly options are included if you want to go further.

> Think of it as a walkthrough: we understand the process (you), identify the systems in scope (your devices), confirm the data feeds work, design the reports, then put the control on a schedule — and know how to decommission it.

> **Personal project.** Not affiliated with, sponsored by, or endorsed by any accounting firm, employer, device maker or AI provider. Not medical advice.

---

## Who this is for

- Associates through partners in Big 4 (or similar) technology risk, IT audit, SOX, cyber and advisory roles
- Anyone training for something (a 5K, a marathon, an Ironman, a powerlifting meet) or just trying to stay healthy through busy season
- People who own at least one of: Garmin, WHOOP, Oura, Apple Watch / Apple Health, COROS, Polar, Suunto, Wahoo, Fitbit / Pixel Watch, Withings, Hevy, TrainingPeaks, intervals.icu — or none of these (there's a manual path)

## Before you start — read this once

**Use personal accounts and personal devices only.** Do not run this through your firm's AI tools, firm laptop, firm email or firm calendar. Full details in [`reference/big4-guardrails.md`](reference/big4-guardrails.md).

**Never put client or engagement details into these prompts.** "Traveling to Dallas Mon–Thu" is fine. Naming the client is not.

**Check your AI app's own privacy settings** (chat history, memory, whether chats may be used to train models) before sharing health data — see section 2 of the guardrails.

---

## How to use it

### Option A — Paste prompts in order (works in any chat AI)

1. Open a **new chat** in your personal AI account. If your tool has Projects (Claude Projects, ChatGPT Projects), create one called "Audit-Ready Athlete" so everything stays together.
2. Paste the contents of [`prompts/00-kickoff.md`](prompts/00-kickoff.md). The agent will tell you when to paste the next file.
3. Work through the steps in order. Each one ends with the agent updating your **Athlete Profile** — a short summary you save privately and reuse.

| Step | File | What happens | Time |
|---|---|---|---|
| 0 | [`00-kickoff.md`](prompts/00-kickoff.md) | Sets the rules for your agent and checks what it can do | 2 min |
| 1 | [`01-about-you.md`](prompts/01-about-you.md) | Interview: goals, sports, role, busy season, travel, life | 10 min |
| 2 | [`02-devices-and-data.md`](prompts/02-devices-and-data.md) | Inventory your devices and apps, pick a connection path | 5 min |
| 3 | [`03-connect-your-data.md`](prompts/03-connect-your-data.md) | Step-by-step connection + a test that proves it works | 10–30 min |
| 4 | [`04-choose-your-reports.md`](prompts/04-choose-your-reports.md) | Pick what you want: daily brief, weekly recap, busy-season mode… | 10 min |
| 5 | [`05-delivery.md`](prompts/05-delivery.md) | Pick how you get it: email to yourself, scheduled task, on demand… | 5 min |
| 6 | [`06-build-and-schedule.md`](prompts/06-build-and-schedule.md) | Agent writes your final report prompt(s), test-runs, schedules | 10 min |
| 7 | [`07-tune-and-maintain.md`](prompts/07-tune-and-maintain.md) | Adjust, add a race, travel week, busy-season mode | as needed |
| 8 | [`08-offboarding.md`](prompts/08-offboarding.md) | Pause or shut it all down: stop schedules, revoke access, delete data | 10 min |

### Option B — Let an agent read the repo (Claude Code, Cursor, Claude with GitHub access)

If you can see this repo, you can clone it or download it as a ZIP (green **Code** button → **Download ZIP**). Then tell your agent:

> Read `prompts/00-kickoff.md` and follow it. Walk me through each prompt file in order. Use the files in `reference/` and `templates/` as you go.

---

## What's in the repo

```
prompts/        The guided walkthrough, in order (00 → 08)
reference/      What the agent consults: connection options per device,
                Big 4 guardrails, the report menu, readiness rules, quote rules
templates/      Blank Athlete Profile + the run-prompt template
examples/       A worked example (fictional composite athlete)
PILOT.md        Test status by AI tool, and how to report a pilot run
CHANGELOG.md    What changed and when
```

## What you'll end up with

Typical result after ~45 minutes:

- A connected data source (e.g. Garmin + Oura through one connector)
- A **daily brief** in your personal inbox: 7-day sleep / HRV / resting HR trend, a readiness call based on rules you can see and adjust, one honest observation about yesterday's session, and a quote from your own curated list
- A **weekly status report**: volume vs plan, recovery trend, "exceptions noted," next week's focus — adjusted for the travel and hours you told it about
- A **busy-season mode** that changes the goal from "build fitness" to "protect sleep and keep the streak alive"

## Tested with

Tested end to end with **Claude** (Dec 2026). Other AI tools are expected to work for the conversation steps but haven't been piloted yet — see [`PILOT.md`](PILOT.md), and please report how it went.

## Not medical advice

These prompts produce training and wellness summaries, not medical advice. If your data shows something that worries you, talk to a doctor.

## Contributing

Ideas welcome — especially new report types, pilot results, and connection paths that have worked for you. See [`CONTRIBUTING.md`](CONTRIBUTING.md). Please never commit your filled-in profile or any personal data.

## License

MIT — see [`LICENSE`](LICENSE).
