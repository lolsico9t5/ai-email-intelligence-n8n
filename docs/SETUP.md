# 🛠️ Setup Guide

A complete walkthrough from zero to a working AI-powered inbox.

## ✅ Checklist

- [ ] Ollama installed and `llama3` pulled
- [ ] n8n running
- [ ] Notion database created and shared with an integration
- [ ] Gmail OAuth credential created
- [ ] Workflow imported, credentials attached, database selected
- [ ] Test run succeeded
- [ ] Workflow activated

---

## 1. Install Ollama and the model

Download Ollama from <https://ollama.com>, then:

```bash
ollama pull llama3
ollama run llama3 "Say hello"     # quick sanity test
```

Ollama's API listens on `http://localhost:11434`. Verify:

```bash
curl http://localhost:11434/api/tags
```

## 2. Run n8n

### Docker (recommended)

```bash
docker run -it --rm --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

Open <http://localhost:5678> and create your owner account.

### Why `host.docker.internal`?

Inside a container, `localhost` means *the container itself*. The workflow therefore calls
`http://host.docker.internal:11434`, a special hostname that points at your host machine where Ollama runs.

| OS | Works out of the box? |
|----|----------------------|
| Windows (Docker Desktop) | ✅ |
| macOS (Docker Desktop) | ✅ |
| Linux | ❌ add `--add-host=host.docker.internal:host-gateway` to `docker run` |

If n8n is **not** in Docker (e.g. `npx n8n`), change the URL in both Ollama nodes to `http://localhost:11434/api/chat`.

## 3. Create the Notion database

1. In Notion, create a new **database** (table view).
2. Add the properties listed in [`NOTION_DATABASE.md`](NOTION_DATABASE.md).
3. Go to <https://www.notion.so/profile/integrations> → **New integration** (internal) → copy the **secret**.
4. Open your database → `•••` menu → **Connections** → add your integration.
   *(Skipping this step is the #1 cause of "database not found" errors.)*

## 4. Create the Gmail OAuth credential

1. Open [Google Cloud Console](https://console.cloud.google.com) → create a project.
2. **APIs & Services → Library** → enable **Gmail API**.
3. **OAuth consent screen** → configure, and add your Gmail as a test user.
4. **Credentials → Create credentials → OAuth client ID** → *Web application*.
5. Add this **Authorized redirect URI**:
   `http://localhost:5678/rest/oauth2-credential/callback`
6. Copy the **Client ID** and **Client Secret** into a new *Gmail OAuth2 API* credential in n8n and click **Sign in with Google**.

> ⏳ Apps left in "Testing" mode have refresh tokens that expire after about 7 days. If the trigger suddenly stops, re-authorise the credential.

## 5. Import the workflow

1. n8n → **Workflows → ⋯ → Import from file**
2. Select `workflow/ai-email-intelligence-system.json`
3. The credentials are intentionally blank. Open each node showing a warning and attach yours.

## 6. Point the Notion nodes at your database

Open **Create a database page** and **Create a database page1**:

- Credential → your Notion account
- **Data Source / Database** → choose your database from the list (or paste its ID)

## 7. Test

1. Click **Execute workflow** (the Gmail Trigger waits for mail).
2. Send yourself an email such as:
   *"Hi, can we meet on 2026-11-25 to review the project proposal? Please confirm by Friday."*
3. Within a minute the trigger fires. Inspect each node's output to watch the data flow.
4. Confirm a new row appears in Notion.

## 8. Activate

Choose **Publish** in the editor. Older n8n versions use the **Active** toggle. The Gmail trigger now checks for new mail every minute.

## 🔐 Security notes

- Never commit exported workflows that still contain credential IDs or secrets (this repo's JSON is sanitised).
- Keep n8n and Ollama bound to localhost unless you secure them properly.
