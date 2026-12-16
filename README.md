# AI Lead Qualifier for n8n

Score every inbound lead from 0 to 100 with Claude, log it to Google Sheets, and get a Telegram alert with a ready-to-send reply when a hot lead comes in.

![The workflow in n8n](docs/workflow-canvas-crop.png)

## What it does

1. **New lead (webhook)** receives a lead from any form, site or tool: `name`, `email`, `company`, `message`, `source`.
2. **Settings** holds everything you edit: what your business sells, your ideal customer, the "hot" threshold, your Telegram chat ID and Google Sheet ID.
3. **Clean lead** trims and normalizes the fields.
4. **Score lead with AI** asks Claude to score the lead against your own rules. A structured output parser makes sure the answer is always valid JSON: `score`, `tier` (hot / warm / cold / spam), `reason`, `suggested_reply`.
5. **Log to Google Sheets** appends every lead with its score to a `Leads` sheet.
6. **Hot lead?** sends leads at or above the threshold to **Alert sales on Telegram**, with the reason and the suggested reply.
7. **Reply to form** answers the webhook caller right away.

A second workflow, **Error alert**, posts to Telegram if any step fails, so a broken run never goes unnoticed.

## Tested

The workflow was run on n8n 2.50 with the three leads in [`test/sample-leads.json`](test/sample-leads.json).
For the test, Claude was swapped for a local open model (no API cost), and Google Sheets and Telegram were switched off.
The test version is in [`test/test-ai-lead-qualifier.json`](test/test-ai-lead-qualifier.json).

| Lead | Score | Tier | Routed to |
|---|---|---|---|
| Clinic owner, 40 booking requests a day, budget approved, wants to start this month | 95 | hot | Telegram alert |
| "What does it cost? Just exploring, maybe next year" | 55 | warm | Sheet only |
| Backlink and followers seller | 0 | spam | Sheet only, no reply drafted |

![Test run in n8n](docs/test-run-crop.png)

Not covered by this test: a live run against the Claude API, Google Sheets and Telegram, and the error workflow.

## Setup

1. In n8n, import `workflows/ai-lead-qualifier.json` and `workflows/error-alert.json`.
2. Add credentials: **Anthropic** (API key), **Google Sheets** (OAuth2), **Telegram** (bot token from @BotFather).
3. Open **Settings** and fill in your business, ideal customer, threshold, Telegram chat ID and Google Sheet ID.
4. In your Google Sheet, add a tab named `Leads` with this header row:
   `received_at, name, email, company, source, message, score, tier, reason, suggested_reply`
5. In the lead workflow's settings, set **Error workflow** to "Error alert", and put your chat ID in its Telegram node.
6. Publish the workflow and send a test lead:

```bash
curl -X POST "https://YOUR-N8N-DOMAIN/webhook/new-lead" \
  -H "Content-Type: application/json" \
  -d '{"name":"Dana Levi","email":"dana@example.com","company":"Bright Dental","message":"We get 40 booking requests a day and want an AI assistant this month.","source":"website form"}'
```

## Change the AI model

The scoring step works with any chat model node. Replace **Claude** with an OpenAI, Gemini or Ollama chat model node and connect it to **Score lead with AI**. The prompt and the output format stay the same.

## Ideas to extend it

- Push hot leads to your CRM through its API.
- Send warm leads a follow-up email after a few days.
- Add more lead sources (Gmail, Typeform, Facebook Lead Ads) in front of **Settings**.

## License

MIT

---

Built by Amit, AI automation developer. Need this set up for your business? [Hire me on Upwork](https://www.upwork.com/freelancers/~01a4a86dc3b211ecbf).
