# 📬 Gmail Inbox Agent — Gemini Classifier + Rejection Drafter

> An intelligent n8n agentic workflow that automatically classifies your Gmail inbox using Google Gemini AI, applies smart labels, and drafts personalized feedback replies to job rejection emails — all hands-free, every hour.

---

## 🎬 Demo

https://github.com/user-attachments/assets/4e809ae2-f094-4821-8e6b-a4666fc30359

## 🤖 Claude Desktop + MCP Integration

This workflow is fully accessible via **Claude Desktop** through an MCP (Model Context Protocol) integration with n8n.

By connecting n8n's MCP server to Claude Desktop, you can:
- **Trigger this workflow via natural language** — just ask Claude to run your Gmail Inbox Agent
- **Monitor workflow executions** from within Claude Desktop chat
- **List, search, and execute** any n8n workflow without opening the n8n UI

### How it works
```
Claude Desktop  ──MCP──▶  n8n MCP Server  ──▶  n8n Workflow Engine  ──▶  Gmail + Gemini APIs
```

Setting up MCP access is covered in the [MCP Integration](#-mcp-integration-with-claude-desktop) section below.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Architecture & Information Flow](#-architecture--information-flow)
- [Workflow Nodes — Full Breakdown](#-workflow-nodes--full-breakdown)
- [Prerequisites](#-prerequisites)
- [Authentication Setup](#-authentication-setup)
- [Installation & Import](#-installation--import)
- [MCP Integration with Claude Desktop](#-mcp-integration-with-claude-desktop)
- [Configuration](#-configuration)
- [How to Use](#-how-to-use)
- [Troubleshooting](#-troubleshooting)
- [License](#-license)

---

## 🌟 Overview

The **Gmail Inbox Agent** is an autonomous agentic n8n workflow designed to eliminate manual inbox management. It runs every hour, fetches recent unprocessed emails, sends them to **Google Gemini 2.5 Flash** for AI classification, applies Gmail labels automatically, and — for job rejection emails specifically — drafts a polished, professional feedback request reply.

### Key Features

| Feature | Description |
|---|---|
| ⏰ Hourly automation | Runs every hour via Schedule Trigger |
| 🤖 AI Classification | Gemini 2.5 Flash classifies emails into 3 categories |
| 🏷️ Auto-labeling | Applies Gmail labels dynamically, creates them if missing |
| ✉️ Draft replies | Auto-generates rejection feedback request drafts |
| 🔁 MCP accessible | Fully triggerable from Claude Desktop via n8n MCP |
| 🚫 Self-filtering | Skips emails sent by yourself |

### Email Categories

The AI classifies every email into exactly one of:
- `Job-Application-Related`
- `Action-Needed`
- `General-Purpose`

---

## 🔀 Architecture & Information Flow

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                         GMAIL INBOX AGENT WORKFLOW                           │
└──────────────────────────────────────────────────────────────────────────────┘

  ┌─────────────────┐
  │ ⏰ Run Every    │  Triggers every hour (Europe/Berlin timezone)
  │    Hour         │  Outputs: timestamp metadata
  └────────┬────────┘
           │
           ▼
  ┌─────────────────┐
  │ 📥 Get          │  Gmail API: Fetches all emails matching:
  │    Unprocessed  │  newer_than:1d  -label:processed  -in:draft
  │    Emails       │  Outputs: raw Gmail message objects
  └────────┬────────┘
           │
           ▼
  ┌─────────────────┐
  │ 🔍 Skip Emails  │  Filter: Removes emails where From contains
  │    Sent By Me   │  your own Gmail address
  └────────┬────────┘
           │
           ▼
  ┌─────────────────┐
  │ 🔨 Build Gemini │  Code node: Constructs Gemini API payload.
  │    Payload      │  Extracts: messageId, threadId, from,
  │                 │  subject, snippet → builds classify prompt
  └────────┬────────┘
           │
           ▼
  ┌─────────────────┐
  │ 🤖 Gemini:      │  HTTP POST to Gemini 2.5 Flash API
  │    Classify     │  Returns: category, is_rejection, draft_reply
  │    Email        │  (structured JSON via responseMimeType)
  └────────┬────────┘
           │
           ▼
  ┌─────────────────┐
  │ 🔧 Parse Gemini │  Code node: Parses AI response JSON.
  │    Response     │  Maps: category → labelName (spaces→dashes)
  │                 │  Falls back gracefully on parse errors
  └────────┬────────┘
           │
           ▼
  ┌─────────────────┐
  │ 📋 Get All      │  Gmail API: Fetches full list of existing
  │    Gmail Labels │  labels (id + name) for the account
  └────────┬────────┘
           │
           ▼
  ┌─────────────────┐
  │ 🔎 Check Which  │  Code node: Compares needed labels vs
  │    Labels Exist │  existing labels. Builds labelsToCreate[]
  │                 │  and existingLabelIds map
  └────────┬────────┘
           │
           ▼
  ┌─────────────────────────────────────┐
  │ ❓ New Labels Needed?               │
  │   labelsToCreate.length > 0 ?       │
  └────┬───────────────────────────┬────┘
       │ YES                       │ NO
       ▼                           │
  ┌─────────────┐                  │
  │ 📝 Expand   │                  │
  │    Labels   │                  │
  │    To Create│                  │
  └──────┬──────┘                  │
         ▼                         │
  ┌─────────────┐                  │
  │ 🏷️ Create   │                  │
  │    Missing  │                  │
  │    Label    │                  │
  └──────┬──────┘                  │
         │                         │
         └──────────┬──────────────┘
                    ▼
  ┌─────────────────┐
  │ 🔗 Merge —      │  Code node: Re-merges both branches.
  │    Restore      │  Restores full email context from
  │    Email Context│  "Check Which Labels Exist" node
  └────────┬────────┘
           │
           ▼
  ┌─────────────────┐
  │ 🏷️ Apply        │  Gmail API: Applies the AI-determined
  │    Category     │  category label to the email
  │    Label        │
  └────────┬────────┘
           │
           ▼
  ┌─────────────────────────────────────┐
  │ ❓ Is Job Rejection?                │
  │   is_rejection === true ?           │
  └────┬───────────────────────────┬────┘
       │ YES                       │ NO
       ▼                           ▼
  ┌─────────────┐           ┌─────────────┐
  │ ✉️ Create   │           │ 🏷️ Label:   │
  │    Draft    │           │    Processed│
  │    Feedback │           │   (Normal)  │
  │    Reply    │           └─────────────┘
  └──────┬──────┘
         ▼
  ┌─────────────┐
  │ 🏷️ Label:  │
  │    Draft-   │
  │    Created  │
  └──────┬──────┘
         ▼
  ┌─────────────┐
  │ 🏷️ Label:  │
  │    Processed│
  │  (Rejection)│
  └─────────────┘
```

---

## 🧩 Workflow Nodes — Full Breakdown

### 1. ⏰ Run Every Hour
**Type:** `n8n-nodes-base.scheduleTrigger`

Fires the workflow on an hourly schedule. Configured for `Europe/Berlin` timezone. Outputs current timestamp metadata downstream.

---

### 2. 📥 Get Unprocessed Emails
**Type:** `n8n-nodes-base.gmail` (getAll operation)

Fetches all emails from Gmail matching:
```
newer_than:1d -label:processed -in:draft
```
This ensures only new (last 24h), unprocessed, non-draft emails are handled. Returns full Gmail message objects.

---

### 3. 🔍 Skip Emails Sent By Me
**Type:** `n8n-nodes-base.filter`

Filters out any email where the `From` field contains your own Gmail address. This prevents the workflow from processing emails you sent yourself.

**Condition:** `From` does **not** contain `<your-email@gmail.com>`

---

### 4. 🔨 Build Gemini Payload
**Type:** `n8n-nodes-base.code` (JavaScript)

Constructs the request payload for Gemini. Extracts key fields from the Gmail message:
- `messageId`, `threadId`, `from`, `subject`, `snippet`

Builds a detailed classification prompt instructing Gemini to:
- Classify into one of 3 categories
- Detect if it's a job rejection (`is_rejection: true/false`)
- If rejection: write a draft reply in the **same language** as the email, under 150 words

Uses `responseMimeType: "application/json"` for structured output.

---

### 5. 🤖 Gemini: Classify Email
**Type:** `n8n-nodes-base.httpRequest`

**Endpoint:**
```
POST https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=YOUR_API_KEY
```

Sends the Gemini payload and receives structured JSON back with:
```json
{
  "category": "Job-Application-Related",
  "is_rejection": true,
  "draft_reply": {
    "subject": "Re: Your Application",
    "body": "Dear Hiring Team, ..."
  }
}
```

---

### 6. 🔧 Parse Gemini Response
**Type:** `n8n-nodes-base.code` (JavaScript)

Parses the raw Gemini API response. Extracts the text content, parses JSON, and maps `category` to a `categoryLabel` (spaces replaced with dashes for valid Gmail label names).

**Fallback:** If parsing fails, defaults to `General-Purpose`, `is_rejection: false`.

---

### 7. 📋 Get All Gmail Labels
**Type:** `n8n-nodes-base.gmail` (label → list operation)

Fetches the complete list of existing Gmail labels for the authenticated account. Used to check if the AI-determined label already exists before creating it.

---

### 8. 🔎 Check Which Labels Exist
**Type:** `n8n-nodes-base.code` (JavaScript)

Compares the labels needed (`categoryLabel` + `processed`) against existing Gmail labels. Outputs:
- `labelsToCreate[]` — labels that need to be created
- `existingLabelIds` — map of `name → id` for all current labels

---

### 9. ❓ New Labels Needed?
**Type:** `n8n-nodes-base.if`

Routes to the label creation branch if `labelsToCreate.length > 0`, otherwise skips directly to merging.

---

### 10. 📝 Expand Labels To Create
**Type:** `n8n-nodes-base.code` (JavaScript)

Since the IF node outputs a single item, this splits `labelsToCreate[]` into individual items — one item per label — so the next node can create each one.

---

### 11. 🏷️ Create Missing Label
**Type:** `n8n-nodes-base.gmail` (label → create operation)

Creates the new Gmail label. Runs once per label in the `labelsToCreate` array.

---

### 12. 🔗 Merge — Restore Email Context
**Type:** `n8n-nodes-base.code` (JavaScript)

After the label creation branch (or bypass), this re-fetches the full email context from the `Check Which Labels Exist` node. This is necessary because the label creation loop splits items and context would otherwise be lost.

---

### 13. 🏷️ Apply Category Label
**Type:** `n8n-nodes-base.gmail` (addLabels operation)

Applies the AI-determined category label to the email using its `messageId`.

---

### 14. ❓ Is Job Rejection?
**Type:** `n8n-nodes-base.if`

Checks if `is_rejection === true` from the Gemini classification. Routes to draft creation (YES) or normal processing path (NO).

---

### 15. ✉️ Create Draft Feedback Reply *(Rejection path only)*
**Type:** `n8n-nodes-base.gmail` (draft → create operation)

Creates a Gmail draft reply using the Gemini-generated content:
- **To:** original sender
- **Subject:** from `draft_reply.subject`
- **Body:** from `draft_reply.body`
- **Thread:** attached to original email thread

---

### 16. 🏷️ Label: Draft-Created *(Rejection path)*
**Type:** `n8n-nodes-base.gmail` (addLabels)

Adds a `Draft-Created` label to the email so you know a draft was generated for it.

---

### 17. 🏷️ Label: Processed (Rejection Path)
**Type:** `n8n-nodes-base.gmail` (addLabels)

Marks the email as `processed` so it won't be picked up again on the next hourly run.

---

### 18. 🏷️ Label: Processed (Normal Path)
**Type:** `n8n-nodes-base.gmail` (addLabels)

Same as above but for non-rejection emails. Marks as `processed` to prevent reprocessing.

---

## 📦 Prerequisites

- **n8n** (self-hosted, v1.x or later recommended) — [Install n8n](https://docs.n8n.io/hosting/)
- **Google Account** with Gmail enabled
- **Google Cloud Project** with:
  - Gmail API enabled
  - Generative Language (Gemini) API enabled
- **Node.js** v18+ (for n8n)
- *(Optional)* **Claude Desktop** for MCP integration

---

## 🔐 Authentication Setup

### 1. Gmail OAuth2 (for Gmail nodes)

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select an existing one
3. Navigate to **APIs & Services → Library**
4. Search for and enable **Gmail API**
5. Go to **APIs & Services → Credentials**
6. Click **Create Credentials → OAuth 2.0 Client ID**
   - Application type: **Web application**
   - Authorized redirect URI: `https://your-n8n-instance.com/rest/oauth2-credential/callback`
7. Copy the **Client ID** and **Client Secret**
8. In n8n, go to **Credentials → Add Credential → Google OAuth2 API**
9. Paste your Client ID and Client Secret
10. Click **Sign in with Google** and authorize access

> ⚠️ Make sure you enable the following Gmail OAuth scopes:
> - `https://www.googleapis.com/auth/gmail.readonly`
> - `https://www.googleapis.com/auth/gmail.labels`
> - `https://www.googleapis.com/auth/gmail.modify`
> - `https://www.googleapis.com/auth/gmail.compose`

---

### 2. Gemini API Key (for HTTP Request node)

1. Go to [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Click **Create API Key**
3. Copy the API key
4. In the workflow, open the **🤖 Gemini: Classify Email** node
5. In the URL field, replace `YOUR_API_KEY` with your actual key:
   ```
   https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=YOUR_API_KEY
   ```

> 💡 Alternatively, store the key as an n8n credential (HTTP Header Auth) for better security.

---

### 3. Update Your Email Filter

In the **🔍 Skip Emails Sent By Me** node, update the filter condition:

```
From does not contain → your-email@gmail.com
```

Replace with your actual Gmail address.

---

## 📥 Installation & Import

### Step 1: Clone this repo
```bash
git clone https://github.com/YOUR_USERNAME/gmail-inbox-agent.git
cd gmail-inbox-agent
```

### Step 2: Import the workflow into n8n
1. Open your n8n instance
2. Click **Workflows → Import from file**
3. Select `workflow.json` from this repo
4. Click **Import**

### Step 3: Configure credentials
- Assign your **Google OAuth2** credential to all Gmail nodes
- Set your **Gemini API key** in the HTTP Request node URL
- Update your email address in the filter node

### Step 4: Activate
Toggle the workflow to **Active** — it will now run every hour automatically.

---

## 🔌 MCP Integration with Claude Desktop

This workflow was built and is actively managed via **Claude Desktop** using n8n's MCP (Model Context Protocol) server. This allows you to interact with your n8n workflows through natural language in Claude.

### Setup Instructions

**1. Enable MCP in n8n**

In your n8n instance settings, enable the MCP server feature and generate an API token under:
```
Settings → API → Create API Token (with MCP scope)
```

**2. Configure Claude Desktop**

Edit your Claude Desktop config file:
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`
- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`

Add the following `mcpServers` block:

```json
{
  "mcpServers": {
    "n8n-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "supergateway",
        "--streamableHttp",
        "http://localhost:5678/mcp-server/http",
        "--header",
        "authorization:Bearer YOUR_N8N_API_TOKEN"
      ]
    }
  }
}
```

Replace `YOUR_N8N_API_TOKEN` with the token generated in step 1.

**3. Start n8n before launching Claude Desktop**

Always ensure your n8n instance is fully running at `http://localhost:5678` before opening Claude Desktop. The MCP connection is established at startup.

**4. Restart Claude Desktop**

Fully quit and reopen Claude Desktop. You should now see n8n listed as a connected tool.

### Using Claude to Run This Workflow

Once connected, you can trigger this workflow directly from Claude Desktop:

```
"Execute my Gmail inbox agent workflow"
"Run the Gemini email classifier"
"List my n8n workflows"
"Search for my job application workflow"
```

Claude will call the n8n MCP tools, execute the workflow, and report the results back to you in chat.

---

## ⚙️ Configuration

| Setting | Location | Default | Description |
|---|---|---|---|
| Email lookback window | `📥 Get Unprocessed Emails` → query | `newer_than:1d` | How far back to fetch emails |
| Your email address | `🔍 Skip Emails Sent By Me` → filter | `your-email@gmail.com` | Emails to exclude |
| Gemini model | `🤖 Gemini: Classify Email` → URL | `gemini-2.5-flash` | Change model if needed |
| Schedule interval | `⏰ Run Every Hour` → rule | Every 1 hour | How often the agent runs |
| Timezone | Workflow settings | `Europe/Berlin` | Adjust to your timezone |
| Draft reply max words | `🔨 Build Gemini Payload` → prompt | 150 words | Max length of AI-generated draft |

---

## 🚀 How to Use

Once activated, the workflow runs fully autonomously every hour. Here's what happens:

1. **Every hour**, the workflow wakes up and checks Gmail
2. **New emails** from the last 24 hours (not yet labeled `processed`) are fetched
3. **Each email** is classified by Gemini AI into a category
4. **Labels are applied** automatically — new labels are created on-the-fly if needed
5. **Job rejections** get a draft feedback request reply created in your Drafts folder
6. **All processed emails** are labeled `processed` to avoid reprocessing

### What you'll see in Gmail

After a few runs, your Gmail will have:
- `Job-Application-Related` label on relevant emails
- `Action-Needed` label on emails requiring your attention
- `General-Purpose` label on everything else
- `Draft-Created` label on rejection emails where a draft was made
- `processed` label on all handled emails
- Draft replies ready to review and send for job rejections

---

## 🛠️ Troubleshooting

| Problem | Likely Cause | Fix |
|---|---|---|
| Workflow shows no emails | All emails already labeled `processed` | Remove the `processed` label from some emails to reprocess |
| Gemini classification fails | Invalid or expired API key | Regenerate key at [AI Studio](https://aistudio.google.com) and update the URL |
| Gmail auth error | OAuth token expired | Re-authorize in n8n Credentials |
| Label not created | Insufficient Gmail scopes | Re-authorize with full scopes listed above |
| Claude Desktop can't find n8n | n8n not running before Claude started | Always start n8n first, then restart Claude Desktop |
| MCP timeout in Claude Desktop | n8n took too long to respond | Check n8n health at `http://localhost:5678` |
| Draft reply in wrong language | Gemini defaulted to English | The prompt instructs same-language replies — check email snippet quality |

---

## 📁 Repository Structure

```
gmail-inbox-agent/
├── README.md          ← You are here
└── workflow.json      ← n8n workflow export (import this into n8n)
```

---

## 📄 License

MIT License — feel free to fork, modify, and share.

---

## 🙏 Acknowledgements

- [n8n](https://n8n.io) — Workflow automation platform
- [Google Gemini](https://deepmind.google/technologies/gemini/) — AI classification engine
- [Anthropic Claude](https://anthropic.com) — Used to build, test, and manage this workflow via MCP
- [supergateway](https://github.com/supermachinehq/supergateway) — MCP bridge for n8n

---

*Built with ❤️ and automated with Claude Desktop + n8n MCP integration*
