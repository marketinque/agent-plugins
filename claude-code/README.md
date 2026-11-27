# marketinque for Claude Code

Your marketing, run by your agent. marketinque gives Claude Code:

- a 498-step SaaS launch plan;
- an index of 958 places that give a startup a backlink;
- a daily run sheet for your product's stage.

Every post, email and message it drafts waits in your queue for your yes.

## Install

```
/plugin marketplace add marketinque/agent-plugins
/plugin install marketinque@marketinque
```

It works at once on the free tier: the plan, the directory index and the marketing library, read-only.

## Connect your project (optional)

A project adds your queue, your numbers, the summary email and the daily run.

1. Make a key at https://marketinque.com/connect. It starts with `mq_`.
2. Paste it when the plugin asks on install, or later under `/plugin` → marketinque → configure.

Claude Code keeps the key in your system's secure credential store and sends it as `Authorization: Bearer mq_…`. Leave it empty and the server answers as the free tier.

## Use

| Say or type | What happens |
|---|---|
| "Do my marketing" or `/marketinque:do-my-marketing` | Today's run sheet, worked in order |
| `/marketinque:whats-next` | The three steps that matter most now |
| `/marketinque:get-backlinks https://your.product` | The next ten directories, one form at a time, stopping before each final submit |
| `/marketinque:automate 08:40` | A daily unattended run: permissions, a scheduled task, one test run |

The server's own prompts are there too, as `/mcp__marketinque__<name>`: `do-my-marketing`, `get-backlinks`, `launch-plan`, `ideas`, `review` and more.

## Data it handles

- **marketinque's server** (https://marketinque.com/mcp) stores your project's plan progress, drafts, waitlist signups and the people you choose to contact (names, roles, emails, profile links). It keeps them until you delete the project. Details: https://marketinque.com/privacy.
- **Other services:** the `get-backlinks` skill fills directory submission forms on third-party sites in your browser, with your product's kit (name, URL, descriptions) and the email you choose. It stops before each final submit, which is yours. Nothing else leaves for a service other than marketinque.

## What it never does

- Create an account, type a password, solve a CAPTCHA, or press a final submit on someone else's site.
- Send, post or publish anything you have not approved.
- Change your permission rules.

## Links

- Privacy: https://marketinque.com/privacy
- Terms: https://marketinque.com/terms
- What the tools do: https://marketinque.com/mcp-for-marketing
