# Connection Matrix — how to get each device's data to your AI

| | |
|---|---|
| **Owner** | Repo maintainer |
| **Last reviewed** | 2 December 2026 |
| **Next review** | March 2027 (quarterly: Mar / Jun / Sep / Dec) |

Apps, APIs and prices change often. **Agent instruction:** before recommending any option below, confirm current details against the provider's own site where you can, and tell the user plainly when something here looks out of date.

**Verification key:** ✔ = checked against the provider's or a primary source on the review date · ◐ = reported by secondary sources or not independently confirmed — verify before relying on it.

## The four tiers

| Tier | What it is | Effort | Cost | Best for |
|---|---|---|---|---|
| **1. Hosted connector** | Add a connector to your AI, click Connect, sign in to each device account. One connection can cover many devices. | ~10 min, no code | Some free, some paid | Most people |
| **2. Open-source MCP server** | Install a small server on your personal computer that your AI desktop app talks to. Usually one per device. | 30–60 min, light terminal use | Free | Tinkerers who want no subscription |
| **3. DIY sync script** | A script on your personal computer pulls your data into files on a schedule; the AI reads those files. | 1–3 hrs | Free | Full control, custom dashboards |
| **4. Manual** | Export or screenshot your data and paste/upload it when you want a report. | 2 min per use | Free | Locked-down setups, trying it out first |

**Rule of thumb:** start at Tier 1 (or Tier 4 to try it out). Move down only if you have a reason.

---

## Tier 1 options

### Multi-device connectors (one connection, many devices)
- **athletedata** ✔ — listed in Claude's connector directory. Connects Garmin, WHOOP, Oura, Apple Health, Withings, Hevy, intervals.icu, TrainingPeaks, Wahoo, Zwift and more, and can also push structured workouts to some watches. Paid subscription with a free trial ◐ (pricing changes — check athletedata.health). Also works with ChatGPT and other MCP clients via its server URL.
  - Claude: open the connector directory (Customize / Connectors), search "athletedata", Add, Connect.
  - Claude Code: `claude mcp add --transport http athletedata https://mcp.athletedata.health/mcp`, then `/mcp` to sign in.
- **intervals.icu** ◐ — free training-analysis platform that syncs from Garmin, COROS, Polar, Suunto, Wahoo and others. Community MCP servers that read from it exist; quality varies. A good free hub if you're an endurance athlete.
- Other hosted aggregators exist (search your AI's connector directory for your device name). Check what data they store and whether they're read-only before connecting.

### Built into the AI app
- **Apple Health → Claude iOS app** and **Health Connect → Claude Android app** — Anthropic's own health integrations ✔ (announced in beta in January 2026 for US users on certain paid plans ◐ — current regions and plans may differ). Good if your watch already writes to Apple Health / Health Connect. Check the app's current availability in your region and plan.

---

## Device-by-device notes

| Device / app | Tier 1 | Tier 2 / 3 | Watch out for |
|---|---|---|---|
| **Garmin** | athletedata; intervals.icu as a hub | Community MCP servers built on the unofficial `python-garminconnect` library (e.g. `Taxuspt/garmin_mcp`) ✔; DIY local sync script | Unofficial libraries use your Garmin login and can break when Garmin changes things. Sign in through the tool's own login step, never by pasting your password into chat. |
| **WHOOP** | athletedata | Community MCP servers using WHOOP's official developer API (you register an app at WHOOP's developer dashboard) ◐ | Needs an active WHOOP membership. |
| **Oura** | athletedata | Community MCP servers using Oura's API v2 | ✔ Oura **stopped supporting personal access tokens in December 2025** — DIY setups now need an OAuth app. Older guides that say "just create a personal token" are out of date. |
| **Apple Watch / Apple Health** | Claude iOS app integration; athletedata (via its iPhone app) | Export from the Health app (large XML) | Apple has no cloud API — something on your iPhone has to send the data. |
| **COROS / Polar / Suunto / Wahoo** | athletedata; intervals.icu | Varies | — |
| **Fitbit / Pixel Watch** | Google Health via athletedata; Health Connect on Android | — | — |
| **Strava** | ⚠️ Don't use as your AI source | — | ✔ Strava's API agreement (updated Nov 2024, tightened again in 2026) prohibits third parties from using Strava API data in AI applications. **Connect the device that records your activities (Garmin, WHOOP, etc.) instead of Strava.** |
| **TrainingPeaks** | athletedata | — | Useful if a coach writes your plan there — the AI can compare plan vs actual. |
| **Hevy / Strong** | athletedata (Hevy) | — | Strength progression, volume. |
| **MyFitnessPal / Cronometer** | athletedata | — | Nutrition is optional; skip if it isn't useful to you. |
| **No device** | — | — | Tier 4: log sessions and sleep in a note or sheet and paste weekly. |

---

## Tier 4 manual format (works anywhere)

Paste something like this into your chat when you want a report:

```
Week of [date]
Sleep (hrs / score):  Mon 6.5/72, Tue 7.1/80, ...
HRV (ms):             Mon 48, Tue 52, ...
Resting HR:           Mon 52, Tue 51, ...
Workouts:
- Mon: run 5.0 mi, 45:10, avg HR 148
- Wed: strength 45 min
Work notes: travel Tue–Thu, two late nights
```

Screenshots of your watch app's weekly summary also work in AIs that read images.

---

## Choosing for a Big 4 schedule

- **Travel a lot?** Prefer a cloud connector (Tier 1) over anything that depends on your home computer being awake.
- **Want zero subscriptions?** intervals.icu (if your device syncs to it) or Tier 2.
- **Already built your own dashboard?** Tier 3 can feed both the dashboard and the AI from the same files.
