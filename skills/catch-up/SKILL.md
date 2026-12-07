---
name: catch-up
description: "Summarises a chat or an earlier project for you and lists every decision that requires your response. Runs when you say catch up, catch me up or where are we."
license: MIT
metadata:
  version: 1.0.0
  tags: "catch-up, status, decisions, handoff"
  credits: "Mode 1 adapts pstack ketchup, Copyright (c) 2026 Lauren Tan (github.com/cursor/plugins, MIT). Mode 2 adapts tstack catch-up, Copyright (c) 2026 Theo Browne (github.com/t3dotgg/tstack, MIT)."
---

# Catch up

Sources:
- Lauren Tan ([@poteto](https://x.com/poteto)), `ketchup` from [pstack](https://github.com/cursor/plugins/tree/main/pstack). Copyright (c) 2026 Lauren Tan, MIT.
- Theo Browne ([@theo](https://x.com/theo)), `catch-up` from [tstack](https://github.com/t3dotgg/tstack). Copyright (c) 2026 Theo Browne, MIT.

## When to use

The user says "catch up", "catch me up" or "where are we", or returns to a chat or project after a gap.

## What this skill does

This skill briefly summarises a chat or an earlier project for the user. It also lists every decision requiring their response, in enough detail that they can make each decision from this summary.

This turn is read-only. Check current state (files, boards, PRs, scheduled runs, subagent results), but do not change, start or send anything.

## Mode 1: this chat

Assume the user remembers their last message and nothing after it. Notifications and subagent results do not count as their messages.

1. **Open with one sentence** that names what requires a decision from them, or states that no decision is required. If nothing happened and no decision is required, say that and stop.
2. **What happened, in under 100 words.** Give one line for each item they requested, saying the result and whether it is done, still running, failed or not checked. Write each line as a full sentence ("The backup runs nightly now", not "Backup: done"). Name any bug you found while doing that work. Never mark something done while it still requires their decision. Leave out work that had no effect on the user. Hashes, paths and commands must also be omitted, unless they need one for a task they must do.
3. **What requires their decision.** These are decisions reserved for the user: an approval, a choice, an irreversible step or a task you cannot do yourself (2FA, payment, something you are not permitted to access or modify). Work you can still do yourself must not be included here. Never invent an item to reach an expected length. Give each item about 30 words:
   - the decision, asked so they can answer yes or no, or with a number;
   - your recommendation;
   - how it affects them or their users;
   - the evidence supporting your recommendation, and its risk (even "Low risk: only the wording changes");
   - the link or absolute path, if one exists.
   Write "unknown" for any fact the decision requires that you do not have. Never omit items to shorten the reply, even if it gets longer. Put the riskiest item first.
4. **One line** naming any remaining work you can do yourself.

## Mode 2: an old project or thread

1. **Is it still needed?** Check the records available for the project: a project list, the latest handoff note, the task board, the repo. Has it been completed or replaced? Say DROP only when the evidence is clear, and CONTINUE otherwise.
2. **DROP:** propose closing it as a yes/no question (for example, archive the ticket, mark the handoff done or defer the project). Closing requires their decision.
3. **CONTINUE:** write four lines that take about 15 seconds to read:
   - **What this is:** one sentence on the problem and the consequence of not doing it.
   - **Current status:** existing work, with its link, and its current state.
   - **Remaining work:** one to three blockers or remaining steps.
   - **Next step:** one action or a single yes/no decision, with your recommendation.

## Rules for every catch-up

- Check each number against its source before showing it, and say so if you corrected one.
- Create a diagram only when it is easier to follow than sentences, such as a before-and-after comparison or a dependency chain. Do not draw a status list as boxes or present a table as a diagram.
- A catch-up request changes no permissions. Closing PRs, force-pushing and resolving threads still need the user's approval.
- Use this when the user asks for it. A long run's final report uses a separate format.
