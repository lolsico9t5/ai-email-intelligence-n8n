# AI Email Intelligence System
<p align="center">
  <img src="docs/images/email-flow.svg" alt="Hand-drawn n8n workflow: Gmail Trigger to local llama3 through Ollama, validation, retry branch, and Notion" width="100%">
</p>
When a customer reports a checkout failure, this workflow turns the Gmail preview into a short summary and a priority that a reviewer can filter in Notion. n8n polls Gmail every minute, sends the snippet to a local `llama3` model through Ollama, and checks three fields before writing the database page.

[Inspect four messages](#message-casebook) · [Replay a classification](#replay-the-support-case) · [Set up the workflow](#run-the-workflow) · [Download the n8n export](https://raw.githubusercontent.com/lolsico9t5/ai-email-intelligence-n8n/main/workflow/ai-email-intelligence-system.json)

<picture>
  <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="docs/images/sample-inbox-still-mobile.webp">
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/sample-inbox-still.webp">
  <source media="(max-width: 600px)" srcset="docs/images/sample-inbox-mobile.svg">
  <img src="docs/images/sample-inbox.svg" width="100%" alt="Four fictional messages and their recorded llama3 classifications. The same messages and complete responses appear in the casebook below.">
</picture>

*Follow the envelope from each sample message to its recorded model output. With reduced motion enabled, the preview stays on the checkout incident.*

## Message casebook

Choose a message to inspect its input, the parsed model response, and what the Notion mapping would do. These samples came from the exported Ollama prompt run locally. Gmail and Notion were outside this test.

<details>
<summary><strong>Checkout incident</strong> · high priority · support</summary>

> Checkout is returning an error for every customer. Please investigate and update support immediately.

The presence check passes. The Notion mapping would write the summary, `support`, `high` and the processing timestamp. The proposed action item stays in the execution data.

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

</details>

<details>
<summary><strong>Release review</strong> · explicit meeting date</summary>

> Please confirm by noon whether you can attend the release review on 2027-03-12.

The date survives as `2027-03-12` in the parsed result and supplies **Meeting Date**. A reviewer could find this row in a meeting view. The model returned an empty action list even though the sender asked for confirmation.

```json
{
  "important": true,
  "priority": "high",
  "category": "meeting",
  "summary": "Please confirm by noon whether you can attend the release review on 2027-03-12.",
  "action_items": [],
  "meeting_date": "2027-03-12"
}
```

</details>

<details>
<summary><strong>Hosting invoice</strong> · payment deadline · empty meeting date</summary>

> Attached is the monthly hosting invoice. Please arrange payment by 2027-03-15.

The model included the payment deadline in its summary and left `meeting_date` empty. The Notion node would use the processing timestamp for **Meeting Date**. The invoice deadline remains in the summary.

```json
{
  "important": true,
  "priority": "high",
  "category": "invoice",
  "summary": "Monthly hosting invoice due by 2027-03-15.",
  "action_items": [],
  "meeting_date": null
}
```

</details>

<details>
<summary><strong>Product newsletter</strong> · unexpected category · passes the check</summary>

> Here is our monthly newsletter with product highlights. No action is required.

The prompt asks for `meeting`, `support`, `invoice` or `other`. The model returned `newsletter`. Because `summary`, `category` and `priority` all exist, this result passes the workflow’s presence check.

```json
{
  "important": false,
  "priority": "low",
  "category": "newsletter",
  "summary": "Here is our monthly newsletter with product highlights. No action is required.",
  "action_items": [],
  "meeting_date": null
}
```

</details>

## Replay the support case

With Ollama running locally and `llama3` installed, run this command from the repository root. The [request file](docs/examples/support-request.json) contains the exported node’s prompt and settings with the fictional checkout snippet already filled in.

```sh
curl -sS http://localhost:11434/api/chat -H "Content-Type: application/json" --data-binary "@docs/examples/support-request.json"
```

In Windows PowerShell, use `curl.exe` for the same command. Read `message.content` in the response and compare it with the **Checkout incident** example. Wording and classifications can vary between runs. This step exercises local inference without Gmail or Notion credentials.

## From model output to a Notion row

The main path creates a page titled **n8n Data**. It maps `category`, `priority`, `summary` and `meeting_date` to Notion. Missing dates default to processing time. The model also returns `important` and `action_items`, which stay in the execution data.

| To find… | Configure the database view |
| --- | --- |
| Urgent customer issues | Filter **Category** to `support` and **Priority** to `high`. Put **Summary** beside the fixed title to distinguish rows. |
| Meeting requests | Filter **Category** to `meeting` and sort by **Meeting Date**. Check the original email if the date matters for scheduling. |
| Inconsistent labels | Group by **Category**. Unexpected groups, such as `newsletter` in the recorded run, stand out. |

<details>
<summary><strong>Explore the n8n canvas and retry behavior</strong></summary>

[![Actual n8n canvas with the main Notion write above and the Ollama retry branch below.](docs/images/workflow-overview.png)](docs/images/workflow-overview.png)

The main branch extracts a JSON object and checks for `summary`, `category` and `priority`. If a parsed result lacks a required field, the retry branch sends the previous model reply back to Ollama. In the current export, **Clear 2nd Ollama Output** emits `parsed` and `snippet`, while **Parse Data Summarizer2** reads `message.content`. That handoff can stop the retry before the second Notion write.

An invalid model reply can also fail during parsing before validation. Quotes or line breaks in a snippet can break the first request’s string-interpolated JSON body. See the [workflow export](workflow/ai-email-intelligence-system.json) and [troubleshooting guide](docs/TROUBLESHOOTING.md).

</details>

## Run the workflow

You need a running n8n instance, Ollama, Gmail OAuth credentials and a Notion integration with access to your target database.

1. Start Ollama and run `ollama pull llama3`. Make sure n8n can reach the host. Both request nodes default to `http://host.docker.internal:11434/api/chat`. If n8n and Ollama run directly on the same machine, set both to `http://localhost:11434/api/chat`.
2. Save the [raw workflow JSON](https://raw.githubusercontent.com/lolsico9t5/ai-email-intelligence-n8n/main/workflow/ai-email-intelligence-system.json) and import it into n8n using **Import from File**. The export is inactive and contains a placeholder Notion data source ID.
3. Attach Gmail OAuth to the trigger. Create the [Notion database properties](docs/NOTION_DATABASE.md), share the database with your integration, and select your credential and database in **both** Notion nodes.
4. Start a manual test with a fresh message, such as the release-review message in the casebook. In the execution view, compare the Gmail `snippet` with `parsed.summary`, `parsed.category` and `parsed.priority`. Confirm that the **n8n Data** page appears in your database, then activate the workflow for new mail.

The [setup guide](docs/SETUP.md) covers Docker networking and account setup. If a row is missing, inspect the last node that ran and use the [troubleshooting guide](docs/TROUBLESHOOTING.md) to check the model connection, parser or Notion mapping. For changes to the workflow, see [contributing](CONTRIBUTING.md) and the [MIT license](LICENSE).

Built by [Benjamin Franklin A](https://github.com/lolsico9t5).
