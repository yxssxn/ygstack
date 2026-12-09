---
name: unattended-agent-briefs
description: "Briefs for agents that run without human supervision, or for a review-only pass: numbered facts, a stop rule, counted steps and accurate reports."
license: MIT
metadata:
  version: 1.1.0
  tags: "delegation, agents, briefs, verification"
  credits: "Decision log idea from pstack show-me-your-work, Copyright (c) 2026 Lauren Tan (github.com/cursor/plugins, MIT)."
---

# Unattended agent briefs

Source: the decision log is based on `show-me-your-work` from [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan ([@poteto](https://x.com/poteto)). Copyright (c) 2026 Lauren Tan, MIT.

This skill is for agents that run without a person watching, and for low-reasoning models that follow instructions exactly. They will not resolve an ambiguity for you: leave a judgement call in the brief and the agent guesses or stops. State the facts and the procedure.

## Deliver the brief, not a plan for one

When asked for a brief or a prompt, the answer is the finished brief, ready to paste and run. Put it first, in one code block per session or prompt, complete, with no placeholders you could have filled yourself. If the request names several sessions or sections, write every one, plus the supervisor prompt if there is one.

After the brief, at most three lines: what you could not fill and why. Do not describe the structure you used, restate the rules below or explain the brief back to the reader. A short complete brief beats a long careful one.

## Brief structure

1. **FACTS block first (F1..Fn).** Every path, port, SHA, command, branch, viewport and threshold on its own numbered line, read from the system, not remembered.
2. **Stop rule.** "Check each fact before relying on it. If one is wrong, print `FACT-MISMATCH: <n>` with what you observed, change nothing further and stop." Without it, the agent changes expected values until checks pass.
3. **Ordered steps, one commit per step,** each with its exact message.
4. **Completion checklist** to mark done or not done.
5. **Prohibitions:** no push, no PR, no board changes, no questions.
6. **Decision log for runs over 30 minutes:** `decisions.tsv` beside the report, one row per decision (what, why, evidence, result).

Review-only briefs keep this structure, open FACTS with the write boundary (one output file, by absolute path), give each numbered item one verdict from a fixed set (keep, change or drop) with evidence, and stay inside the numbered items.

Multi-session runs: classify every item first (ready, input you can fetch, waiting on the principal, blocked on access). Give each task its own session, output folder, result contract and write boundary. The supervisor keeps the ledger and accepts work; it implements nothing. Put provider, model and reasoning settings in the launch command as well as the brief.

## Rules that prevent most failed runs

- Stat every path against the exact root named in FACTS, not a sibling worktree.
- Give the call that reads a value from the running system instead of a value you worked out. Read enumerations from the constant that defines them.
- Name the absolute interpreter path; never a bare `python3` or `node`.
- Write judgement calls as a value and a tolerance, never "looks correct".
- Count repetitions; never "repeat until the state stops changing".
- Allow `inconclusive` for checks that depend on the harness managing an interaction.
- Scope grep checks to the structural element, so they cannot match headings or the brief itself.
- Scope resource checks to the exact ports or PIDs the step owns.
- Name pre-accepted deviations ("X already exists as <handle>; accepted, resume from step N").
- Make starting-state checks opt-in so recurring checks pass at every stage.
- Run gate commands from a clean checkout of the pinned commit.
- In a parallel batch, name the shared files and the edit each brief may make there.
- Name a fallback for every download.
- Split runs that could hit the foreground timeout into per-parameter calls plus a merge step.
- One command per terminal call; never chain with `&&` or `;` (approval checks the whole line).
- A known defect counts as reproduced only after its precondition is asserted.

When the agent stops on a FACT-MISMATCH, check its numbers against the running system first: the brief is often wrong. Re-issue as "F<n> was wrong (<reason>), re-read the brief in full, resume at step N".

When executing someone else's brief: run its literal commands in order, never widen scope to make a check pass, declare any stop-rule false positive with evidence, and report every check as a numbered ✓/✗ list with the mechanism on each ✗.

## References

- `references/brief-rules.md`: each rule above in full, with the reason, and the full verification checklist.
- `references/browser-journey-harness.md`: briefs that run automated browser journey tests.
- `references/overnight-orchestration.md`: runs lasting hours, across context resets and quota limits.
- `references/red-result-triage.md`: whether a failing check is harness misuse, probe variation, an accepted failure or a real regression.
