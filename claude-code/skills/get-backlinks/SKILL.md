---
name: get-backlinks
description: Submit a product to startup, SaaS, AI and MCP directories for backlinks, using marketinque's index of 958 places with their submission pages. Use when the user asks for backlinks, directory submissions, "list my product", or the directory sprint.
---

# Get backlinks

marketinque's directory index lists 958 places that give a startup a backlink, 95 of them free and dofollow, most with the submission page on record. It is ordered as a sprint: the free dofollow phase first (`bl-sprint`), then `bl-reach`, `bl-paid`, `bl-optional` and `bl-tail`.

## The run

1. **The kit.** Call `get_submission_kit`. It holds the five strings every form asks for. If they are missing, write them with the founder and save them with `submit_kit` (prompt: `/mcp__marketinque__kit`).
2. **The batch.** Call `list_directories` with `unrecorded_only: true` to get the next batch, ten by default.
3. **One directory at a time.** Open its submission page and fill the form from the kit. **Stop before the final submit**: that button is the founder's. Then record the outcome with `record_listing`: submitted, listed with its URL, or skipped with why.
4. **Ask before the first form.** Get two answers from the founder: which email or Google account to use, and which browser (their own Chrome with their sign-ins, or a built-in one).

## Never

- Create an account, type a password, or solve a CAPTCHA. A form behind any of these goes on the founder's list with its URL.
- Press the final submit on someone else's site, unless the founder approved that listing one by one and the run was set up for it (`do_marketing` with `submit_forms`).
- Pay for a listing. Paid directories (`bl-paid`) are listed for the founder to decide.

## The full brief

`/mcp__marketinque__get-backlinks <product url>` takes `phase`, `batch`, `account` and `browser`. It is the same brief, served by the server, so it changes when the index does.
