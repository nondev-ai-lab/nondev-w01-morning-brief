# n8n Morning Brief — Gmail + Google Calendar + Google Sheets → 5-Line Gemini Summary → Slack

**A free n8n workflow template.** Every weekday at 07:00 it reads today's Google Calendar, unread Gmail from the last 2 days and overdue rows from a Google Sheets tracker, asks Google Gemini (`models/gemini-3.5-flash-lite`) for **exactly five numbered lines**, and posts the morning brief to Slack (or emails it to you).

No API keys or credentials are included — you connect your own Google, Gemini and Slack accounts.

| At a glance | |
|---|---|
| **Workflow file** | `W01-morning-5-line-brief.json` (n8n, v1.3) |
| **Trigger** | Schedule — weekdays 07:00 (`0 7 * * 1-5`), in your workflow timezone |
| **Apps** | Gmail · Google Calendar · Google Sheets · Google Gemini · Slack (email optional) |
| **AI model** | `models/gemini-3.5-flash-lite` (Google Gemini API) |
| **Nodes** | 7 active nodes + 1 optional email node (disabled by default) |
| **Setup time** | about 20 minutes (estimate — not timed) |
| **Validation** | Re-imported and live-run in n8n Cloud on 2026-12-25 (v1.3): **3 runs Succeeded — 6.596s / 4.79s / 3.695s · $0 · 429 not force-tested (retry 3×3s configured)** |
| **License** | MIT (see `LICENSE`) |

## The five lines

The AI is instructed to return only these five numbered lines — no greeting, no sign-off, no invented items:

1. Today, in one line
2. Needs a reply
3. Late or slipping
4. Do this first
5. Safe to ignore today

## How it works

`Every weekday 7:00` → `Today calendar` → `Unread email 2 days` → `Open items sheet` → `Build brief prompt` → `Write the 5-line brief` → `Post to Slack` (+ optional `Email it to yourself`)

| Node | Type | What it does |
|---|---|---|
| `Every weekday 7:00` | Schedule Trigger | Runs at 07:00, Monday–Friday (`0 7 * * 1-5`). Uses the workflow timezone. |
| `Today calendar` | Google Calendar | Reads today's events from **the calendar you pick from the dropdown list** (single events ordered by start time, max 20). The imported placeholder "Select your calendar from the dropdown list" is not a valid calendar ID — pick your own calendar. Always outputs an item and runs once, so an empty day does not stop the workflow. |
| `Unread email 2 days` | Gmail | Gets up to 10 unread inbox messages from the last 2 days: `is:unread in:inbox newer_than:2d -category:promotions -category:social`. |
| `Open items sheet` | Google Sheets | Reads the `Open items` tab of your tracker sheet (headers: `Task`, `Owner`, `Due`, `Status`). |
| `Build brief prompt` | Code | Combines today's calendar, unread sender + subject lines and every overdue row of the sheet (`Due` before today and `Status` not `Done`, all rows of the tab) into one prompt. |
| `Write the 5-line brief` | Google Gemini (`@n8n/n8n-nodes-langchain.googleGemini` 1.2) | Calls `models/gemini-3.5-flash-lite` with a short "chief of staff" prompt and returns the 5 numbered lines. Retries 3 times, 3 s apart, on failure (e.g. HTTP 429), then stops. |
| `Post to Slack` | Slack | Posts `*Morning brief — YYYY-MM-DD*` plus all five lines to your channel (all text parts of the Gemini reply are joined). |
| `Email it to yourself (optional)` | Gmail (disabled) | The same 5 lines by email. Enable it and replace `YOUR_EMAIL@example.com` if you prefer email over Slack. |

It is a read-and-summarise workflow: it never replies to anyone or sends anything to a customer.

## What you need

- **n8n** — tested on n8n Cloud. Node versions in the JSON: `scheduleTrigger 1.2`, `googleCalendar 1.3`, `gmail 2.1`, `googleSheets 4.5`, `code 2`, `googleGemini (@n8n/n8n-nodes-langchain) 1.2`, `slack 2.3`. A very old self-hosted n8n may not carry these node versions — update first. Self-hosted n8n was not tested.
- **Credentials** (you connect them in n8n): Google Calendar, Gmail, Google Sheets, a Google Gemini API key, Slack OAuth2 (and Gmail again if you enable the email node).
- **A Google Sheet** named however you like, with a tab named exactly `Open items` and this header row in row 1:

  | Task | Owner | Due | Status |
  |---|---|---|---|
  | Send invoice #104 | me | 2026-12-28 | Open |
  | Book dentist | me | 2026-12-20 | Open |

  Only rows with a `Due` date before today and a `Status` other than `Done` are counted as overdue. Keep dates as real dates.
- **A Slack channel** for the brief (the workflow posts as your Slack connection).

## Quick start (about 10–20 minutes)

1. Download [`W01-morning-5-line-brief.json`](W01-morning-5-line-brief.json) from this repo.
2. In n8n: **Workflows → Create Workflow → ⋯ menu → Import from File** (or copy the JSON and paste it on an empty canvas).
3. Open every node that shows a warning and connect your credential: Google Calendar, Gmail, Google Sheets, Google Gemini, Slack.
4. Replace the placeholders:
   - `Today calendar` → pick your calendar **from the dropdown list** (the placeholder "Select your calendar from the dropdown list" is not a valid calendar ID).
   - `Open items sheet` → pick your spreadsheet and the `Open items` tab (placeholder `YOUR_GOOGLE_SHEET_ID`).
   - `Post to Slack` → pick your channel (placeholder `YOUR_SLACK_CHANNEL_ID`).
   - Optional: enable `Email it to yourself (optional)` and set `YOUR_EMAIL@example.com`.
5. **Workflow menu → Settings → Timezone** = your timezone (the 07:00 trigger uses it).
6. Click **Execute workflow** once and read the Slack message (or email) it produces.
7. Only then turn the workflow **Active** (toggle in the top right).

## Validation and honest limits

> **Gemini free tier — privacy:** Google's unpaid Gemini API tier may use inputs/outputs to improve its products and may be reviewed by humans. Do not send sensitive or personal data (especially unread email sender/subject lines and calendar titles read by this workflow) on the free tier.
>
> **EEA / Switzerland / UK notice:** Google's Gemini API terms restrict offering API clients to EEA, Switzerland, and UK users to the paid tier. If you are in those regions or deploy this for users there, review Google's current Gemini API terms and use a paid API key.

- **Import check:** the v1.3 JSON in this repo re-imported cleanly in n8n Cloud on 2026-12-25.
- **Live execution:** 2026-12-25 (KST) — the exact v1.3 JSON ran in n8n Cloud: **3 runs Succeeded — ID#10 6.596s, ID#11 4.79s (normal: 4 sheet rows with 1 overdue row, 3 unread emails) and ID#12 3.695s (empty inbox)**, `models/gemini-3.5-flash-lite`, $0.
- **What the runs showed:** the overdue row (`Due` before today, `Status` not `Done`) was counted (`overdueCount: 1`); a Gemini reply that came back split into two parts was posted to Slack in full; with 0 unread emails and 0 events the brief still arrived with all five lines.
- **Not tested:** a real HTTP 429 was not force-triggered — the Gemini node is set to retry on failure (3 tries, 3 s apart) and then stop the workflow; long-running unattended stability and self-hosted n8n are untested. Free-tier rate limits and model availability can change.
- **Cost in the test:** $0 — the Gemini API key came from Google AI Studio with no billing enabled. Check current Gemini API pricing and free-tier limits before you rely on it.
- **Before you rely on it:** run the workflow once with real data and check the Slack message; then turn the schedule on. If Google asks you to reconnect, re-authorise once; with 0 unread emails the brief simply says the inbox is clear.

Exact validation line: `2026-12-25 3 live executions succeeded (v1.3, n8n Cloud) · models/gemini-3.5-flash-lite · 6.596s / 4.79s / 3.695s · $0 · 429 not force-tested (retry 3×3s configured)`

## Screenshots

![n8n canvas after a successful run](screenshots/01-n8n-canvas.png)

![n8n execution — Succeeded in 4.259s, ID#4](screenshots/02-n8n-execution-succeeded.png)

![Gemini node output — 5 numbered lines](screenshots/03-gemini-output.png)

These are from the 2026-12-24 test copy (`[TEST] W01-gemini-5line` in n8n Cloud: Manual Trigger → Gmail → Google Calendar → Code → Gemini → Slack). The importable template in this repo has the same Gmail → Calendar → Sheets → Code → Gemini → Slack chain, plus the weekday 07:00 schedule and the optional email node. Account name and trial bar were cropped out; the credential label shown in the Gemini screenshot belongs to the test account and is not a key.

## FAQ

**Is this n8n morning brief workflow free?**
Yes — the JSON in this repo is MIT-licensed and free to import and adapt. The paid Quick-Start pack ($9) adds the starter prompts, a Make blueprint, sheet templates and the setup guide.

**Do I need OpenAI?**
No. This n8n workflow calls Google Gemini (`models/gemini-3.5-flash-lite`). No OpenAI key is needed.

**Does it work with Gmail, Google Calendar and Slack?**
Yes — those are the three sources it reads and the place it posts to (Google Sheets supplies the overdue open-items rows; email delivery is optional).

**Does it send emails or messages to other people?**
No. It reads your calendar, unread Gmail and one sheet tab, and posts the brief to your own Slack channel (or emails it to you).

**What data goes to the AI?**
Up to 10 sender + subject lines from unread Gmail, today's calendar event titles and times, and up to 6 overdue task rows. Don't use it with an account whose data you can't share with Google Gemini.

**Can I change the schedule, the model or the five lines?**
Yes — edit the cron expression in `Every weekday 7:00`, pick another Gemini model in `Write the 5-line brief`, and edit the prompt in `Build brief prompt`.

## Files in this repo

```
README.md                          ← you are here
W01-morning-5-line-brief.json      ← import this into n8n (v1.3)
backups/
  W01-morning-5-line-brief-v1.2.json  ← previous version, kept for reference
LICENSE                            ← MIT
.gitignore
screenshots/
  01-n8n-canvas.png
  02-n8n-execution-succeeded.png
  03-gemini-output.png
  SOURCES.md                       ← where each screenshot came from and what was cropped
```

## Free sample and the $9 Quick-Start pack

- **Free sample ($0+):** [Get the free sample on Gumroad](https://nondevlab.gumroad.com/l/nondev-free-sample?utm_source=github&utm_medium=readme&utm_campaign=w01_search)
- **$9 Quick-Start (15 files):** [Get the Quick-Start pack on Gumroad](https://nondevlab.gumroad.com/l/nondev-quickstart?utm_source=github&utm_medium=readme&utm_campaign=w01_search) — 8 starter prompts, this workflow in both n8n and Make formats, the Approval Rule, a 15-minute morning routine SOP, and the three Google Sheets templates (`Open items`, `Invoices`, `Action items`).

This repository is the free W01 workflow. The paid pack is optional.

## What's next — the other free templates

| Free template | What it does | Where |
|---|---|---|
| **W01 · Morning 5-line brief** | Weekday 07:00: Google Calendar + unread Gmail + overdue rows → 5-line Gemini brief → Slack | [this repo](https://github.com/nondev-ai-lab/nondev-w01-morning-brief) |
| W04 · Receipt & expense logger | Receipt email → Gemini → one Google Sheets `Expenses` row | [nondev-ai-lab/nondev-w04-receipt-expense-logger](https://github.com/nondev-ai-lab/nondev-w04-receipt-expense-logger) |
| W02 · One video → 7-slide carousel | Video transcript → Gemini → review Google Doc + `Content queue` row | [nondev-ai-lab/nondev-w02-video-to-carousel](https://github.com/nondev-ai-lab/nondev-w02-video-to-carousel) |

## License and disclaimer

MIT — see [`LICENSE`](LICENSE).

Not affiliated with, endorsed by or sponsored by n8n, Google, Slack or Gumroad. Product names and trademarks belong to their owners. You use your own accounts and API keys and are responsible for usage costs and for each service's terms. Validation is limited to the single live test described above; no specific outcome is guaranteed.

Provided as is, with no support guaranteed. Never post receipts or API keys in public Issues.
