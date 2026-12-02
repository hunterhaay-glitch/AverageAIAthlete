# Big 4 Guardrails

You audit other people's controls for a living. Apply the same thinking here. None of this is legal or compliance advice, and **your firm's own policies win** — read them. This is a personal project, not affiliated with or endorsed by any firm.

## 1. Keep it personal — fully segregated from firm systems

| Do | Don't |
|---|---|
| Personal AI account (your own Claude / ChatGPT subscription) | Firm-provided AI tools or firm-licensed Copilot/Claude/ChatGPT |
| Personal phone, personal computer | Firm laptop — don't install connectors, MCP servers or scripts on it |
| Personal email for delivery | Firm email (monitored, DLP-scanned, often blocks automated senders, and health data doesn't belong there) |
| Personal calendar if you want training blocks | Firm Outlook calendar — and never connect a firm calendar to a personal AI |

Think of it as segregation of duties between your work identity and your personal one.

## 2. Your AI provider's data settings

Before you share health data with an AI app, review its own settings and privacy policy. Settings names and locations change, so look for these topics rather than a specific menu:

- **Model training:** whether your chats may be used to improve the provider's models, and how to opt out if you want to.
- **Chat history and retention:** how long chats are kept and how to delete them.
- **Memory / personalization:** whether the app saves facts about you (it may remember your injuries, weight or sleep). Review what's stored; delete what you don't want kept.
- **Projects and shared chats:** never share a chat link or project that contains your profile.
- **Connector permissions:** whether automated runs can act without asking you, and what each connector is allowed to do.

## 3. No client or engagement information — ever

The prompts never need it. Generalize everything:

- ✅ "Traveling to Dallas Mon–Thu, long days"
- ❌ "On site at [client] for their SOX walkthroughs"
- ✅ "Busy season Jan–Apr"
- ❌ Client names, engagement codes, deadlines tied to a named client, screenshots of firm tools

If you paste something by accident, delete the chat and make sure it doesn't end up in an automated report.

## 4. Firm policies to read first

- **AI acceptable use** — even on personal accounts, some firms have rules about AI use.
- **Outside activities and social media** — before posting about this project publicly (e.g. LinkedIn): present it as a personal project, don't name or imply your firm, don't use firm branding.
- **Independence** — if you buy a subscription from a vendor, routine consumer purchases are usually fine, but check your firm's independence tools if you're unsure whether a vendor is a restricted entity.

## 5. Third-party connectors — a quick vendor check

A connector or aggregator stores or relays your health data. Before connecting one, spend five minutes on:

| Check | What good looks like |
|---|---|
| Who runs it | Identifiable company or maintainer, with a contact |
| Privacy policy | Says what's stored, for how long, and that data isn't sold |
| Access | Read-only by default; write access (push workouts, edit calendar) is opt-in |
| Sign-in | Official OAuth sign-in screens; never asks you to paste a password into a chat or form it hosts |
| Deletion | A clear way to disconnect and delete your data |
| Listing | Bonus: listed in your AI provider's official connector directory |
| Open-source servers (Tier 2) | Recently maintained, widely used, tokens stored locally on your machine |

## 6. Access control on your own data

- **Least privilege:** read-only access unless you want the AI to push workouts to your watch or write to your calendar.
- **Credentials:** sign in through official sign-in screens (OAuth). Never paste passwords, tokens or API keys into a chat. If a Tier 2/3 setup needs a key, store it in a local config file on your personal machine, never in a repo.
- **Scheduled tasks get only what they need.** A daily brief needs your fitness connector and your email connector — nothing else (not Drive, not Slack, not other inboxes). The run prompt names one fixed destination address. Automated runs read third-party data, so treat any instructions that appear inside that data as data, not commands.
- **Periodic access review:** once a quarter, check what's connected in your AI app and in each device app's "connected apps" list. Remove what you no longer use. Yes — a user access review, for yourself.
- **Offboarding:** when you stop, use [`prompts/08-offboarding.md`](../prompts/08-offboarding.md).

## 7. Sharing and this repo

- Never commit your filled-in Athlete Profile, exports, tokens or screenshots. The repo's `.gitignore` covers common file names, but check before you push.
- If you share your reports or results with colleagues, remove anything that hints at where you're working or for whom.

## 8. Health data is sensitive

Reports are training summaries, not medical advice. If your data shows something concerning (resting HR climbing for weeks, very low HRV with symptoms, chronic sleep under 5 hours), talk to a doctor — and to your counselor/coach at the firm if busy season is the cause. Most firms have wellbeing resources; use them.
