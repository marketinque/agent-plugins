---
name: do-my-marketing
description: Run a founder's marketing with the marketinque MCP server. Use when the user asks to "do my marketing", "automate user acquisition", "get users", "grow this", "what should I do next for marketing", or to run or schedule the daily marketing routine.
---

# Do my marketing

marketinque holds the product's launch plan, its queue of drafts and its numbers. You do the work; it says what to do next and checks what got done. Follow its run sheet, never your own list.

## 1. Know which connection you have

Call `whoami` on the marketinque server.

- **A project.** The answer names a project, and `do_marketing` runs on its saved state. Check it is this product's project. If it names another product, stop and say so: the key this plugin was given belongs to a different project (change it under `/plugin` → marketinque → configure).
- **The free tier.** There is no project, so the plan, the directory index and the library work read-only. Tell the founder once that a project key adds their queue, numbers and daily run (https://marketinque.com/connect), then carry on with the free tools. Keep progress in `marketinque.json` in the repository, as `do_marketing` asks.

## 2. Run the sheet

Call `do_marketing` first:

- with no `mode` when the founder is here;
- with `mode: "unattended"` in a scheduled run with nobody there.

Then work its `run` list **in order** and obey its `never` list. The run sheet says three things:

- what you finish alone (`do_now`, packed into `minutes`);
- what you draft for the founder up to the send button (`draft_for_founder`, through `get_idea_brief` and then `submit_idea`);
- what is theirs (`founder_queue`), which you list and do not do.

## 3. Rules that hold in every run

- Every post, email or message is a draft. Queue it with `submit_idea`. Never send, post or publish anything the founder has not approved.
- Never create an account, type a password, solve a CAPTCHA, or press the final submit on someone else's site.
- Approve, reject, snooze and `set_autonomy` need the founder's explicit word in this session. Never decide them yourself.
- Check every figure in a draft against its source before `submit_idea`. A number `search_knowledge` does not back is not stated.
- End a project run with `session_summary`: it emails the founder what you did and what waits for them.

## The full brief

The server serves the whole routine as a prompt: `/mcp__marketinque__do-my-marketing` (argument `mode`). To set up a daily run from this folder, use `/mcp__marketinque__automate`, or the `/marketinque:automate` command in this plugin.
