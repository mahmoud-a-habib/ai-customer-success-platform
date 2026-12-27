# Setup

This folder contains a sanitized, public copy of the AI Customer Success &
Complaint Resolution Platform. All sample customers, cases, emails, and IDs in
these files are **fictional demo data** — no real customer data, credentials,
or account identifiers are included.

## Files

- `support_dashboard.html` — the standalone web dashboard (Arabic-first UI with
  an English toggle). Open it directly in a browser; it runs with a built-in
  simulation engine and demo data, so it works with no backend at all.
- `n8n_workflow.json` — the n8n workflow that receives tickets via webhook,
  reads customer history from Google Sheets and the company policy from Google
  Drive, runs the AI decision agent, and then either auto-replies or pauses
  for human approval (Gmail draft + Telegram alert + Calendar follow-up).

## Placeholders to replace with your own values

Before using this against real systems, replace every placeholder below with
your own values. Never commit your real values or credentials to a public
repository.

| Placeholder | Where | Replace with |
| --- | --- | --- |
| `https://your-n8n-instance.example.com/webhook/your-webhook-path` | Dashboard webhook settings | The production webhook URL of your own n8n instance |
| `your-webhook-path` | `n8n_workflow.json` (Webhook node) and the dashboard | The webhook path you choose in n8n |
| `your-approval-webhook-path` | `n8n_workflow.json` (Approval Webhook node) | The approval webhook path you choose in n8n |
| `YOUR_GOOGLE_SHEET_ID` | `n8n_workflow.json` (both Google Sheets nodes) and the dashboard's downloadable workflow snippet | The document ID of your own Google Sheet (customers + cases) |
| `YOUR_GOOGLE_DRIVE_FILE_ID` | `n8n_workflow.json` (Google Drive node) and the dashboard's downloadable workflow snippet | The file ID of your own company-policy document in Google Drive |
| `YOUR_TELEGRAM_CHAT_ID` | `n8n_workflow.json` (Telegram Manager Alert node) | Your own Telegram chat ID for manager alerts |
| `@your_bot` | Dashboard demo data | Your own Telegram bot/channel handle, if you display one |

## Running it

1. **Dashboard only:** open `support_dashboard.html` in a browser. The demo
   cases and the built-in simulation work immediately, offline from any real
   backend.
2. **With n8n:** import `n8n_workflow.json` into your n8n instance
   (Workflows → Import from File). Then, inside n8n:
   - replace the placeholders in the table above,
   - connect your own credentials for Google Sheets, Google Drive, Gmail,
     Google Calendar, Telegram, and your AI model — credentials are created
     in n8n itself and are intentionally not part of this export,
   - activate the workflow and copy its production webhook URL.
3. **Connect the two:** paste that webhook URL into the dashboard's n8n
   webhook settings field and save. New tickets submitted from the dashboard
   are then sent to your workflow; without a URL, the dashboard stays in
   simulation mode.

## Notes

- The Google Sheet is expected to have a customers sheet (looked up by
  `Customer_ID`) and a cases sheet the workflow appends/updates.
- High-priority or large-refund cases pause for human approval: the workflow
  creates a Gmail draft and sends a Telegram alert instead of replying
  automatically.
- Keep API keys, bot tokens, and real document/chat IDs in n8n's credential
  store or environment variables — not in these files.
