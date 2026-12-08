# Floo MCP

> Build and run production web apps from OpenCode: hosting, Postgres, sign-in for people and agents, scheduled jobs, and file storage, managed through MCP. Useful when a prototype needs to become a real deployed app instead of a local demo.

## When to reach for it

- Deploying an app your agent just built so other people can use it
- Checking deploy status or production logs without leaving OpenCode
- Setting environment variables and secrets on a deployed app
- Adding Postgres, auth, scheduled jobs, or file storage to an app

## Setup

Floo's MCP server is remote and supports OAuth or an API key sent as a Bearer header.

Add to `opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "floo": {
      "type": "remote",
      "url": "https://api.getfloo.com/mcp",
      "headers": {
        "Authorization": "Bearer {env:FLOO_KEY}"
      }
    }
  }
}
```

Get an API key from your Floo account, then set the env var in your shell:

```bash
export FLOO_KEY=...
```

Restart OpenCode. Verify:

```bash
opencode mcp list                # should show "floo" as connected
```

To use OAuth instead, replace the `headers` block with `"oauth": {}` and run:

```bash
opencode mcp auth floo
```

A browser will open. Sign in to Floo and authorize OpenCode. The credentials are stored locally.

## Example prompts

```text
use floo to create an app for this project and plan a deploy —
show me the plan before deploying anything
```

```text
use floo to list my apps and show the status of the most recent deploy
```

```text
the deployed app is returning 500s. use floo to pull the latest logs
and tell me what is failing
```

```text
use floo to set the STRIPE_SECRET_KEY environment variable on my app
from my shell environment, then redeploy
```

## What it can do

- List organizations and apps, and create new apps
- Plan and run deploys, and list past deploys
- Fetch production logs for an app
- Set environment variables and secrets
- Manage the platform pieces around an app: Postgres, auth, scheduled jobs, and file storage

## What it won't do

- Write your application code (that is still OpenCode's job; Floo runs the result)
- Deploy without a plan you can review first
- Access organizations or apps your Floo account is not a member of

## Gotchas

- **Treat the API key like a password** — it acts as your Floo account. Keep it in an env var, never committed in `opencode.json`.
- **Token budget** — Floo exposes around 40 tools, and every tool description lands in the model's context on every turn. Use the `tools` map to disable tools you don't need.
- **Deploys are production changes** — review the deploy plan before confirming, especially on an app other people already use.

## Resources

- [Floo MCP guide](https://getfloo.com/docs/guides/mcp)
- [Floo](https://getfloo.com/)
