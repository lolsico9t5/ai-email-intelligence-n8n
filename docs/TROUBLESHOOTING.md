# 🩺 Troubleshooting

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| `ECONNREFUSED` / `ENOTFOUND host.docker.internal` | Ollama not running, or Linux Docker | Run `ollama serve`; on Linux add `--add-host=host.docker.internal:host-gateway` |
| `model "llama3" not found` | Model not pulled | `ollama pull llama3` |
| `Cannot read properties of null (reading '0')` in a Parse node | Model reply contained no `{...}` block | Re-run; use Ollama `"format": "json"`; lower temperature; try a stronger model |
| `Unexpected token` in JSON.parse | Model returned malformed JSON (trailing commas, comments) | Add `"format": "json"`; use a Code node with `try/catch` |
| First Ollama node fails with *Invalid JSON in body* | Email text contains quotes/newlines (string interpolation) | Build the body with an expression like in 2ND OLLAMA |
| Notion: *Could not find database* | Database not shared with the integration | Database → Connections → add integration |
| Notion: property doesn't exist / wrong type | Name or type mismatch | Match the schema in `NOTION_DATABASE.md` exactly |
| Gmail Trigger stops after about a week | OAuth app in *Testing* mode, token expired | Re-authorise the credential, or publish the OAuth app |
| Nothing happens | Workflow inactive, or no new mail | Toggle **Active**; send a fresh email |
| Very slow responses | llama3 running on CPU | Use a GPU, a smaller model, or reduce `num_predict` |
| Some emails never reach Notion | Both validations failed, or parse errored | Inspect the execution log; apply hardening tips in `ARCHITECTURE.md` |

## Debugging tips

- Open **Executions** in n8n and inspect each node's input/output.
- Pin a sample email in the Gmail Trigger to iterate quickly without waiting for new mail.
- Test your prompt directly:

```bash
curl http://localhost:11434/api/chat -d '{
  "model": "llama3",
  "stream": false,
  "messages": [{"role":"user","content":"Return ONLY valid JSON: {\"ok\": true}"}]
}'
```
