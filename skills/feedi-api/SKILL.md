---
name: feedi-api
description: Read feedback from Feedi via its read-only REST API. Use when the user asks about app feedback, bug reports, feature requests, reporter messages, or feedback delivery status stored in Feedi (getfeedi/feedi.dev).
---

# Feedi API

Read-only access to a user's Feedi feedback over HTTPS. Requires an Indie-plan
account-wide secret key.

## Authentication

The key looks like `feedi_eu_sk_…` (or `feedi_us_sk_…`). Read it from the
`FEEDI_API_KEY` environment variable — never hard-code or echo it.

```bash
curl -s -H "Authorization: Bearer $FEEDI_API_KEY" https://api.feedi.dev/v1/feedback
```

If `FEEDI_API_KEY` is unset, ask the user to create a key at
https://feedi.dev/account/api-keys and export it. Do not print the key back.

Base URL: `https://api.feedi.dev`. Authoritative schema (fetch when you need
exact shapes): `https://api.feedi.dev/v1/openapi.json`.

## Endpoints

- `GET /v1/feedback?status=&app=&project=&tag=&limit=&cursor=` — list feedback,
  newest first. `status` is `new` (default) or `archived`. Paginate by passing
  the previous response's `next_cursor` as `cursor`. Max `limit` is 100.
- `GET /v1/feedback/{id}` — one item with `metadata` (built-in + custom) and
  `delivery` channel statuses.
- `GET /v1/projects` — list projects.
- `GET /v1/apps?project=` — list apps (optionally scoped to a project).
- `GET /v1/tags?app=&project=` — distinct tags with counts.

Filter ids: use `/v1/projects`, `/v1/apps`, and `/v1/tags` to discover the
`app`, `project`, and `tag` values to filter feedback by.

## Common tasks

Recent new feedback:

```bash
curl -s -H "Authorization: Bearer $FEEDI_API_KEY" \
  "https://api.feedi.dev/v1/feedback?status=new&limit=25"
```

Feedback for one app, then walk all pages:

```bash
curl -s -H "Authorization: Bearer $FEEDI_API_KEY" \
  "https://api.feedi.dev/v1/feedback?app=<APP_UUID>&cursor=<NEXT_CURSOR>"
```

One item in detail (includes delivery status + metadata):

```bash
curl -s -H "Authorization: Bearer $FEEDI_API_KEY" \
  "https://api.feedi.dev/v1/feedback/<ID>"
```

## Notes

- The API is read-only. There are no write/triage endpoints.
- Responses are JSON: lists return `{ "data": [...], "next_cursor": ... }`;
  single items return `{ "data": {...} }`; errors return `{ "error": "…" }`.
- Rate limits apply per key; responses carry `X-RateLimit-*` headers and a `429`
  with `Retry-After` when exceeded. Back off and retry after the reset.
- `401` means a missing/invalid key; `403 api_access_requires_indie` means the
  account is not on the Indie plan.
