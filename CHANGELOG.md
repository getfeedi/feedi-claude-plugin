# Changelog

Installed copies of the plugin update only when `version` in
`.claude-plugin/plugin.json` changes. Bump it (semver) and add an entry here for
every change to `skills/`, `commands/`, or the manifest. CI enforces the bump.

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
