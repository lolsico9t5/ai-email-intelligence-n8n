# AI Email Intelligence System

This n8n workflow turns a Gmail message preview into a categorized Notion entry. Ollama runs `llama3` locally to propose a summary, priority and category. n8n checks those fields before writing the result to the database.

<picture>
  <source media="(max-width: 600px)" srcset="docs/images/email-to-record-compact.svg">
  <img src="docs/images/email-to-record.svg" width="100%" alt="Example. A Gmail request to confirm a review on 12 March 2027 becomes a Notion meeting entry with medium priority and a short summary.">
</picture>

[Workflow JSON](workflow/ai-email-intelligence-system.json) · [Run it](#run-the-workflow) · [Setup guide](docs/SETUP.md) · [Troubleshooting](docs/TROUBLESHOOTING.md)

## From one email to one record

Suppose Gmail receives **“Can you confirm the 12 Mar 2027 review?”** The trigger polls every minute and passes the message’s **snippet** to Ollama. The following is an illustrative result. Short previews can omit context, and the model’s classification can vary.

| Notion property | Example value | How the workflow fills it |
| --- | --- | --- |
| Name | `n8n Data` | Fixed page title for every record. |
| Category | `meeting` | The prompt requests `meeting`, `support`, `invoice` or `other`. |
| Priority | `medium` | The prompt requests `high`, `medium` or `low`. |
| Summary | Confirm review attendance. | Short summary from the model. |
| Meeting Date | 2027-03-12 | Uses the extracted date, or the processing timestamp when the date is absent. The Notion nodes specify `Asia/Kolkata`. |

The prompt also requests `important` and `action_items`. These stay in the model output. Only the four mapped properties and the title above are written to Notion. Email arrives through Gmail, inference runs on the Ollama host, and the mapped result goes to Notion.

## Inside the workflow

[![n8n canvas showing Gmail, the first Ollama request, parsing, validation, the main Notion write, and the lower retry branch](docs/images/workflow-overview.png)](docs/images/workflow-overview.png)

**Main path.** The Gmail Trigger supplies the snippet. An HTTP Request node posts it to Ollama’s `/api/chat` endpoint. The next node extracts a JSON object from the reply. The validation node checks that `summary`, `category` and `priority` exist, then routes passing items to Notion. It does not check whether the category or priority matches the allowed values in the prompt.

**Repair path.** When a parsed object is missing a required field, a second Ollama call receives the first model reply. The next two nodes expect different data. **Clear 2nd Ollama Output** emits `parsed` and `snippet`, while **Parse Data Summarizer2** still reads `message.content`. That handoff can stop the run before the second validation and Notion write.

<details>
<summary><strong>Other failure cases</strong></summary>

- The first Ollama request interpolates the snippet into a JSON string. Quotes or line breaks in the snippet can make the request invalid.
- An unparseable model reply can stop execution before either validation node sees it. The final validation’s false output has no connected save step.

</details>

## Run the workflow

You need a running n8n instance, Ollama, Gmail OAuth credentials and a Notion integration with access to your target database.

1. Start Ollama and run `ollama pull llama3`. Make sure n8n can reach the host. Both request nodes default to `http://host.docker.internal:11434/api/chat`. If n8n and Ollama run directly on the same machine, set both to `http://localhost:11434/api/chat`.
2. Download the [workflow JSON](workflow/ai-email-intelligence-system.json) and import it into n8n using **Import from File**. The export is inactive and contains a placeholder Notion data source ID.
3. Attach Gmail OAuth to the trigger. Create the [Notion database properties](docs/NOTION_DATABASE.md), share the database with your integration, and select your credential and database in **both** Notion nodes.
4. Start a manual test and send a short message with an explicit meeting date. Inspect the Gmail snippet, the parsed result and the new Notion page. Activate the workflow after confirming the main path works with your accounts.

The [setup guide](docs/SETUP.md) covers Docker networking and account setup. For changes to the workflow, see [contributing](CONTRIBUTING.md) and the [MIT license](LICENSE).

Built by [Benjamin Franklin A](https://github.com/lolsico9t5).
