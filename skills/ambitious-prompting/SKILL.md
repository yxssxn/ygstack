---
name: ambitious-prompting
description: "Rewrites an agent brief for the outcome of the task and the methods experts use, without adding to the scope. For any brief you write for an agent."
license: MIT
metadata:
  version: 1.0.0
  tags: "prompting, briefs, delegation, ambition"
  credits: "Felix Rieseberg, Sar Haribhakti, Andrej Karpathy (sources below). The Words dial adapts pstack reframe, Copyright (c) 2026 Lauren Tan (github.com/cursor/plugins, MIT)."
---

# Ambitious prompting

Sources:
- Felix Rieseberg ([@felixrieseberg](https://x.com/felixrieseberg)), ["How to be more ambitious: A tutorial for humans with models"](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/) (October 2026), and his [post](https://x.com/felixrieseberg/status/2110023283169247623) introducing it.
- Sar Haribhakti ([@sarthakgh](https://x.com/sarthakgh)), [post](https://x.com/sarthakgh/status/2110162988657180990) on the article: "A prompt to come up with a better prompt".
- Andrej Karpathy ([@karpathy](https://x.com/karpathy)), [post](https://x.com/karpathy/status/2105819303471976479) on output formats.
- Lauren Tan ([@poteto](https://x.com/poteto)), `reframe` from [pstack](https://github.com/cursor/plugins/tree/main/pstack). Copyright (c) 2026 Lauren Tan, MIT.

## When to use

- Writing a brief, a task card, a subagent goal or a scheduled-job prompt.
- The user gives a task that is part of a larger outcome.
- A first draft was acceptable but lacked detail.

Skip it for one-line lookups and routine admin.

## Four ways to make a brief more ambitious

Rieseberg names four kinds of ambition: speed, altitude, depth and range. Speed means the same work done faster, which needs no change to the brief, so this skill omits it and adds a fourth category, Words, from pstack `reframe`.

- **Altitude.** Ask what result the user wants, the larger goal of the task, and write the brief for that outcome ("keep the site's PageSpeed score at 90+") rather than this single task ("fix this LCP"). Then determine what access the agent needs to achieve the stated result (logs, reports, devices) and put it in the brief.
- **Depth.** Make the agent use the methods, data sources and vocabulary leading experts use: databases, statistics and raw data instead of markdown tables and summaries. Set a difficult target and state that the target can be met. Have it compare the user's assumptions with raw data, and require a check outside the agent (a test, a measurement, a tool) rather than letting it check its own output.
- **Range.** Name one or two other fields that could affect the result (design, statistics, ops, law, games) and ask the agent to include them. It helps to describe the action instead of naming the deliverable: "a deck" is rewritten as "allocating funds".
- **Words.** When the user describes something in everyday words, give them 8 to 12 expert terms for it, ranked by how much each would affect the result. For each term give the word, one plain sentence explaining it, the part of their description it names and one documented project or paper that uses it, with a link you have opened and checked. Name 2 or 3 related fields in which the same problem was solved and state the limits of each analogy. Then rewrite their description with the new words and put that in the brief. Cut any citation you could not confirm.

## Ask for the output format the user understands most quickly

Ask for whichever format the user can understand most quickly, instead of long prose:
- **Writing:** for dense explanations, ask for "80% of the way to ASD-STE100" (simplified technical English: short sentences, one idea each, active voice).
- **Diagram** when the answer is a structure or a flow.
- **HTML page** when the user needs to explore, compare or click.
- **Explainer video** for a concept they will refer to again.

Temporary artefacts are quick to make, so build one whenever it explains something better than a text explanation.

## Run the depth prompt before sending any non-trivial brief

This prompt is quoted from Felix Rieseberg's article, linked above. Apply it to the draft brief yourself, then send the rewritten brief:

> I want a deeper version of this task, not a bigger one. Before rewriting it: (1) say what a top professional in this field would do here that I'm not asking for; (2) name the rawest material they would start from instead of what has already been digested for me; (3) name the specific methods and tools they would use; (4) say what, other than you or me, would show the result is right. Then rewrite my prompt to ask for exactly that.

## Limits that still apply

- Use Altitude for tasks with a defined outcome rather than creative work.
- Depth must not add to the scope; the task remains the same and must be completed.
- A more ambitious brief requires the same approval before publishing, spending or sending.

## End every brief with a closing line

A long brief pasted into another session can be truncated at the end so the final content is omitted (often the approval rules and the report format). End every brief with a closing line such as `END OF BRIEF`, and tell the agent to stop and ask for the remaining content if that line is missing. Put the approval rules near the top as well as at the end.

## Verification checklist

- [ ] The brief states the outcome as well as the individual task.
- [ ] The brief lists raw sources and expert methods.
- [ ] The brief lists an independent check that shows the work is complete.
