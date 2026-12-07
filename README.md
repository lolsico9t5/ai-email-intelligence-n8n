# AI Email Intelligence System

n8n checks Gmail every minute, classifies each message preview with Llama 3 on your Ollama host, and adds a row to Notion. Filter by category and priority to find the customer waiting for a reply or the meeting that needs a decision.

**[Try one email locally](#replay-the-support-case)** · **[Connect your inbox](#run-the-workflow)** · [Inspect four examples](#message-casebook)

<picture>
  <source media="(max-width: 600px)" srcset="docs/images/checkout-mobile.svg">
  <img src="docs/images/banner.svg" width="100%" alt="A sample Gmail preview says checkout is returning an error for every customer. The recorded classification yields a Notion mapping with priority high, category support and the summary Error on checkout for every customer.">
</picture>

The checkout example uses a fictional email and a recorded local model reply. The Notion card shows how the export maps that reply. Every page is titled **n8n Data**. Put **Summary** beside the title so you can tell rows apart.

## Replay the support case

Try the classification with Ollama alone. Start Ollama, then run these commands from the repository root. The request file includes the exact prompt, settings and checkout snippet used by the workflow.

```sh
ollama pull llama3
curl --fail --silent --show-error http://localhost:11434/api/chat -H "Content-Type: application/json" --data-binary "@docs/examples/support-request.json"
```

In Windows PowerShell, use `curl.exe` for the second command. Open `message.content` in the response and look for `category`, `priority` and `summary`. In two local runs, both replies said `support` and `high`. One proposed an investigation task and the other returned an empty list. Read the sender’s request before deciding what to do. [Inspect the replay input](docs/examples/support-request.json).

## Run the workflow

1. **Prepare the services.** Run n8n and Ollama, pull `llama3`, and create a Notion database with **Name**, **Category**, **Priority**, **Summary** and **Meeting Date**. [Database property types and permissions](docs/NOTION_DATABASE.md).
2. **Import the workflow.** Open the [workflow JSON](workflow/ai-email-intelligence-system.json), download the raw file, then choose **Import from File** in n8n. The export starts inactive.
3. **Connect the nodes.** Attach Gmail OAuth to **Gmail Trigger**. Both Ollama nodes use `http://host.docker.internal:11434/api/chat` for Docker Desktop. For n8n and Ollama running directly on the same host, use `http://localhost:11434/api/chat`. In **both** Notion nodes, select your credential and replace the placeholder data source with your shared database. [Full setup and Linux Docker instructions](docs/SETUP.md).
4. **Verify a row.** Start a manual test and send a fresh message with an explicit meeting date. Compare the Gmail `snippet` and parsed response in the execution view with the new **n8n Data** page. Once they match, choose **Publish** to process incoming mail. Older n8n versions use an **Active** toggle.

## Message casebook

Open a message to see the original snippet, the recorded fields and what a reviewer can do with them. These four examples exercised Ollama locally. The Notion outcomes follow the export’s field mappings.

<details>
<summary><strong>Checkout incident</strong> · high priority · support</summary>

> Checkout is returning an error for every customer. Please investigate and update support immediately.

A support lead can find this row by filtering **Category** to `support` and **Priority** to `high`. The suggested task stays in the execution data.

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
<summary><strong>Release review</strong> · meeting on 12 March 2027</summary>

> Please confirm by noon whether you can attend the release review on 2027-03-12.

The explicit date fills **Meeting Date**. The sender asks for confirmation, but the recorded action list is empty. Check the original email before scheduling.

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
<summary><strong>Hosting invoice</strong> · a payment deadline in the summary</summary>

> Attached is the monthly hosting invoice. Please arrange payment by 2027-03-15.

The payment deadline survives in **Summary**. Because `meeting_date` is null, **Meeting Date** would show the processing time. Filter calendars to `Category = meeting` to keep invoices out.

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
<summary><strong>Product newsletter</strong> · an unexpected category passes validation</summary>

> Here is our monthly newsletter with product highlights. No action is required.

The prompt offers `meeting`, `support`, `invoice` and `other`. Llama 3 returned `newsletter`. All three required fields exist, so this result passes. Grouping by **Category** makes unexpected labels easy to spot.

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

<details>
<summary>Watch the four classifications side by side with their messages</summary>

<picture>
  <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="docs/images/sample-inbox-still-mobile.webp">
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/sample-inbox-still.webp">
  <source media="(max-width: 600px)" srcset="docs/images/sample-inbox-mobile.svg">
  <img src="docs/images/sample-inbox.svg" width="100%" alt="The four casebook messages cycle through their recorded summaries, priorities, categories and meeting dates.">
</picture>

</details>

## From model output to a Notion row

| What you see | How to interpret it |
| --- | --- |
| **Category** and **Priority** | Model-generated labels. The gate checks that they exist alongside a summary. Unexpected labels can pass. |
| **Summary** | A short description based on the Gmail preview. Open the original email for the full conversation or an attachment. |
| **Meeting Date** | The extracted meeting date when supplied. A null date becomes the processing timestamp, so a populated cell alone does not establish a meeting. |
| `important` and `action_items` | Available in the n8n execution. The Notion nodes omit these fields. |

## If a row is missing

Open the n8n execution and find the last node that ran. If the first Ollama request failed, check its host and whether quotes or line breaks in the snippet broke the request body. If the first parser failed, inspect the raw reply for malformed JSON.

An incomplete parsed result takes the lower retry path. Its cleanup node emits `parsed` and `snippet`, while the next parser expects `message.content`. That handoff can stop the retry before it writes to Notion. If a Notion node ran and failed, check the data source, integration access and property types. [Troubleshooting by symptom](docs/TROUBLESHOOTING.md) · [Node-by-node architecture](docs/ARCHITECTURE.md).

[![n8n canvas showing the Gmail trigger, local classification, main Notion write and lower retry path.](docs/images/workflow-overview.png)](docs/images/workflow-overview.png)

Built by [Benjamin Franklin A](https://github.com/lolsico9t5). [Contributing](CONTRIBUTING.md) · [MIT license](LICENSE).
