# Multilingual Help Desk Translator

**INTP302 — Emerging Trends in Software Development · Midterm Team Mini-Project**

A support tool that lets a single English-speaking agent handle tickets in any
language. A customer submits a ticket in their own language; the app **detects**
the language, **translates** the ticket to English for the agent, and
**translates the agent's reply back** into the customer's language. Every ticket
is stored so the team can review history.

- **Frontend + backend:** Next.js 15 (App Router, JavaScript)
- **Hosting:** Azure App Service
- **AI:** Azure AI Translator (language detection + translation, 100+ languages)
- **Storage:** Azure Blob Storage (ticket records as JSON)
- **Config/secrets:** `.env.local` locally, Azure App Settings in production

> **Team:** Samir Karki (Backend / Azure deployment & CI/CD) · Ayush Sainju
> (Frontend / UI & workflow) · Ahmed Shleibik (AI & Data integration /
> Translator + storage + Responsible AI)

---

## Table of contents

1. [What it does](#what-it-does)
2. [Architecture & data flow](#architecture--data-flow)
3. [Run it locally](#run-it-locally)
4. [Environment variables](#environment-variables)
5. [Azure services used](#azure-services-used)
6. [Deploy to Azure](#deploy-to-azure)
7. [Responsible AI review](#responsible-ai-review)
8. [Known limitations](#known-limitations)
9. [Project structure](#project-structure)

---

## What it does

1. A customer submits a support ticket in **any language**.
2. Azure AI Translator **detects** the source language and returns a
   **confidence score**.
3. The ticket is **translated to English** and shown to the agent.
4. The full record is **saved to Azure Blob Storage**.
5. The agent writes a reply in English.
6. The reply is **translated back** into the customer's language, ready to send.
7. The updated record is saved; the **History** page lists all past tickets.

The app ships with a **demo mode** (`USE_MOCK_SERVICES=true`) so you can run and
present the full UI without any Azure resources — translations are simulated and
tickets are held in memory.

## Architecture & data flow

```
                    Browser (Agent UI)
                          │
              submit ticket / agent reply
                          │  (fetch, JSON)
                          ▼
        ┌─────────────────────────────────────────┐
        │   Next.js API routes (server-side only)  │
        │   /api/translate  /api/respond  /api/... │
        │   — Azure keys read from App Settings —  │
        └───────┬───────────────────────┬──────────┘
                │                        │
                ▼                        ▼
      Azure AI Translator        Azure Blob Storage
      (/detect, /translate)      (helpdesk-tickets/*.json)
```

All Azure calls happen **inside API routes on the server**. The subscription key,
region, and storage connection string are never sent to the browser.

### Stored record shape

```json
{
  "id": "uuid",
  "timestamp": "ISO-8601",
  "originalText": "raw ticket text",
  "detectedLanguage": "fr",
  "detectedLanguageName": "French",
  "detectionConfidence": 0.98,
  "englishTranslation": "…",
  "agentResponse": "… (English)",
  "translatedResponse": "… (back to source language)",
  "status": "resolved"
}
```

## Run it locally

**Prerequisites:** Node.js 20+.

```bash
# 1. Install
npm install

# 2. Configure (demo mode needs no Azure account)
cp .env.example .env.local

# 3. Start
npm run dev
# open http://localhost:3000
```

With `USE_MOCK_SERVICES=true` (the default in `.env.example`) the app runs fully
offline. Use the sample-ticket buttons on the console to try French, Spanish, and
Arabic inputs.

To run against **real Azure services**, fill in the keys in `.env.local` and set
`USE_MOCK_SERVICES=false`.

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `AZURE_TRANSLATOR_KEY` | for live mode | Key from the Translator resource. |
| `AZURE_TRANSLATOR_REGION` | for live mode | Resource region, e.g. `canadacentral`. |
| `AZURE_TRANSLATOR_ENDPOINT` | optional | Defaults to the global endpoint. |
| `AZURE_STORAGE_CONNECTION_STRING` | for live mode | Storage account connection string. |
| `AZURE_BLOB_CONTAINER` | optional | Container name (default `helpdesk-tickets`). |
| `USE_MOCK_SERVICES` | optional | `true` = simulated services; `false` = real Azure. |

**Never commit secrets.** `.env`, `.env.local`, and `.env*.local` are gitignored.
In production these values live in **Azure App Service → Configuration →
Application settings**.

## Azure services used

| Service | Purpose |
|---|---|
| **Azure App Service** | Hosts the Next.js app at a public URL. |
| **Azure AI Translator** | `/detect` for language + confidence; `/translate` for both directions. |
| **Azure Blob Storage** | Persists each ticket as a JSON blob in `helpdesk-tickets`. |
| **Azure App Settings** | Holds keys and connection strings securely (not in code). |

## Deploy to Azure

**One-time setup**

1. Create an **Azure AI Translator** resource → copy Key + Region.
2. Create a **Storage account** → copy the connection string.
3. Create an **App Service** (Node 20 LTS, Linux).
4. In App Service → **Configuration → Application settings**, add every variable
   from the table above and set `USE_MOCK_SERVICES=false`.

**Continuous deployment (GitHub Actions)**

`.github/workflows/azure-deploy.yml` builds and deploys on every push to `main`.
Set these repository secrets:

- `AZURE_WEBAPP_NAME` — your App Service name
- `AZURE_WEBAPP_PUBLISH_PROFILE` — from App Service → *Get publish profile*

App Settings (the Azure keys) are configured **on the App Service**, so they are
never stored in the repo or the workflow.

## Responsible AI review

This project uses machine translation, which requires human judgement. Our review
against the six Microsoft Responsible AI principles:

- **Fairness.** Translation quality is uneven across languages. High-resource
  languages (Spanish, French, German) translate more accurately than
  low-resource ones. The UI always shows the detected language and confidence so
  the agent can judge reliability, and the limitation is documented here.
- **Reliability & safety.** Machine translation struggles with slang, technical
  jargon, and regional dialects. Nothing is auto-sent: the agent reviews the
  English translation and approves the reply before it goes out. A low-confidence
  detection (< 70%) triggers a visible warning.
- **Privacy & security.** Ticket text may contain personal information. Keys and
  connection strings live only in Azure App Settings, never in client code or the
  repo. All AI/storage calls run server-side. For the demo we use **synthetic**
  ticket text only — no real customer data.
- **Inclusiveness.** Supporting 100+ languages is itself an accessibility win for
  underserved communities. The UI mirrors layout for **right-to-left** scripts
  (Arabic, Hebrew, Persian, Urdu), keeps sufficient colour contrast, supports
  keyboard navigation with visible focus, and honours `prefers-reduced-motion`.
- **Transparency.** Every machine-translated block is labelled as such, and the
  detected language + confidence score are always visible. The user knows AI is
  involved at each step.
- **Accountability.** The **agent — not the AI — makes the final decision** on
  what reply is sent. The AI assists; a human confirms. Team ownership:
  infrastructure (Samir), UI/UX (Ayush), AI + data (Ahmed).

## Known limitations

- Demo mode's in-memory store **resets on server restart** (expected; live mode
  uses Blob Storage, which persists).
- Translator free tier is capped (2M characters/month) — demo inputs are kept
  short.
- No authentication yet — any visitor can submit and view tickets. Auth is
  planned for the final project (see below).
- Ticket history reads every blob on each load; fine for a demo, but a real
  deployment would page or index (e.g. Azure Table/Cosmos) at scale.

## Project structure

```
src/
├── app/
│   ├── layout.js              # shell, fonts, nav
│   ├── page.js                # console (submit → detect → reply)
│   ├── history/page.js        # ticket dashboard
│   ├── globals.css            # design tokens + Tailwind
│   └── api/
│       ├── translate/route.js # detect + translate to English + save
│       ├── respond/route.js   # back-translate reply + update
│       └── tickets/route.js   # list history
├── components/                # TicketConsole, TranslationBridge, LanguageChip…
└── lib/
    ├── translator.js          # Azure AI Translator (+ mock)
    └── storage.js             # Azure Blob Storage (+ mock)
```

## Future extension (Unit 3 & final project)

- **Agentic AI:** an agent reads the translated ticket, searches a knowledge base
  (Azure AI Search / FAQ blob), and drafts a suggested reply — with
  **human-in-the-loop** approval before anything is sent.
- **Auth:** agent sign-in (Azure AD B2C / Supabase) so agents see only assigned
  tickets.
- **Optional IoT:** a physical desk indicator (Raspberry Pi + Azure IoT Hub)
  showing the count of open untranslated tickets.
#   m u l t i l i n g u a l - h e l p d e s k - t r a n s l a t o r  
 