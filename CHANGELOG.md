# Changelog

Installed copies of the plugin update only when `version` in
`.claude-plugin/plugin.json` changes. Bump it (semver) and add an entry here for
every change to `skills/`, `commands/`, or the manifest. CI enforces the bump.

## 0.3.0 — 2026-12-09

- Write access: with a `read_write` API key, the skill can create and rename
  projects, create and update apps, add and update build variants, and view or
  rotate an app's `pk_` write key. New reads: `GET /v1/projects/{id}` (with
  `apps`) and `GET /v1/apps/{id}`. Variants now include `id` and `deliver`.
- Agent rules: confirm before every write, warn that rotating a key or changing
  `app_identifier` stops shipped builds from sending feedback, treat the
  returned `pk_` key as a credential, and list projects before retrying a
  failed project create.
- New errors (`invalid_body`, `insufficient_scope`,
  `project_plan_limit_reached`, `duplicate_platform`, `variant_conflict`,
  `variant_limit_reached`, `write_key_not_viewable`,
  `write_key_storage_unavailable`) and write rate limits (30/minute,
  500/day).

## 0.2.0 — 2026-12-08

- Read API contract: feedback gains `environment`; app gains
  `identifier_variants`; delivery `status` can be `skipped`.

## 0.1.0 — 2026-12-08

First public release.

- `feedi-api` skill: read feedback, projects, apps, and tags from the Feedi REST
  API (`https://api.feedi.dev/v1`), with key-handling, quoting, rate-limit, and
  untrusted-content rules.
- `/feedi:inbox` command: recent feedback, filtered by app, project, tag, or
  status.
