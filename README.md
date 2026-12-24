# Customer Support AI Agent: Edge Realty

AI customer support agents built with n8n for a fictional real estate company called Edge Realty. This repo has two versions of the agent. Pick one below.

## Which version should I use?

| | v1: Basic RAG Agent | v2: Expert Support Agent |
|---|---|---|
| Best for | Learning RAG, quick demo | Real business use |
| Channel | n8n chat | WhatsApp |
| Knowledge base (RAG) | Yes | Yes |
| Conversation memory | No | Yes, per user |
| Lead capture (name, email) | No | Yes, saved to Google Sheets |
| Human handoff | No | Yes, Gmail alert to your team |
| Setup difficulty | Easy | Medium |
| File | `v1/Customer Support Agent.json` | `v2/Expert Support Agent.json` |

**New here? Start with v1 to understand the basics. Want the production-ready agent? Use v2.**

## What each version does

### v1: Basic RAG Agent
- Accepts customer questions via chat
- Searches the knowledge base using vector similarity
- Returns accurate, context-aware answers

### v2: Expert Support Agent
- Answers customer questions on WhatsApp using the knowledge base
- Remembers each customer's conversation
- Collects name and email, and saves them to Google Sheets
- Detects when a customer needs a human and emails your team
- Replies only from the knowledge base and politely declines out-of-scope questions

## Tech Stack
- n8n (workflow automation)
- Pinecone (vector database)
- Ollama, nomic-embed-text (embeddings)
- Groq (LLM)
- Google Drive (knowledge base storage)
- Gmail (alerts and notifications)
- v2 only: WhatsApp Business API, Google Sheets

## Setup

### v1
1. Import `v1/Customer Support Agent.json` into n8n
2. Connect your own credentials (Pinecone, Groq, Ollama, Google Drive)
3. Upload `Edge_Realty_Knowledge_Base.pdf` to Google Drive
4. Update the Google Drive file ID in the workflow
5. Activate the workflow

### v2
1. Import `v2/Expert Support Agent.json` into n8n
2. Connect your own credentials (Pinecone, Groq, Ollama, Google Drive, Google Sheets, Gmail, WhatsApp)
3. Upload `Edge_Realty_Knowledge_Base.pdf` to Google Drive
4. Create a Google Sheet with the columns: `Name`, `Email`, `Phone no.`
5. Replace these placeholders in the workflow with your own values:
   - `YOUR_GOOGLE_DRIVE_FILE_ID`
   - `YOUR_GOOGLE_SHEET_ID`
   - `YOUR_WHATSAPP_PHONE_NUMBER_ID`
   - `YOUR_TEAM_EMAIL@example.com`
6. Make your n8n instance reachable from the internet so WhatsApp can send messages to the webhook
7. Activate the workflow

## Note
All credentials, IDs, emails, and URLs have been removed from both workflow files. Add your own before running.
