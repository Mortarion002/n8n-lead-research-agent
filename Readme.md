# n8n Lead Research Agent

> Automated B2B lead research pipeline — drop a company name, get a full prospect brief in your inbox and logged to Notion CRM.

Built by **Aman Kumar** — Full-Stack & AI Engineer (3rd year B.Tech, CS-IoT)  
[LinkedIn](https://linkedin.com/in/aman-kumar-537a73296) • [GitHub](https://github.com/Mortarion002) • [X](https://x.com/CloudKnight002)

---

## What it does

Submit a company name through a web form. Within 30 seconds:

- Live web content about the company is fetched via Exa.ai neural search
- Recent news from the last 90 days is fetched from Exa.ai's news index
- Both data sources are merged and passed to Google Gemini Flash
- Gemini generates a structured 250-word prospect brief with four sections
- The brief is emailed to the submitter via Gmail
- A structured record is created in a Notion CRM database with Status tracking

Zero manual work. Every submission is fully automated.

---

## Workflow Architecture

```
Form Trigger (n8n)
    └── Code Node (normalize input, build search queries)
            ├── HTTP Request → Exa.ai Web Search
            └── HTTP Request → Exa.ai News Search
                    └── Merge Node (combine both sources)
                            └── Basic LLM Chain + Google Gemini Flash
                                    └── Gmail (send brief to submitter)
                                            └── Code Node (parse brief into sections)
                                                    └── Notion (log to CRM database)
```

**9 nodes. Self-hosted. Fully automated.**

---

## Prospect Brief Format

Every brief Gemini generates follows this structure:

```
COMPANY OVERVIEW
What the company does, their customers, and business model.

RECENT NEWS
Announcements from the last 90 days worth mentioning in outreach.

LIKELY PAIN POINTS
Based on their size and industry — problems they're likely trying to solve.

OUTREACH ANGLE
One specific, non-generic opening line for a cold email.
```

Example output for Razorpay:

> **OUTREACH ANGLE:** Saw your NPCI partnership for Agentic Payments on Claude; how are you optimizing API performance and data integrity for those real-time, AI-driven transactions?

---

## Tech Stack

| Layer | Technology |
|---|---|
| Workflow automation | n8n (self-hosted via Docker) |
| Web + news search | Exa.ai neural search API |
| LLM | Google Gemini 2.0 Flash (free tier) |
| Email delivery | Gmail OAuth2 |
| CRM logging | Notion Internal Integration API |
| Infrastructure | Docker Compose (WSL2 / Linux) |
| Language | JavaScript (n8n Code nodes) |

---

## Notion CRM Schema

Every research run creates a page in your Notion database with these properties:

| Property | Type | Value |
|---|---|---|
| Company | Title | Company name |
| Date Researched | Date | Auto-set to run date |
| Submitted By | Text | Submitter's email |
| Overview | Text | Company overview section |
| Recent News | Text | News section |
| Pain Points | Text | Pain points section |
| Outreach Angle | Text | Cold email opener |
| Status | Select | New → Contacted → Replied → Qualified |

---

## Prerequisites

- Docker Desktop with WSL2 integration enabled
- Node.js (for any local tooling)
- Accounts and API keys for:
  - [Exa.ai](https://exa.ai) — web + news search
  - [Google AI Studio](https://aistudio.google.com) — Gemini API key
  - Gmail — OAuth2 via Google Cloud Console
  - [Notion](https://notion.so) — Internal Integration token

---

## Setup

### 1. Clone the repo

```bash
git clone https://github.com/Mortarion002/n8n-lead-research-agent.git
cd n8n-lead-research-agent
```

### 2. Configure environment

```bash
cp .env.example .env
```

Edit `.env` with your preferred n8n admin password:

```env
N8N_BASIC_AUTH_PASSWORD=your-secure-password
```

### 3. Start n8n

```bash
docker compose up -d
```

n8n will be available at `http://localhost:5678`. First run pulls the image (~300MB).

### 4. Import the workflow

- Open `http://localhost:5678`
- Go to **Workflows** → **Import from file**
- Select `workflows/lead-research-agent.json`

### 5. Add credentials

Add these four credentials in n8n (Settings → Credentials or directly inside nodes):

**Exa API** (Header Auth)
```
Name:  x-api-key
Value: your-exa-api-key
```

**Google Gemini** (Gemini API credential)
```
API Key: your-gemini-api-key
```

**Gmail** (OAuth2)
- Create a Google Cloud project
- Enable Gmail API
- Create OAuth2 credentials (Web application)
- Redirect URI: `http://localhost:5678/rest/oauth2-credential/callback`
- Add your Gmail as a test user in OAuth consent screen

**Notion** (Internal Integration Token)
- Go to `notion.so/my-integrations`
- Create integration → copy token
- Connect integration to your CRM database

### 6. Set up Notion database

Create a Notion database named `Lead Research CRM` with these properties:

```
Company          → Title
Date Researched  → Date
Submitted By     → Text
Overview         → Text
Recent News      → Text
Pain Points      → Text
Outreach Angle   → Text
Status           → Select (New, Contacted, Replied, Qualified)
```

Connect your n8n integration to this database via the **...** menu → Connections.

### 7. Activate

- Open the workflow in n8n
- Click the **Inactive** toggle → it turns green (**Active**)
- Copy the **Production URL** from the Form Trigger node
- Bookmark it — that's your live form

---

## Usage

Open the production form URL → enter a company name and your email → submit.

Within 20–30 seconds:
- Email arrives with the prospect brief
- Notion CRM row is created with Status: New

Update the Status field in Notion as you work through your outreach.

---

## Cost per run

| Service | Cost |
|---|---|
| Exa.ai web search | ~$0.007 |
| Exa.ai news search | ~$0.007 |
| Google Gemini Flash | Free (1500 req/day) |
| Gmail | Free |
| Notion | Free |
| **Total** | **~$0.014 per company** |

---

## Docker commands

```bash
# Start
docker compose up -d

# Stop (data is preserved)
docker compose down

# View logs
docker compose logs -f n8n

# Full reset (deletes all workflows and data)
docker compose down -v
```

---

## Roadmap

- [ ] Google Sheets trigger — team drops names into a shared sheet, briefs auto-generate
- [ ] Proxycurl integration — LinkedIn headcount, funding stage, recent posts
- [ ] Status-based follow-up — Notion status change triggers a follow-up email reminder
- [ ] Error handling — IF node catches API failures and sends alert instead of silent fail
- [ ] VPS deployment — always-on, accessible from any device

---

## Reach Me Out - 

[LinkedIn](https://linkedin.com/in/aman-kumar-537a73296) • [GitHub](https://github.com/Mortarion002) • [Email](mailto:resoamankumar@gmail.com)