# Multi-Agent Operations & Automated Reporting System

A modular, zero-cost multi-agent workflow system built with **n8n**, **Google Gemini API**, **Google Sheets**, and **Gmail**. It automates core operational workflows—from lead research and content drafting to onboarding tracking and daily executive briefings—coordinated through a single centralized spreadsheet (`Master_Product_Brain`).

## Problem Statement
Early-stage teams and solo operators lose hours every day switching between spreadsheets, email threads, research tabs, and manual status updates. This system replaces fragmented manual tasks with **5 coordinated AI agents** reading from and writing back to one structured source of truth.

## System Architecture
All agents run on a self-hosted **n8n** instance and synchronize state through the **Master_Product_Brain** Google Sheet:
1. **Trigger Layer:** Scheduled cron triggers or sheet-row status updates start each agent automatically.
2. **State & Memory Layer (`Master_Product_Brain`):** Google Sheets acts as the central operational database storing leads, content queues, onboarding status, and workflow logs.
3. **Reasoning Layer (Google Gemini API):** Processes raw inputs, generates structured JSON outputs, drafts outreach/content, and summarizes daily operational metrics.
4. **Action & Delivery Layer (Gmail & REST APIs):** Sends formatted drafts, updates tracker rows, logs errors, and delivers the daily executive briefing.

## Agent Breakdown
| Agent | File | Core Responsibility |
| :--- | :--- | :--- |
| **Agent 1: Scout & Outreach** | `workflows/agent-1-scout-outreach.json` | Researches target prospects and drafts personalized outreach |
| **Agent 2: Content & Growth** | `workflows/agent-2-content-growth.json` | Generates structured marketing drafts and content hooks |
| **Agent 3: Onboarding & Billing** | `workflows/agent-3-onboarding-billing.json` | Coordinates onboarding checklists, follow-ups, and billing status |
| **Agent 4: Operations Monitor** | `workflows/agent-4-operations-monitor.json` | Tracks task handoffs, flags stalled records, and audits health |
| **Agent 5: CEO Daily Briefing** | `workflows/agent-5-daily-briefing.json` | Aggregates cross-agent activity into a daily Gmail executive briefing |

## Tech Stack
- **Orchestration:** n8n (Self-Hosted / Local)
- **LLM & Reasoning:** Google Gemini API
- **Central Data Store:** Google Sheets (`Master_Product_Brain`)
- **Integrations:** Gmail API, REST APIs, JSON Payload Processing

## Quick Setup
1. Start n8n locally: `npx n8n`
2. Import the workflow JSON files from `workflows/` into n8n.
3. Configure your Google Gemini API, Google Sheets, and Gmail credentials inside n8n (see `.env.example`).
4. Run each workflow in test mode before enabling scheduled triggers.

## Security Note
All exported workflow `.json` files in this repository are sanitized. No API keys, O
