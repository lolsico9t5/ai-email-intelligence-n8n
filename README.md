# AI Email Intelligence System

An n8n workflow for turning Gmail previews into a Notion triage table. Every minute, the Gmail trigger looks for new mail. Ollama runs `llama3` locally to classify each snippet, and n8n maps the parsed result to a database page. A reviewer can filter for urgent support requests or group upcoming meetings by date.

[Download the workflow JSON](https://raw.githubusercontent.com/lolsico9t5/ai-email-intelligence-n8n/main/workflow/ai-email-intelligence-system.json) · [Run the workflow](#run-the-workflow) · [Inspect sample results](#what-the-model-returned) · [Full n8n canvas](docs/images/workflow-overview.png)

<picture>
  <source media="(max-width: 600px)" srcset="docs/images/workflow-and-result-mobile.svg">
  <img src="docs/images/workflow-and-result.svg" width="100%" alt="The n8n workflow canvas and a local model result. A fictional report of checkout errors was classified as high-priority support.">
</picture>

*The canvas is the repository’s n8n screenshot. The result below it comes from a separate local Ollama run using the exported prompt.*

## What the model returned

These four fictional snippets were sent directly to the local `llama3` model using the workflow’s first Ollama request. Each reply parsed as JSON and contained the three strings checked by the main validation node. Gmail and Notion were outside this test. Outputs can vary between runs.

| Test message | Returned category | Priority | Model’s meeting date |
| --- | --- | --- | --- |
| Please confirm by noon whether you can attend the release review on 2027-03-12. | `meeting` | `high` | `2027-03-12` |
| Checkout is returning an error for every customer. Please investigate and update support immediately. | `support` | `high` | `null` |
| Attached is the monthly hosting invoice. Please arrange payment by 2027-03-15. | `invoice` | `high` | `null` |
| Here is our monthly newsletter with product highlights. No action is required. | `newsletter` | `low` | `null` |

Two details matter when reviewing the table. The invoice contained a payment deadline, and the model returned `null` for the meeting date. The newsletter returned `newsletter`, even though the prompt asks for `meeting`, `support`, `invoice` or `other`. The validation node only checks that the required fields exist, so that unexpected category passes this check.

<details>
<summary><strong>Inspect the parsed support response</strong></summary>

```json
{
  "important": true,
  "priority": "high",
  "category": "support",
  "summary": "Error on checkout for every customer",
  "action_items": [
    {
      "task": "Investigate and update support immediately"
    }
  ],
  "meeting_date": null
}
```

The model proposed an action item. The current workflow keeps `important` and `action_items` in the execution data and maps the summary, category, priority and date to Notion.

</details>

## Use the Notion table

The main path creates a page titled **n8n Data**. Put **Summary** next to **Name** so records with the same title are easy to distinguish. For the support sample above, the mapped values are **support**, **high** and **Error on checkout for every customer**. Its empty model date would cause the Notion node to write the processing timestamp.

| Task | How to set up the view |
| --- | --- |
| Review urgent support requests | Filter **Priority** to `high` and **Category** to `support`. Read **Summary** to decide which original message to open in Gmail. |
| Review meeting requests | Filter **Category** to `meeting`, then sort by **Meeting Date**. Check the original email before scheduling. A missing model date defaults to processing time, so a populated date alone does not establish a meeting. |
| Spot inconsistent labels | Group by **Category**. Review unexpected groups such as `newsletter` against the original message. |

## Inside the workflow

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
2. Save the [raw workflow JSON](https://raw.githubusercontent.com/lolsico9t5/ai-email-intelligence-n8n/main/workflow/ai-email-intelligence-system.json) and import it into n8n using **Import from File**. The export is inactive and contains a placeholder Notion data source ID.
3. Attach Gmail OAuth to the trigger. Create the [Notion database properties](docs/NOTION_DATABASE.md), share the database with your integration, and select your credential and database in **both** Notion nodes.
4. Start a manual test with a fresh message, such as the release-review request above. In the execution view, compare the Gmail `snippet` with `parsed.summary`, `parsed.category` and `parsed.priority`. Confirm that the **n8n Data** page appears in your database, then activate the workflow for new mail.

The [setup guide](docs/SETUP.md) covers Docker networking and account setup. If a row is missing, inspect the last node that ran and use the [troubleshooting guide](docs/TROUBLESHOOTING.md) to check the model connection, parser or Notion mapping. For changes to the workflow, see [contributing](CONTRIBUTING.md) and the [MIT license](LICENSE).

Built by [Benjamin Franklin A](https://github.com/lolsico9t5).
