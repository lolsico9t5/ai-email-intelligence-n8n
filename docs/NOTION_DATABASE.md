# 🗄️ Notion Database Setup

## Required properties

| Property name | Type | Notes |
|---------------|------|-------|
| **Name** | Title | Created by default. The workflow currently writes `n8n Data` here. |
| **Category** | Select | Suggested options: `meeting`, `support`, `invoice`, `other` |
| **Priority** | Select | Suggested options: `high`, `medium`, `low` |
| **Summary** | Text | One-line AI summary |
| **Meeting Date** | Date | Meeting date, or the processing time when none is found |

> ⚠️ Property names are **case-sensitive** and must match exactly.

## Share the database with your integration

Database page → `•••` → **Connections** → select your integration. Without this, the Notion node returns *"Could not find database"*.

## Example rows (illustrative)

| Name | Category | Priority | Summary | Meeting Date |
|------|----------|----------|---------|--------------|
| n8n Data | meeting | high | Project review moved to Friday, confirm attendance. | 2026-11-20 |
| n8n Data | invoice | medium | October hosting invoice awaiting payment. | 2026-11-18 |
| n8n Data | other | low | Weekly newsletter, no action required. | 2026-11-18 |

## Handy views to create

- 🔴 **High priority**: filter `Priority = high`
- 📅 **Calendar**: calendar view on `Meeting Date`
- 🗂️ **By category**: board view grouped by `Category`

## 📸 Add your own screenshot

Take a screenshot of your populated database, save it as `docs/images/notion-database.png`, and embed it in the README:

```markdown
![Notion database](docs/images/notion-database.png)
```
