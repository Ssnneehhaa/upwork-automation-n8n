# upwork-automation-n8n
# Upwork Automation Workflow (n8n)

## Overview
This project is an AI-powered Upwork lead automation workflow built in n8n.  
It fetches Upwork jobs using Apify, filters jobs posted within the last 6 hours, uses AI to score/classify jobs, and stores qualified leads into Airtable.

## Tech Stack
- n8n (Docker)
- Apify (Upwork scraping)
- OpenAI / Gemini (AI scoring)
- Airtable (lead database)

## Workflow Features
✅ Runs end-to-end  
✅ Scheduled trigger every 8 hours  
✅ Filters jobs posted in the last 6 hours  
✅ AI scoring output includes:
- Score (1–10)
- Priority (High/Medium/Low)
- Reasoning  
✅ Airtable record creation

## Setup Instructions (Docker)
### 1. Install Docker
Install Docker Desktop for Windows.

### 2. Run n8n
```bash
docker run -it --rm -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n
