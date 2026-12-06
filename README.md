<p align="center"><img src="docs/images/intelligence.gif" alt="Animated flow from email through AI to Notion" width="100%"></p>

<h1 align="center">AI Email Intelligence System</h1>
<p align="center"><strong>Turn inbox noise into structured, actionable context.</strong></p>
<p align="center">An n8n workflow that processes Gmail snippets with a locally hosted language model and saves structured results to Notion.</p>
<p align="center"><a href="#quick-start">Quick start</a> · <a href="#architecture">Architecture</a> · <a href="#limitations">Limitations</a> · <a href="docs/SETUP.md">Setup guide</a></p>

<p align="center"><img src="https://img.shields.io/badge/Automation-n8n-EA4B71?logo=n8n&amp;logoColor=white" alt="n8n"> <img src="https://img.shields.io/badge/Local%20LLM-Ollama%20%2B%20llama3-111111" alt="Ollama and llama3"> <img src="https://img.shields.io/badge/Input-Gmail-D14836?logo=gmail&amp;logoColor=white" alt="Gmail"> <img src="https://img.shields.io/badge/Output-Notion-111111?logo=notion&amp;logoColor=white" alt="Notion"> <img src="https://img.shields.io/badge/License-MIT-4b9b7a" alt="MIT license"></p>

## The idea

An inbox is a stream of unstructured information. This project turns each new email preview into a short summary and a set of fields that can be reviewed in a Notion database. The model runs through Ollama locally; Gmail and Notion remain external services that handle the input and saved results.

| Intake | Interpret | Organize |
| --- | --- | --- |
| Poll Gmail for new messages. | Ask `llama3` for structured JSON and validate key fields. | Create a Notion database page with the result. |

## Architecture

```mermaid
flowchart LR
    A[Gmail trigger<br/>email snippet] --> B[Ollama / llama3<br/>classify and summarize]
    B --> C[Parse JSON]
    C --> D{Required fields<br/>present?}
    D -->|Yes| E[(Notion database)]
    D -->|No| F[Ollama repair pass]
    F --> G[Clean, parse and validate]
    G -->|Valid| E
    G -->|Invalid| H[Not saved]
```

The first validation checks for `summary`, `category`, and `priority`. If those fields are absent, the workflow asks the model to repair its previous output and validates again. Parsing errors can stop execution before the retry path; see [limitations](#limitations).

### Example model output

```json
{
  "important": true,
  "priority": "high",
  "category": "meeting",
  "summary": "Project sync moved to Friday; please confirm attendance.",
  "action_items": ["Confirm attendance", "Share agenda"],
  "meeting_date": "2026-11-20"
}
```

The workflow saves **category, priority, summary and meeting date** to Notion. `important` and `action_items` are requested and parsed but are not currently stored. When no meeting date is returned, the Notion mapping uses the current timestamp.

## Quick start

**Prerequisites:** [n8n](https://n8n.io/), [Ollama](https://ollama.com/) with `llama3`, Gmail OAuth credentials, and a Notion database shared with an internal integration.

1. **Prepare the model:** `ollama pull llama3` and make sure the Ollama server is running.
2. **Run n8n:** start your n8n instance and open its editor. The [setup guide](docs/SETUP.md) includes a Docker example.
3. **Import:** choose [`workflow/ai-email-intelligence-system.json`](workflow/ai-email-intelligence-system.json) using n8n's import-from-file option.
4. **Connect:** add Gmail OAuth and Notion credentials, then select your database in **both** Notion nodes. Create the properties described in the [database guide](docs/NOTION_DATABASE.md).
5. **Check networking:** the Ollama nodes use `http://host.docker.internal:11434/api/chat`. For n8n outside Docker, change both to `http://localhost:11434/api/chat`. Linux Docker users may need the host gateway configuration in the [setup guide](docs/SETUP.md).
6. **Test and activate:** execute the workflow, send a test email, inspect the run and confirm the Notion page. Activate the workflow after a successful test.

The exported workflow excludes credentials. Configure your own connections and never commit secrets.

<details>
<summary><strong>Notion database properties</strong></summary>

| Property | Type |
| --- | --- |
| Name | Title |
| Category | Select |
| Priority | Select |
| Summary | Text |
| Meeting Date | Date |

See [Notion database setup](docs/NOTION_DATABASE.md) for details.
</details>

## Configuration at a glance

| Setting | Default | Where to change it |
| --- | --- | --- |
| Poll interval | Every minute | Gmail Trigger |
| Model | `llama3` | Both Ollama nodes |
| Ollama endpoint | `host.docker.internal:11434/api/chat` | Both Ollama nodes |
| Prediction limit | `1024` tokens | Ollama request options |
| Date timezone | `Asia/Kolkata` | Notion nodes |

## Limitations

- The model receives Gmail's **snippet**, not the full email body. Classification may miss context.
- The repair pass receives the first model response, not the original message. Invalid JSON can throw during parsing before validation can route to repair; a failed second validation is not saved.
- Notion pages use the fixed title `n8n Data`; `important` and `action_items` are not stored. A missing meeting date defaults to the current time.
- The first request uses string interpolation for its JSON body; quotes or line breaks in a snippet can break the request.
- Running inference locally does not make the whole pipeline offline: messages originate in Gmail and processed results are sent to Notion.

## Explore the project

- [Setup guide](docs/SETUP.md) — credentials, Docker networking and a test run
- [Architecture](docs/ARCHITECTURE.md) — node-by-node data flow and hardening ideas
- [Notion database](docs/NOTION_DATABASE.md) — property configuration
- [Troubleshooting](docs/TROUBLESHOOTING.md) — common integration and parsing issues
- [Workflow JSON](workflow/ai-email-intelligence-system.json) · [Contributing](CONTRIBUTING.md) · [MIT license](LICENSE)

<p align="center">Built by <a href="https://github.com/lolsico9t5">Benjamin Franklin A</a> · <a href="https://github.com/lolsico9t5/ai-email-intelligence-n8n/issues">Report an issue</a></p>
