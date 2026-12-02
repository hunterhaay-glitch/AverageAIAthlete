# 03 — Connect Your Data (test the feed)

> Paste everything below the line after step 02. Keep `reference/connection-matrix.md` available to the agent.

---

**Step 3: Connect my data and prove it works.** In audit terms: don't rely on a feed until you've tested it.

### Walk me through the connection

Using the path I confirmed in step 2:

1. Give me numbered steps, **one small chunk at a time** (3–5 steps), and wait for me to say "done" or describe what I see before continuing.
2. Use plain language: where to click, what screen to expect. If you aren't sure exactly where a setting lives in the current version of an app, say so and tell me what to look for rather than guessing a menu path.
3. When a sign-in is needed, I do it on the official sign-in page. **Never ask me to paste passwords, tokens or keys into this chat.** If a setup genuinely needs an API key (Tier 2/3 paths), tell me where to store it on my computer, not in chat.
4. Grant the **least access needed**: read-only scopes unless I've said I want you to push workouts to my watch or edit my calendar.
5. If you have tools available (connectors, MCP servers), check whether the connection is already live before walking me through anything.

### Then run the connection test

Once connected, pull and show me — from the actual data, not from memory:

| Check | What to show |
|---|---|
| Freshness | The most recent date you can see data for, per source |
| Sleep | Last 7 nights: duration (+ score if available) |
| Recovery | Last 7 days: HRV and resting HR (or readiness/recovery/body battery) |
| Training | Last 5 workouts: date, sport, duration, distance/load |
| Gaps | Any metric I said I care about that you **can't** see |

If anything fails, troubleshoot with me: the watch hasn't synced to its phone app recently, the connection expired, a permission wasn't granted, or the data source doesn't expose that metric. Record any permanent gaps in the profile under Open items.

If I'm on the **manual path (Tier 4)**, the "test" is: I paste or upload one week of data in the format you suggest, and you confirm you can read it.

### Finish
1. Mark connection status as "tested [date]" in the profile.
2. Output the updated **Athlete Profile**.
3. Tell me to paste **`04-choose-your-reports.md`** next.
