# Feedi Claude Code plugin

Read your [Feedi](https://feedi.dev) feedback from Claude Code (and any tool that
can run `curl`) via the read-only Feedi REST API.

## Install

```
/plugin marketplace add getfeedi/feedi-claude-plugin
/plugin install feedi-api@feedi
```

Then export an API key (create one at https://feedi.dev/account/api-keys — Indie plan):

```bash
export FEEDI_API_KEY="feedi_eu_sk_…"
```

## What you get

- **Skill `feedi-api`** — teaches Claude how to query the API (auth, endpoints,
  pagination). Triggers when you ask about your app feedback, bug reports, or
  feature requests.
- **Command `/feedback`** — fetch recent feedback, optionally filtered by app,
  project, tag, or status.

## API

The API is documented by an OpenAPI 3.1 spec served at
`https://api.feedi.dev/v1/openapi.json` and summarized at
`https://api.feedi.dev/llms.txt`. It is read-only.

| Endpoint | Description |
| --- | --- |
| `GET /v1/feedback` | List feedback (filters: `status`, `app`, `project`, `tag`, `limit`, `cursor`) |
| `GET /v1/feedback/{id}` | One feedback item with metadata + delivery status |
| `GET /v1/projects` | List projects |
| `GET /v1/apps` | List apps (optional `project`) |
| `GET /v1/tags` | Distinct tags with counts |

Authenticate with `Authorization: Bearer $FEEDI_API_KEY`.

## Other tools

The same API works anywhere — Codex, the Claude Agent SDK, scripts, or plain
`curl`. Point them at the OpenAPI spec above. A remote MCP server may be added
later; this plugin is the lightweight, cross-tool path today.
