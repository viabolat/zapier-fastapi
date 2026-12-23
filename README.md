# Zapier Error Dashboard

A small FastAPI service that collects failed Zap runs in one place, adds a plain-language reason to each error, and lets you triage them from a web dashboard.

Zapier's own task history makes you open each Zap to find out what broke. This service gives you one list across all Zaps, with a status you can change and a CSV export.

## How it works

1. In each Zap, add a **Webhooks by Zapier** step on the error path that POSTs to `/api/zapier_payload`:

   ```json
   { "zap_name": "New Lead to CRM", "error_message": "Auth expired - please reconnect" }
   ```

2. The service matches the message against known patterns and stores a short explanation with it:

   | Error contains | Explanation |
   |---|---|
   | `not found` | Resource was renamed or deleted |
   | `missing required field` | Check if field names changed |
   | `auth expired` | Reauthorization needed |
   | `rate limit` | API rate limit reached |
   | `invalid data type` | Check field mappings |

3. Open `/` to see all errors. Mark each one `unresolved`, `resolved` or `dismissed`.

Duplicate entries are rejected with `409`, so a Zap that retries does not flood the list.

## API

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/zapier_payload` | Webhook target for Zapier |
| `POST` | `/api/errors` | Add an error manually (optional custom explanation) |
| `GET` | `/api/logs?status=` | List errors, optionally by status |
| `PATCH` | `/api/logs/{id}` | Change status |
| `DELETE` | `/api/logs` | Clear all errors |
| `GET` | `/api/logs/export?status=` | Download as CSV |

Interactive docs are at `/docs`.

## Run

```bash
pip install -r requirements.txt
uvicorn main:app --reload        # http://localhost:8000
```

The SQLite database (`logs.db`) is created on first start. `render.yaml` deploys the service to [Render](https://render.com) as is.

---

Built by [viabolat](https://www.viabolat.com): automation repair and reliability.
