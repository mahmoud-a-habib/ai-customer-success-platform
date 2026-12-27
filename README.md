# AI Customer Success & Complaint Resolution Platform

A web support dashboard connected to an n8n workflow with an AI decision agent.

## What it does

- Reads customer history and refund/SLA policies before deciding
- Classifies each ticket by category, priority, and sentiment with structured JSON output
- Auto-replies to simple cases by email
- Pauses high-priority or large-refund cases for human approval
- Sends manager alerts on Telegram and schedules follow-up calls

## Tech

n8n · AI agents · JavaScript · Google Sheets · Google Drive · Gmail · Telegram · Google Calendar

## Screenshots

Demo data only.

![Dashboard](screenshots/01-dashboard.png)
![Case approval](screenshots/02-case-approval.png)
![Analytics](screenshots/03-analytics.png)
![Submit simulation](screenshots/04-submit-simulation.png)

## Code

Sanitized source is in [`src/`](src/):

- `src/support_dashboard.html` — the support dashboard UI
- `src/n8n_workflow.json` — the n8n workflow (importable into n8n)
- `src/SETUP.md` — setup notes and the placeholders to replace with your own values

All sample data is fictional, and resource IDs (Google Sheets/Drive, Telegram, webhook) are placeholders.
