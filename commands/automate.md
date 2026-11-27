---
description: Set up a daily unattended marketing run for this product (permissions, a scheduled task, one test run).
argument-hint: "[HH:MM]"
---

Set up this product's daily marketing run.

1. Call `whoami` on the marketinque server. A daily run needs a project key: if this is the free tier, stop here. Tell me how to make a key (https://marketinque.com/connect) and how to set it, then stop.
2. Run the server's `automate` prompt (`/mcp__marketinque__automate`, time: $ARGUMENTS, or 08:40 when none is given). Follow it exactly. It names the permission rules the run needs, creates the scheduled task, and runs it once while I watch.

Never change my permission rules or settings files yourself. Show me the block to add, and I add it.
