# 02 — Devices & Data (scoping the systems)

> Paste everything below the line after step 01. If your agent can read files, also give it `reference/connection-matrix.md`. If it can't, paste that file's contents under this prompt.

---

**Step 2: Inventory the systems in scope.** Figure out what I own, where my data lives, and the simplest reliable way to get it to you.

### Ask me (multi-select is fine)

1. **Which of these do I use?**
   Garmin · WHOOP · Oura · Apple Watch / Apple Health · COROS · Polar · Suunto · Wahoo · Fitbit / Pixel Watch / Google Health · Withings (scale, sleep mat) · Eight Sleep · Strava · TrainingPeaks · intervals.icu · Zwift / TrainerRoad · Hevy / Strong (strength) · MyFitnessPal / Cronometer (nutrition) · Peloton · none of these
2. **Which one is my "main" device** — the one I wear for workouts? And which one tracks my sleep best?
3. **Which AI am I using** for this: Claude (web, desktop or mobile app), Claude Code, ChatGPT, Gemini, something else? Which plan, if I know?
4. **How technical do I want to get?**
   - (a) No code at all — click Connect and sign in
   - (b) A little setup is fine — install something, follow steps
   - (c) Happy to run scripts on my personal computer
5. **Am I willing to pay** a small monthly fee for a connector that handles everything, or do I want free only?
6. **Which metrics do I actually look at?** (Sleep score/duration, HRV, resting HR, readiness/recovery/body battery, training load, VO2 max, steps, stress, weight, nutrition, strength progression…) Pick my top 3–5.

### Then recommend a connection path

Use `reference/connection-matrix.md`. For each device I named:
- Say which connection tiers are available (Tier 1 no-code connector → Tier 4 manual).
- Flag anything known to be restricted (for example, Strava's API terms prohibit third-party AI use of its data — so connect the source device, not Strava).
- Prefer **one connection that covers all my devices** over several separate ones.
- Give me a primary recommendation and one fallback, in a short table: device → path → effort → cost → caveats.

Remind me: personal computer and personal accounts only — not my firm laptop.

### Finish
1. Ask me to confirm the path.
2. Output the updated **Athlete Profile**.
3. Tell me to paste **`03-connect-your-data.md`** next.
