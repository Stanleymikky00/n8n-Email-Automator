# n8n Email Automator

An automated email processing workflow built with [n8n](https://n8n.io/).

## Features
- **Gmail Trigger**: Fetch new emails automatically.
- **AI Agent (Groq Chat Model)**: Classifies emails (e.g., sponsorship vs non-sponsorship).
- **Structured Output Parser**: Ensures consistent JSON output.
- **Airtable**: Saves important email data into a table.
- **Optional LLM Chain**: Generates summaries or replies.

## How It Works
1. The Gmail Trigger fetches new emails.
2. Email content is processed and normalized.
3. The AI Agent classifies the email.
4. If it's a sponsorship, the workflow logs it to Airtable.
5. Otherwise, it does nothing.

## Requirements
- n8n (self-hosted or cloud)
- Gmail API setup with OAuth2
- Groq API key (free at [https://console.groq.com](https://console.groq.com))
- Airtable account & base

## Installation
1. Download the `workflow/email-automator.json` file from this repo.
2. In n8n, go to **Workflows → Import from File** and select the file.
3. Reconnect credentials for Gmail, Groq, and Airtable.

