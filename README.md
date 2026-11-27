# marketinque for your AI agent

Your marketing, run by your agent. marketinque is a marketing MCP server. It gives your agent:

- a 498-step SaaS launch plan;
- an index of 958 places that give a startup a backlink;
- a daily run sheet for your product's stage.

Every post, email and message it drafts waits in your queue for your yes.

This one repository is the plugin for four tools. Each reads its own manifest:

| Tool | Manifest | Install |
|---|---|---|
| Claude Code | `claude-code/` (marketplace at `.claude-plugin/marketplace.json`) | `/plugin marketplace add marketinque/agent-plugins`, then `/plugin install marketinque@marketinque` |
| Gemini CLI | `gemini-extension.json`, `GEMINI.md` | `gemini extensions install https://github.com/marketinque/agent-plugins` |
| Antigravity CLI | `.antigravity-plugin/plugin.json`, `mcp_config.json` | `agy plugin install https://github.com/marketinque/agent-plugins` |
| Cursor | `.cursor-plugin/plugin.json`, `mcp.json` | Cursor Marketplace, or add the server by hand (https://marketinque.com/connect) |

The skills in `skills/` (`do-my-marketing`, `get-backlinks`) are shared by every tool that reads skills.

## Your key (optional)

Without a key, the server is the free tier: the plan, the directory index and the marketing library, read-only.

A project key adds your queue, your numbers, the summary email and the daily run. Make one at https://marketinque.com/connect; it starts with `mq_`. Each tool asks for it its own way:

- **Claude Code:** a prompt on install, kept in your system's credential store.
- **Gemini CLI:** a sensitive setting (`MARKETINQUE_TOKEN`), kept in your keychain.
- **Antigravity:** a setup dialog. The plugin stays off until you fill it in.
- **Cursor:** the plugin variable `MARKETINQUE_TOKEN`.

It is sent as `Authorization: Bearer mq_…`.

## Use

- "Do my marketing": today's run sheet, worked in order.
- "What should I do next?": the three steps that matter most now, each with why, how and when it is done.
- "Get backlinks for https://your.product": the next ten directories, one form at a time, stopping before each final submit.

In Claude Code the same are commands: `/marketinque:do-my-marketing`, `/marketinque:whats-next`, `/marketinque:get-backlinks`, `/marketinque:automate`.

To run it every day with nobody there, see https://marketinque.com/connect#daily. It has a recipe for each tool, and for GitHub Actions, n8n, Make and Zapier.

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
- Support: https://marketinque.com/connect#faq
