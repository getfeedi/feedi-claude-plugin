---
description: Fetch recent Feedi feedback (optionally filtered by app, project, tag, or status).
---

Use the `feedi-api` skill to fetch feedback from the Feedi REST API.

Read the secret key from the `FEEDI_API_KEY` environment variable and never print it.

Arguments (optional, free-form): $ARGUMENTS — may name an app, project, tag, or a
status like "archived". Map them to the matching `/v1/feedback` query params
(`app`, `project`, `tag`, `status`); discover ids via `/v1/apps`, `/v1/projects`,
or `/v1/tags` first when the user names something by label rather than id.

Default to the most recent `new` feedback (`?status=new&limit=25`) when no
arguments are given. Summarize the results: count, recurring themes, and any
notable reporter messages. Paginate with `next_cursor` only if the user asks for
more than the first page.
