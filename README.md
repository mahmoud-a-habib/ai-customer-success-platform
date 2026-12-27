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

## Architecture

A support dashboard submits tickets to an n8n workflow, where an AI decision agent first reads the customer's history and the refund/SLA policies, then classifies the ticket with structured JSON output. Simple cases are answered automatically by email, while high-priority or large-refund cases pause for human approval, with a Telegram alert to the manager and a follow-up call scheduled on Google Calendar.

```mermaid
flowchart TD
    A[Support dashboard] --> B[Customer ticket]
    B --> C[n8n workflow]
    C --> D[AI decision agent]
    D --> E[Customer history and refund or SLA policies<br/>Google Sheets and Drive]
    E --> D
    D --> F[Classification JSON<br/>category, priority, sentiment]
    F --> G{Simple case?}
    G -->|Yes| H[Auto-reply by email via Gmail]
    G -->|High priority or large refund| I[Human approval]
    I --> J[Telegram manager alert]
    I --> K[Follow-up call on Google Calendar]
```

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
