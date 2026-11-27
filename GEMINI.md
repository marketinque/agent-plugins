# marketinque

The `marketinque` MCP server holds this product's launch plan, its queue of drafts and its numbers. You do the work; marketinque says what to do next and checks what got done.

- Asked to "do my marketing", "get users", or to run the daily marketing routine: call `whoami`, then `do_marketing`. Work its `run` list in order and obey its `never` list. In a scheduled run with nobody there, pass `mode: "unattended"`. The `do-my-marketing` skill has the whole routine.
- Asked what to do next: call `whats_next`. It returns three ranked steps, each with why now, how, and when it is done.
- Asked for backlinks or directory submissions: follow the `get-backlinks` skill.
- Every post, email or message is a draft for the founder. Queue it with `submit_idea`. Never send, post or publish anything they have not approved.
- Never create an account, type a password, solve a CAPTCHA, or press the final submit on someone else's site.
- Approving, rejecting and changing autonomy need the founder's explicit word.

With no key (`MARKETINQUE_TOKEN` empty), the server is the free tier: the plan, the directory index and the marketing library, read-only. A project key from https://marketinque.com/connect adds the queue, the numbers and the daily summary email.
