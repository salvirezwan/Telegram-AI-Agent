# Intelligent Telegram Email Assistant 🤖📩

An intermediate-level AI agent built with **n8n**, capable of managing a Gmail inbox directly from Telegram. The agent uses **Google Gemini** as its brain to understand natural language commands, summarize emails, and draft complex replies autonomously.

---

## 🌟 Features

* **Natural Language Interface:** Talk to your email inbox like a human via Telegram.
* **Inbox Summarization:** "What did I miss today?" fetches and summarizes recent emails.
* **Smart Drafting:** "Draft a polite decline to that last invoice" creates a real draft in Gmail for review.
* **Conversational Memory:** Remembers context from previous messages in the same session.
* **Tool-Based Architecture:** Uses specialized sub-workflows for secure API interactions.

![Chat](./images/chat_ss.png)
---

## 🏗️ Architecture & Tech Stack

This project uses a self-hosted low-code orchestration platform to glue together various AI and API services.

| Component | Technology Used | Purpose |
| :--- | :--- | :--- |
| **Orchestrator** | [n8n](https://n8n.io/) (Docker) | Managing workflows and tool execution. |
| **Brain (LLM)** | Google Gemini (Pro recommended) | Reasoning, intent classification, and response generation. |
| **Frontend** | Telegram Bot API | User interface for chat. |
| **Backend Services**| Gmail API (OAuth2) | Reading emails and creating drafts. |
| **Networking** | Cloudflare Tunnel / n8n Tunnel | Exposing the local Docker container to public webhooks. |

---

## 📋 Prerequisites

* **Docker** installed locally.
* **Telegram Account** (to create a bot).
* **Google Cloud Platform Account** (for Gmail API credentials).
* **Google AI Studio Key** (Gemini API key).

---

## ⚙️ Installation & Setup

### Phase 1: n8n Setup (Docker)
For a stable development environment, it is recommended to run n8n with a persistent webhook URL rather than relying on temporary tunnels.

```bash
# Run n8n in Docker (example using standard tunnel for quick start)
# Replace 'your-unique-subdomain' with something unique to you.
docker run -it --rm \
  --name n8n \
  -p 9000:5678 \
  -v n8n_data:/home/node/.n8n \
  -e N8N_TUNNEL_SUBDOMAIN=your-unique-subdomain \
  -e WEBHOOK_URL=[https://your-unique-subdomain.hooks.n8n.cloud/](https://your-unique-subdomain.hooks.n8n.cloud/) \
  docker.n8n.io/n8nio/n8n start --tunnel
```

*Access the editor at: `http://localhost:9000`*

### Phase 2: Credential Configuration

#### 1. Telegram Bot
1.  Chat with `@BotFather` on Telegram.
2.  Send `/newbot`, choose a name and username.
3.  Copy the **API Token**.
4.  In n8n: **Credentials** → **Telegram API** → Paste token.

#### 2. Google Gemini
1.  Get an API key from [Google AI Studio](https://aistudio.google.com/).
2.  In n8n: **Credentials** → **Google Gemini Chat Model** → Paste key.

#### 3. Gmail OAuth2 (The Tricky Part)
1.  Go to **Google Cloud Console** → New Project.
2.  **Enable API:** Search for and enable "Gmail API".
3.  **OAuth Consent Screen:**
    * Type: `External`.
    * App Status: `Testing`.
    * **IMPORTANT:** Add your personal Gmail address to **Test Users**.
4.  **Create Credentials (OAuth Client ID):**
    * Type: `Web Application`.
    * **Authorized Javascript Origins:** `https://your-unique-subdomain.hooks.n8n.cloud`
    * **Authorized Redirect URIs:** `https://your-unique-subdomain.hooks.n8n.cloud/rest/oauth2-credential/callback`
5.  Copy the **Client ID** and **Client Secret**.
6.  In n8n: **Credentials** → **Gmail OAuth2 API** → Paste ID and Secret.
    * **Scopes:** `https://www.googleapis.com/auth/gmail.modify`

---

## 🧠 Workflow Architecture

The project consists of three separate workflows in n8n:

### 1. Main Agent (The Brain)
* **Trigger:** Telegram Trigger (Message event).
* **Core Node:** AI Agent (Conversational Type).
    * *Model:* Google Gemini Pro (recommended over Flash for better tool use).
    * *Memory:* Window Buffer or Simple Memory (Session ID linked to Telegram Chat ID).
    * *System Prompt:* Defines the assistant persona and strict rules for tool usage.
* **Output:** Telegram node (replies to user).

![Main Agent](./images/main_agent.png)

### 2. Tool A: Read Inbox
* **Trigger:** Execute Workflow Trigger.
* **Action:** Gmail Node (Operation: `Get Many`).
* *Returns:* JSON array of recent emails (sender, subject, snippet).

![Read Inbox](./images/read_inbox.png)

### 3. Tool B: Draft Email
* **Trigger:** Execute Workflow Trigger.
* **Action:** Gmail Node (Operation: `Create Draft`).
* *Inputs:* Expects `to_email`, `subject`, and `body` variables from the AI Agent.


![Draft Email](./images/draft_email.png)

---

## 🚀 Usage Guide

Once all workflows are active, chat with your bot on Telegram:

| Intent | Example Command | Agent Action |
| :--- | :--- | :--- |
| **Check Inbox** | "Do I have any new emails recently?" | Calls `read_inbox`, summarizes findings. |
| **Drafting** | "Draft a polite decline to that last invoice" | Calls `draft_email` with derived context, creates draft in Gmail. |
| **General Chat** | "Who are you?" | Replies directly using LLM knowledge (no tool). |

---

## 🔧 Troubleshooting & Known Issues

* **Agent is "Lazy" (Ignores tools):**
    * *Symptom:* replies "I'm ready" instead of checking emails.
    * *Fix:* Upgrade LLM to Gemini Pro. Make Tool Descriptions explicitly mandatory (e.g., start description with "CRITICAL: MUST USE THIS TOOL...").
* **Google Auth 403 Error:**
    * *Fix:* Ensure your email is in the "Test Users" list in Google Cloud Console.
* **Webhook Errors / Bot doesn't reply:**
    * *Fix:* The tunnel URL may have changed. Restart the Docker container and ensure the `WEBHOOK_URL` environment variable matches the active tunnel.
* **"Referenced node doesn't exist" error:**
    * *Fix:* Occurs when manually testing tool workflows without input data. Test via the Main Agent instead.
