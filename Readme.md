# n8n Lead Research Agent

Automated lead research workflow built with n8n.

## What it does
- Accepts a company name via web form
- Fetches live web + news data via Exa.ai
- Generates a prospect brief using Google Gemini Flash
- Emails the brief via Gmail
- Logs the record to a Notion CRM database

## Stack
- n8n (self-hosted via Docker)
- Exa.ai (web + news search)
- Google Gemini Flash (LLM)
- Gmail OAuth (delivery)
- Notion (CRM logging)

## Setup
1. Clone this repo
2. Run `docker compose up -d`
3. Import `workflows/lead-research-agent.json` into n8n
4. Add credentials: Exa API, Gemini API, Gmail OAuth, Notion token
5. Activate the workflow
