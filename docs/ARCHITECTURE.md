# 🏗️ Architecture

## Design goals

1. **Privacy**: classification happens on a local model.
2. **Structured output**: the LLM returns machine-readable JSON, not prose.
3. **Resilience**: LLMs are probabilistic, so validate before trusting.
4. **Visibility**: results land in a human-friendly Notion board.

## Data flow

```
Gmail ──► Ollama (classify) ──► Parse ──► Validate ──► Notion
                                             │
                                             └─ fail ─► Ollama (repair) ──► Clean ──► Parse ──► Validate ──► Notion
```

## Node-by-node

### 1. Gmail Trigger
- Polls every minute, no filters.
- Emits fields such as `snippet` (a short preview of the message), which the next node uses as the email text.
- 💡 Add filters (label, sender, `is:unread`) to reduce noise.

### 2. 1ST OLLAMA (HTTP Request)
- `POST http://host.docker.internal:11434/api/chat`
- Body: `model: llama3`, a single user message containing the instruction prompt and the email, `stream: false`, `num_predict: 1024`.
- `onError: continueRegularOutput` so a failed call doesn't stop the workflow.

**Prompt contract (summarised):** return ONLY valid JSON with `important`, `priority`, `category`, `summary`, `action_items`, `meeting_date`.

### 3. Parse Data Summarizer (Set)
Two assignments:

```js
parsed  = JSON.parse($json.message.content.match(/\{[\s\S]*\}/)[0])
snippet = $json.message.content
```

The regex grabs everything from the first `{` to the last `}`, a handy trick because LLMs often wrap JSON in extra text. `snippet` keeps the raw model reply for the retry lane.

### 4. Ollama Validation (If)
Passes only if `parsed.summary`, `parsed.category`, and `parsed.priority` all **exist** (AND combinator).

### 5. Create a database page (Notion)
Maps:

| Notion property | Expression |
|-----------------|-----------|
| Category (select) | `{{ $json.parsed.category }}` |
| Summary (text) | `{{ $json.parsed.summary }}` |
| Meeting Date (date) | `{{ $json.parsed.meeting_date ? DateTime.fromISO($json.parsed.meeting_date).toISO() : $now.toISO() }}` |
| Priority (select) | `{{ $json.parsed.priority }}` |

Timezone: `Asia/Kolkata`.

### 6. 2ND OLLAMA (retry lane)
Same prompt and model, but the body is built with an n8n expression (`"..." + $json.snippet`), which safely escapes special characters. Its input is the first model's raw reply, so it works as a **JSON repair** pass.

### 7. Clear 2nd Ollama Output (Set)
Extracts a JSON object into `parsed` and strips Markdown fences from the reply copied into `snippet`. Its output contains those two fields.

### 8. Parse Data Summarizer2 → 9. Ollama Validation1
The second parser still reads `message.content`. The cleanup step supplies `parsed` and `snippet`, so this handoff can stop the retry. If the result reaches the second validation, only its `true` output connects to a Notion write.

### 10. Create a database page1 (Notion)
Identical mapping to node 5.

## Concepts you can learn from this project

| Concept | Where it shows up |
|---------|-------------------|
| Polling vs webhooks | Gmail Trigger |
| Prompt engineering for structured output | Both Ollama nodes |
| Regex JSON extraction | Parse nodes |
| Defensive validation of LLM output | Ollama Validation nodes |
| Retry / fallback patterns | Lane 2 |
| API integration (REST + OAuth) | Ollama, Gmail, Notion |
| Containers & networking | `host.docker.internal` |

## Suggested hardening

- Use Ollama's `"format": "json"` request option to constrain output.
- Replace the Set-node parse with a **Code** node using `try/catch`, so malformed output flows to the retry lane instead of erroring.
- Send the **original email** (plus subject) to the retry call.
- Connect the final `false` output to a "failed" log (Notion row, Slack message, or Error Workflow).
- Pass the full body instead of only the snippet (disable "Simplify" on the trigger and truncate long bodies).
