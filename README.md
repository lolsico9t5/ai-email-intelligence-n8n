<p align="center">
  <img src="docs/images/banner.svg" alt="AI Email Intelligence System banner" width="100%">
</p>

<p align="center">
  <img alt="n8n" src="https://img.shields.io/badge/automation-n8n-EA4B71?logo=n8n&logoColor=white">
  <img alt="Ollama" src="https://img.shields.io/badge/LLM-Ollama%20%7C%20llama3-000000?logo=ollama&logoColor=white">
  <img alt="Gmail" src="https://img.shields.io/badge/trigger-Gmail-D14836?logo=gmail&logoColor=white">
  <img alt="Notion" src="https://img.shields.io/badge/storage-Notion-000000?logo=notion&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-22C55E">
  <img alt="Privacy" src="https://img.shields.io/badge/AI-runs%20locally-7C3AED">
</p>

# 📬 AI Email Intelligence System

> An **n8n** workflow that watches your Gmail inbox, uses a **locally hosted LLM (Ollama + llama3)** to read each email, decide how important it is, summarise it, and file the result into a **Notion** database, all without sending your email content to a third-party AI API.

---

## ✨ Features

- 📥 **Automatic intake**: polls Gmail every minute for new mail.
- 🧠 **Local AI classification**: llama3 (via Ollama) returns structured JSON: importance, priority, category, summary, action items, and meeting date.
- 🔒 **Privacy-first**: email text is processed on your own machine.
- 🛡️ **Self-healing validation**: if the model's first answer is incomplete, a second "repair" pass runs automatically before anything is saved.
- 🗂️ **Notion dashboard**: every processed email becomes a database row with category, priority, summary, and date.
- 🔁 **Importable**: one JSON file, credentials excluded.

---

## 🖼️ Workflow Overview

![n8n workflow canvas](docs/images/workflow-overview.png)

*The full workflow on the n8n canvas: Gmail Trigger → Ollama → parse → validate → Notion, with a retry lane underneath.*

---

## 🧩 How It Works

```mermaid
flowchart LR
    A["📧 Gmail Trigger<br/>polls every minute"] --> B["🤖 1ST OLLAMA<br/>llama3 classifies email"]
    B --> C["🧹 Parse Data Summarizer<br/>extract JSON"]
    C --> D{"✅ Ollama Validation<br/>summary, category, priority exist?"}
    D -- true --> N1[("📝 Notion<br/>Create a database page")]
    D -- false --> E["🤖 2ND OLLAMA<br/>retry / repair pass"]
    E --> F["🧹 Clear 2nd Ollama Output<br/>strip code fences"]
    F --> G["🧹 Parse Data Summarizer2"]
    G --> H{"✅ Ollama Validation1"}
    H -- true --> N2[("📝 Notion<br/>Create a database page1")]
    H -- false --> X["⚠️ Not saved"]
```

| # | Node | Type | What it does |
|---|------|------|--------------|
| 1 | **Gmail Trigger** | `gmailTrigger` | Polls the inbox every minute and emits each new email. |
| 2 | **1ST OLLAMA** | `httpRequest` | POSTs the email snippet to Ollama's `/api/chat` with a strict "return ONLY valid JSON" prompt. |
| 3 | **Parse Data Summarizer** | `set` | Pulls the `{ ... }` block out of the model reply and runs `JSON.parse` into a `parsed` object. |
| 4 | **Ollama Validation** | `if` | Checks that `summary`, `category`, and `priority` exist. |
| 5 | **Create a database page** | `notion` | ✅ *true path*: saves the result to Notion. |
| 6 | **2ND OLLAMA** | `httpRequest` | ❌ *false path*: asks the model again to produce clean JSON. |
| 7 | **Clear 2nd Ollama Output** | `set` | Removes ` ```json ` fences, then parses the JSON. |
| 8 | **Parse Data Summarizer2** | `set` | Parses the cleaned output again. |
| 9 | **Ollama Validation1** | `if` | Second validation gate. |
| 10 | **Create a database page1** | `notion` | Saves the repaired result to Notion. |

📖 Deep dive: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)

---

## 🧾 AI Output Contract

The model is prompted to return exactly this shape:

```json
{
  "important": true,
  "priority": "high",
  "category": "meeting",
  "summary": "Project sync moved to Friday, please confirm attendance.",
  "action_items": ["Confirm attendance", "Share agenda"],
  "meeting_date": "2026-11-20"
}
```

| Field | Allowed values | Meaning |
|-------|---------------|---------|
| `important` | `true` / `false` | Does the email need action or a response? |
| `priority` | `high`, `medium`, `low` | Urgency level |
| `category` | `meeting`, `support`, `invoice`, `other` | Email type |
| `summary` | short string | One-line summary |
| `action_items` | array | Tasks (empty array if none) |
| `meeting_date` | `YYYY-MM-DD` or `null` | Meeting date if one is mentioned |

---

## 🗄️ Notion Database Schema

Create a database with these properties (names must match exactly):

| Property | Type |
|----------|------|
| **Name** | Title (default) |
| **Category** | Select |
| **Priority** | Select |
| **Summary** | Text |
| **Meeting Date** | Date |

> If `meeting_date` is `null`, the workflow stores the current timestamp instead.

Details and tips: [`docs/NOTION_DATABASE.md`](docs/NOTION_DATABASE.md)

---

## 🚀 Quick Start

### Prerequisites

- [n8n](https://n8n.io) (self-hosted, e.g. via Docker)
- [Ollama](https://ollama.com) with the `llama3` model
- A Google account (Gmail API OAuth credentials)
- A Notion account + internal integration

### 1. Run Ollama

```bash
ollama pull llama3
ollama serve        # listens on http://localhost:11434
```

### 2. Run n8n

```bash
docker run -it --rm --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

> 🐧 **Linux users:** add `--add-host=host.docker.internal:host-gateway` so the container can reach Ollama on your host.

### 3. Import the workflow

1. Open `http://localhost:5678`
2. **Workflows → Import from file** → choose [`workflow/ai-email-intelligence-system.json`](workflow/ai-email-intelligence-system.json)

### 4. Connect your accounts

- **Gmail Trigger** → create a *Gmail OAuth2* credential
- **Both Notion nodes** → create a *Notion API* credential, then select **your** database

### 5. Test, then activate

Click **Execute workflow**, send yourself an email, check Notion, then toggle the workflow **Active**.

👉 Full step-by-step guide with screenshots checklist: [`docs/SETUP.md`](docs/SETUP.md)

---

## 🔧 Configuration Cheatsheet

| What | Where | Default |
|------|-------|---------|
| Poll frequency | Gmail Trigger → Poll Times | every minute |
| Model | `model` in both Ollama nodes | `llama3` |
| Ollama URL | Ollama nodes | `http://host.docker.internal:11434/api/chat` |
| Max tokens | `options.num_predict` | `1024` |
| Timezone for dates | Notion nodes | `Asia/Kolkata` |

---

## ⚠️ Known Limitations & Roadmap

Being upfront about limitations makes a project more trustworthy and gives contributors a place to start.

**Current limitations**

- The workflow reads Gmail's short **`snippet`** preview, not the full email body.
- The retry lane sends the **first model's raw output** back to the model (not the original email), so it acts as a JSON *repair* step.
- If the model returns **no JSON at all**, the `JSON.parse` expression throws and the run errors out instead of reaching the retry lane.
- If the **second** validation fails, the email is not saved (dead-end branch).
- `important` and `action_items` are parsed but **not yet stored** in Notion.
- Every Notion page gets the fixed title `n8n Data`.
- The first Ollama node builds JSON by string interpolation, which can break on emails containing quotes or line breaks (the second node uses the safer expression style).

**Roadmap ideas**

- [ ] Use Ollama's native `"format": "json"` option to force valid JSON
- [ ] Use the email **subject** as the Notion title
- [ ] Add `Important` (checkbox) and `Action Items` (text) columns
- [ ] Wrap parsing in a `Code` node with `try/catch` to route failures to the retry lane
- [ ] Add a fallback "failed" Notion row or an Error Workflow
- [ ] Send high-priority items to Slack/Telegram
- [ ] Create Google Calendar events from `meeting_date`
- [ ] De-duplicate by Gmail message ID

---

## 📁 Project Structure

```
ai-email-intelligence-n8n/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── .gitignore
├── workflow/
│   └── ai-email-intelligence-system.json   # importable n8n workflow (no credentials)
└── docs/
    ├── SETUP.md
    ├── ARCHITECTURE.md
    ├── NOTION_DATABASE.md
    ├── TROUBLESHOOTING.md
    └── images/
        ├── banner.svg
        └── workflow-overview.png
```

---

## 🆘 Troubleshooting

Common issues (Ollama unreachable, JSON parse errors, Notion permissions, Gmail OAuth expiry) are covered in [`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md).

## 🤝 Contributing

PRs and ideas are welcome! See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## 📄 License

Released under the [MIT License](LICENSE).

## 👤 Author

**Benjamin Franklin A**, [GitHub](https://github.com/YOUR_GITHUB_USERNAME)

---

<p align="center">⭐ If this helped you, consider starring the repo!</p>
