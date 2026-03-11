# family-agent

A lightweight, fully local AI agent that monitors a family Gmail inbox and automatically adds calendar events. No cloud services, no subscriptions, no data leaving the home network.

Built and deployed on an Apple Silicon Mac Mini running continuously as a home server.

---

## What It Does

The agent runs on a scheduled loop. Each cycle it:

1. Connects to Gmail via the Google API and scans for emails from trusted senders
2. Passes each relevant email to a locally hosted LLM with a structured prompt
3. Parses the LLM response to extract event titles, dates, times, and family member assignments
4. Creates events in Google Calendar with appropriate labels (e.g. `Child1:`, `Child2:`, `Family:`)
5. Logs each event to a Google Sheet for review
6. Sends an alert email if the LLM flags something time-sensitive

A separate dashboard process reads the agent log in real time and serves a local web UI for monitoring runs, events, errors, and agent health.

---

## Architecture

```
Gmail Inbox
     │
     ▼
 Gmail API  ──────────────────────────────────────────────┐
     │                                                     │
     ▼                                                     ▼
Email Filter                                        Alert Email
(keywords +                                     (Gmail API send)
trusted senders)
     │
     ▼
 Ollama (local LLM)
     │
     ▼
JSON Event Extraction
{"events": [...], "alert": "..."}
     │
     ├──────────────────────┐
     ▼                      ▼
Google Calendar         Google Sheets
  (add event)           (audit log)
     │
     ▼
processed_ids.json
(deduplication state)

────────────────────────────────────────────

agent.log  ──►  dashboard.py  ──►  Browser UI
               (HTTP server)
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3 |
| LLM runtime | Ollama (local, GPU-accelerated) |
| Email | Gmail API (OAuth 2.0) |
| Calendar | Google Calendar API |
| Audit log | Google Sheets API |
| Dashboard | Python HTTPServer and vanilla JS |
| Process management | macOS launchd |
| Hardware | Apple Silicon Mac Mini |

---

## Key Design Decisions

**Fully local LLM.** All email content is processed on device. Nothing is sent to any external AI API. This was a deliberate choice for a system handling family communications.

**Structured JSON output with fallback handling.** The agent prompts the LLM to return a strict JSON schema and includes error handling for malformed responses, plus regex stripping of reasoning tokens that some models output before their final answer.

**Deduplication via persistent state.** Processed Gmail message IDs are written to a local JSON file after each successful run, so the agent survives restarts without reprocessing old emails.

**Member-aware event labeling.** The system prompt instructs the LLM to prefix event titles based on context clues in the email, mapping to individual family members or the whole family.

**launchd instead of cron.** Both the agent and dashboard run as launchd system daemons with auto-restart and throttle settings, meaning they start on boot, restart on crash, and handle conflicts gracefully.

**Separation of concerns.** The agent and dashboard are completely independent processes. The dashboard is read-only and parses the log file to serve its UI. If the dashboard crashes, the agent keeps running.

---

## Dashboard

A monitoring UI served locally on the home network.

- Total events captured and breakdown by family member
- Recent runs with email count and event count per cycle
- Last run timestamp and agent online/offline status
- Error and warning feed parsed from the agent log

No framework, no build step. Just a single Python file serving hand-written HTML, CSS, and JS.

---

## File Structure

```
family-agent/
├── family_agent.py              # Core agent loop
├── dashboard.py                 # Log parser and HTTP dashboard server
├── com.famagent.agent.plist     # launchd daemon config (agent)
├── com.famagent.dashboard.plist # launchd daemon config (dashboard)
├── .gitignore
└── README.md
```

**Not included in this repo:**
- `credentials.json` — Google OAuth client credentials
- `token.json` — OAuth access and refresh tokens
- `processed_ids.json` — Gmail message ID state
- Log files

---

## Setup Overview

1. Create a Google Cloud project and enable Gmail, Calendar, and Sheets APIs
2. Configure an OAuth consent screen and download `credentials.json`
3. Install Ollama and pull a capable instruction-following model
4. Install Python dependencies: `google-auth-oauthlib`, `google-api-python-client`, `ollama`
5. Run the agent once manually to complete the OAuth flow and generate `token.json`
6. Install the launchd plists for auto-start on boot

---

## Lessons Learned and What Is Next

Building this highlighted the practical gap between getting an LLM to work in isolation and running it reliably as a background service. The main challenges were prompt engineering for consistent JSON output, handling model reasoning tokens in the response pipeline, and working through macOS launchd daemon behavior.

Potential next steps include n8n integration for multi-app automation, expanding to process other inboxes or document types, adding a mobile-friendly dashboard view, and replacing the polling loop with Gmail push notifications.
