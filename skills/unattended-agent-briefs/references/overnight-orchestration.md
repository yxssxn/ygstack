# Orchestration of unattended runs lasting hours

For briefs that are executed unattended for hours, including context resets and quota resets. SKILL.md specifies the brief structure. This file adds requirements for these runs.

## Contents

- Keep run state in files on disk
- Schedule a watchdog outside the session so work can continue after a context reset
- Verify that a background job exists before relying on statements about it
- Write the model-switching quota sequence before the first dispatch
- Serialise anything sharing a tree
- Have the orchestrator dispatch source work instead of doing it
- Write the scope split as two exhaustive lists
- Check that every cited commit is reachable and contains the work
- Audit any commit a subagent made against the repository's publishing policy
- Re-check the assumption behind each queued item just before dispatching it
- Report findings that would change the principal's items; do not act on them
- Answer "what is in scope" with a complete classified list
- Order the queue by the overall account quota limit
- Name the permitted payment methods when the principal bans the API

## Keep run state in files on disk

Write the work queue to a JSON file before the first dispatch and rewrite it after every returned item, so a session after compaction, a crash or a restart can have its state restored from the file. Give each item `id`, `title`, `status` (`pending|running|done|failed|blocked`) and `attempts`. Keep an append-only log beside it: one line for each dispatch and verification.

Cap `attempts` at 2 in the brief, or all remaining time may be spent on one item that cannot be completed.

## Schedule a watchdog outside the session so work can continue after a context reset

Schedule a separate recurring job that reads the queue file. If an item has been `running` with no new log line for longer than a stated threshold, it sets the item back to `pending` and increments `attempts`. Tell it in its prompt never to dispatch work or edit the target repository working tree. Run it on the cheapest available model.

- Pass every flag before the positionals when registering the job.

  With scheduler CLIs that take a schedule and a prompt as positionals, keep the two next to each other; a flag between them can cause the prompt to be treated as a flag value and register a job with an empty instruction. Read the command's documented argument syntax, then read the registered job back to confirm the prompt was stored in the job.

- Have the closing step remove the watchdog and state in the report that it was removed.

## Verify that a background job exists before relying on statements about it

Verify whether a job performs the queue check every N minutes by checking the scheduler's current registry and its on-disk job file. Execution history can keep rows for deleted jobs, so a recent `completed` row shows only that the job ran previously; it does not show that the job still exists. If the job is absent, report that nothing has run since then and that findings based on that job are unavailable.

## Write the model-switching quota sequence before the first dispatch

Append the ordered model-switching sequence to the log at the start, so a restarted session can read it:

1. the default model, provider and effort setting;

2. the trigger to switch, as an observable count (a rate limit on two consecutive dispatches), never "when it seems slow";

3. the exact config commands for the fallback model;

4. the time to switch back, and what to do if the switch-back fails immediately.

Two rules apply to this sequence:

- Do not assume a configured fallback chain works.

  Read the provider entry each fallback specifies; if one names an undefined provider, fallbacks after it are not used, or a fallback uses a payment method the principal did not approve. State that the agent must not edit the fallback chain, and make the switch to the fallback model an explicit config command (item 3 of the sequence).

- Do not instruct the agent to poll quota unless you have checked that the tool measures it.

  A usage CLI that reads one client's local session files does not include traffic from other clients. Base the budget estimate on rate-limit responses received during the run, and say so in the brief.

## Serialise anything sharing a tree

Two subagents editing one working tree can interfere with each other's checks even when their file sets have no overlap. Name the conflicting pairs in the brief and say they never run at the same time. Create a temporary worktree for each item from a fixed commit.

## Have the orchestrator dispatch source work instead of doing it

State in the brief body: *if you have made three consecutive tool calls on one source file, stop and dispatch it*. The usual failure of a long run is the orchestrator using the available quota to implement one defect and leaving other queued items unfinished.

## Write the scope split as two exhaustive lists

Put two enumerated lists in the brief body, because a rule such as "orchestrate, do not implement" may be interpreted differently by the agent once an item cannot be completed.

The orchestrator: preflight; only writer of the log and, apart from the watchdog reset described in "Schedule a watchdog", of the queue file; schedule the watchdog and later remove it; dispatch; **re-run every acceptance command itself**; all board mutations; all model and config switching; the closing report. It edits no file in the target repository working tree.

A subagent never: runs board or ticket commands; changes config or the scheduler; writes to the queue file or log; commits to the mainline; merges, rebases or tags; pushes or deploys; spawns further subagents; touches another item's branch. It reports findings and the orchestrator makes the changes to the board, queue file, log and config.

- State in the brief that the log has one writer and the queue file has one writer apart from the watchdog reset, and why.

  Items from two writers can be overwritten during a context reset even though the file remains valid.

- Define the required return format in the same place.

  The format is: branch name, commit, report path, verbatim check output and a list of tasks the subagent did not complete. The orchestrator re-runs the acceptance command before moving the item to `done`.

## Check that every cited commit is reachable and contains the work

A passing acceptance re-run does not show that changes were merged; check separately whether the commit exists, is reachable and contains the changes. `git cat-file -e <sha>` confirms only existence: the command returns success for a commit on an unmerged branch while the pinned branch head does not include the changes. Before marking an item done based on a cited commit, check ancestry against the mainline (`git merge-base --is-ancestor <sha> main`), which branches contain it and whether its artefacts exist in the tree at the pinned branch head (`git ls-tree <head> -- <path>`). Verify the conclusion without relying only on the evidence supplied by the subagent.

Define "shipped" in the brief as either "reachable from the mainline" or "exists on a branch"; otherwise a subagent uses either definition, depending on the evidence the subagent has. Closing a tracker item for work that exists only on an unmerged branch removes the tracker item, leaving no tracker entry showing that merging is still required.

## Audit any commit a subagent made against the repository's publishing policy

Before accepting a returned commit, check whether the files needed `git add -f` to be committed despite `.gitignore`, whether `.gitignore` covers that type of file and whether the local repository has commits not yet on a remote. A force-add into an ignored path with an existing remote will be included in the next push. A subagent reporting its use of `add -f` does not prove compliance with the policy; read the policy.

Reverse such a commit and do not publish without the principal's approval. A local reset can be undone later, but removing a pushed commit from the remote is hard. Use `git reset --mixed HEAD~1` so every edit stays in the working tree. To confirm the reset removed no changes, checksum the key files before and after, re-run the tests from disk and record the previous commit hash from the reflog so the principal can cherry-pick that commit.

Close the run with an explicit check that nothing was published.

State the results of checks for pushes, pull requests, deployments, merges to the mainline and external sends, each based on a check performed during the run rather than on memory.

## Re-check the assumption behind each queued item just before dispatching it

Another session may already have completed this work since planning, possibly under a different name or with the option the brief says to omit. Run the existence check first (check whether the branch or file exists and whether the test already passes) and dispatch only items that have not already been completed. Log the check and any change in scope. Also confirm that a baseline stated as failing does fail before briefing a fix, or the subagent changes code that was not broken.

## Report findings that would change the principal's items; do not act on them

A contradiction between items, a dependency cycle or one item covering two separate tasks is reported in the closing report as a decision with a recommendation. The items are not edited during the run. Say this in the brief so a subagent does not split or reword a card.

## Answer "what is in scope" with a complete classified list

Do not answer with a selected subset. Enumerate every open tracker item programmatically and put each into one of four classes, with a count per class: runnable with no human input; held by an explicit ruling; blocked because the principal must act or decide; blocked by an external system or approval process.

Read each card's body as well as its title, because the body may state "start a ticket until a decision is required" where the title suggests the entire item requires approval before work starts.

## Order the queue by the overall account quota limit

When a short session window resets during the run and the weekly or account-level cap does not reset, the overall account limit determines how many high-cost items can be completed. Estimate how many items can be completed, based on item count rather than available hours; if a quarter of the overall budget remains, assume the run will complete one large code item and the lower-cost items.

Sequence the queue by priority, assuming only one item can be completed, and ask the principal to pick that item. Put the closing report last and always include it. State in the brief that leaving unfinished items for the next model or the next day is intended, so the agent does not retry items only because the quota limit was reached.

Base the model-switching sequence on a figure measured in the current session (usage or estimated cost of the planning work), and state that code implementation uses more quota.

## Name the permitted payment methods when the principal bans the API

"No API" may allow use of the same vendor through a subscription account but not through a metered key. Confirm the payment method used by each configured provider, check that its terms permit that payment method for unattended runs and list the permitted providers in the model-switching sequence ("never set any provider other than X or Y"), so the agent does not switch to an unapproved provider listed in the config after a rate-limit response.
