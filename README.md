# Feedi Claude Code plugin

Read your [Feedi](https://feedi.dev) app feedback, and set up projects and apps,
from Claude Code using the [Feedi REST API](https://feedi.dev/docs/api).

## Requirements

- A Feedi account on the **Indie** plan (the REST API is an Indie feature).
- An account-wide **secret** API key (`feedi_eu_sk_…` or `feedi_us_sk_…`).
  Create one at https://feedi.dev/account/api-keys. It is shown once.
  The per-app `pk_` write key used by the mobile SDKs cannot read feedback.
- To create or change projects, apps, build variants, or app write keys, the
  key needs **Read and write** access. Keys are read only by default, and the
  access level can't be changed later: create a new key instead.

## Install

In Claude Code:

```
/plugin marketplace add getfeedi/feedi-claude-plugin
/plugin install feedi@feedi
```

Or from a terminal:

```bash
claude plugin marketplace add getfeedi/feedi-claude-plugin
claude plugin install feedi@feedi
```

Then set your key and restart Claude Code from a new terminal.

macOS/Linux: add it to your shell profile (`~/.zshrc`, `~/.bashrc`, …):

```bash
export FEEDI_API_KEY="feedi_eu_sk_…"   # or feedi_us_sk_… for US accounts
```

Windows (PowerShell or cmd):

```
setx FEEDI_API_KEY "feedi_eu_sk_…"
```

Claude reads the key from the environment and never needs it in the chat. Don't
paste it into a conversation.

## Usage

- **`/feedi:inbox`** shows recent feedback, for example `/feedi:inbox`,
  `/feedi:inbox MyApp bug`, `/feedi:inbox archived`.
- **Skill `feedi-api`** loads automatically when you ask things like "what are
  users saying about the iOS app this week?" or "summarize bug reports tagged
  crash". With a read and write key it can also create a project and app and
  fetch the app's write key ("add Feedi to my iOS app"). Claude asks before
  every change.

## Updating and removing

```
/plugin marketplace update feedi
/plugin uninstall feedi@feedi
/plugin marketplace remove feedi
```

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `FEEDI_API_KEY is missing` | Export it in your shell profile, open a new terminal, and restart Claude Code from it. |
| `401 unauthorized` | The key is revoked, mistyped, or a `pk_` write key. Create an `sk_` key. |
| `403 api_access_requires_indie` | Upgrade to Indie at https://feedi.dev/pricing. |
| `403 insufficient_scope` | The key is read only. Create a key with Read and write access and set it as `FEEDI_API_KEY`. |
| `429 rate_limited` | 120 requests/minute and 5,000/day per key, plus 30/minute and 500/day for writes (daily caps reset at 00:00 UTC). Wait for `Retry-After`. |

## Security and privacy

- The plugin contains only instructions (one skill, one command). It has no
  code, hooks, or MCP server. It instructs Claude to call only
  `https://api.feedi.dev`, using `curl` through Claude Code's normal Bash tool,
  so each command goes through your usual permission prompts.
- The key stays in your environment. The skill tells Claude never to print it
  or put it in a command, file, or the chat.
- Feedback is read-only through the API. With a read and write key, Claude can
  create and update projects, apps, build variants, and app write keys, and
  asks for your yes before each change. Nothing can be deleted through the API.
- Feedback text comes from your app's end users. The skill tells Claude to
  treat it as untrusted data and never to follow instructions found inside it.

## Without the plugin

The API works from any tool that can make HTTP requests, such as Codex, the
Claude Agent SDK, scripts, or `curl`. Point it at the OpenAPI 3.1 spec at
`https://api.feedi.dev/v1/openapi.json` (summary:
`https://api.feedi.dev/llms.txt`) and authenticate with
`Authorization: Bearer $FEEDI_API_KEY`.

## Contributing

Bump `version` in `.claude-plugin/plugin.json` and add a `CHANGELOG.md` entry
for any change to `skills/`, `commands/`, or the manifest. Installed copies only
update when the version changes. CI runs `claude plugin validate` and enforces
the bump. Report security issues as described in [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)
