---
name: unattended-agent-briefs
description: "Briefs for agents that run without human supervision, or for a review-only pass: numbered facts, a stop rule, counted steps and accurate reports."
license: MIT
metadata:
  version: 1.0.0
  tags: "delegation, agents, briefs, verification"
  credits: "Decision log idea from pstack show-me-your-work, Copyright (c) 2026 Lauren Tan (github.com/cursor/plugins, MIT)."
---

# Unattended agent briefs

Source: the decision log (structure item 6) is based on `show-me-your-work` from [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan ([@poteto](https://x.com/poteto)). Copyright (c) 2026 Lauren Tan, MIT.

This skill is for low-reasoning, high-throughput models, and for any agent that runs without human supervision. These models follow clear instructions and loop until the checks pass, but they will not resolve an ambiguity for you. Leave a judgement call in the brief and the agent makes an unstated assumption or stops. Where a reasoning model can use a stated goal as the instruction, this class needs the facts and the procedure stated explicitly. The author is responsible for writing a correct brief.

## Before scheduling a multi-session run

Before scheduling an autonomous backlog run, classify every selected item: ready; missing an input you can fetch yourself; waiting on a decision from the principal (the person who requested the run); or blocked on access outside the run. Fetch the facts and look at existing work in progress before you ask the principal anything. Write a complete prompt for each independent task or closely related group, plus a separate supervisor prompt. Put the exact provider, model and reasoning settings in the launch command as well as in the brief text.

Keep independent top-level sessions distinct from helper subagents. If the principal asks for separate sessions supervised by a new orchestrator, do not swap that for one session processing subagent tasks from a queue, and do not treat a per-session subagent limit as a limit on the number of sessions for the whole run. Give every task a separate session or process handle, a separate output directory, a result contract and a write boundary. The supervisor maintains the ledger, the progress checks and acceptance; it does not implement anything. Run in parallel only the work that is independent and that the machine can support, based on measured capacity. Limit writes to a shared tree, heavy test runs and subagent fan-out separately.

## Write the brief in this structure

1. **Numbered FACTS block first (F1..Fn).** Every path, port, SHA, command, branch, viewport and threshold the run needs is written on a separate numbered line. The numbers let the agent report `FACT-MISMATCH: 7` without describing the mismatch in prose.

2. **A mandatory stop rule.** "Check each fact before relying on it. If one is wrong, print `FACT-MISMATCH: <n>` with what you observed, change nothing further and stop." The rest of the format depends on this rule. If the rule is present, a wrong fact is detected before any files are changed. If this rule is absent, expected values are changed until all checks pass.

3. **Ordered steps, one commit per step**, each with its exact message.

4. **A completion checklist** to mark as done or not done, so anyone can determine which steps a partial run completed without opening the transcript.

5. **Explicit prohibitions.** The brief forbids pushing, opening a PR, changing the board and asking questions.

6. **A decision log for runs over 30 minutes.** The run keeps `decisions.tsv` beside its report, with one row per decision: what was decided, why it was decided, the supporting evidence and the result. The reviewer then reads the choices and need not read the transcript (from pstack's show-me-your-work).

## Adapt the structure for review-only briefs

A brief that asks for review instead of implementation keeps the structure above and changes four things:

- Open the FACTS block with the write boundary: the reviewer changes no files and performs no write operations, except its one output file, named by absolute path.
- Give every numbered item one verdict from a fixed set (keep, change or drop) and a one-line reason that cites evidence: a file and line, or the observed output. Verdicts written as free prose cannot be applied individually.
- Name the artefact that must exist before each later phase starts, and state in the brief that the phase does not start until that file exists and parses.
- Limit the pass to the numbered items. A reviewer that also proposes new work returns items that cannot be checked against the list.

## Rules for writing the brief

- Separate starting-state checks from recurring checks.

  A check that asserts the starting state (the commit is unsigned, the approval is missing) passes initially and then fails after the run makes the intended change. A supervisor that verifies after every session needs checks that remain valid at every stage. Make the starting-state checks opt-in, and verify later sessions against the newest reviewed rows in the run's ledger, retaining the older rows unchanged. If fixes or integration can be applied after the first real-device check, name a repeatable acceptance run for the final candidate, so the release criteria do not require evidence that is not produced in any session.

- Verify every path in the tree the brief names, not a sibling.

  Files are often listed from the current worktree and then the path of a read-only checkout is written into the brief. Untracked or gitignored directories (probe folders, build output) exist in one tree and not the other, so the agent correctly reports them missing and stops. Stat each path against the exact root in the FACTS block. When a needed file is untracked, copy it to a separate reference folder outside both trees and update the brief to refer to that folder.

- Prefer "read this value from the running system" over a value you computed.

  Any number, list or ordered list derived from the source code will eventually differ from the values the running code produces, and the agent is not allowed to decide which one is right. Give it the exact call that returns the current value (an exported diagnostic function, a CLI query, a status endpoint), have it assert against that and have it print the value once per run so the report includes the value it checked against. Check whether the source already exposes such a function before writing a new calculation.

  Use the same method for enumerations. Read the permitted values from the constant that defines them (`const MODES = [...]`) rather than assuming only two values, or the agent stops when it encounters a valid third state. Do not copy an item count, a list or a loop length from an earlier prompt or planning note into FACTS; count the unique identifiers in the named tree first. A carousel that repeats its items to form a continuous loop doubles the occurrence count, so count the unique items in one set.

- State pre-accepted deviations explicitly.

  An artefact that already exists with a different name, subject or shape from the form specified in the brief is reported as a deviation, and the run stops. Name it: "X already exists as <handle> with a different subject; that is accepted, do not amend it, resume from step N."

- Name the absolute interpreter and every runtime the harness needs.

  A brief that says `python3` (or `node`, or any bare binary name) uses the first executable found on the agent's PATH, which is rarely the environment with the project dependencies installed. The run then fails with an import error because the wrong interpreter was used, and the import error does not identify the wrong interpreter as the cause. Put the full path in the FACTS block and have the runner script hard-code it.

- Split any run that could reach the tool's foreground timeout into per-parameter invocations, and keep them in the foreground.

  Use one invocation per viewport, dataset or shard, each writing a separate artefact, plus a separate merge step that reads them all and emits the combined report. All results from a single long run are lost if it exceeds the limit. Moving it to the background to avoid the cap changes the environment in which the run executes and delays detection of the failure until the log is read. State the cap as a numbered fact so the agent can determine how to split the run.

- Run every gate command from a clean checkout of the pinned commit, never the shared working tree.

  Lock checks, linters and freeze verifiers are also files that can be modified. If another session has an uncommitted edit to the checker, the check fails on unmodified code, and the failure could be mistaken for a modification to code that must remain unchanged. Name the clean checkout in the FACTS block as the only place the gate runs. When a gate fails, run diff on the checker before running diff on the subject code.

- Name the shared files in every brief of a parallel batch.

  Two runs using separate briefs can each succeed when run separately, edit the same file and conflict only at integration, where the person merging must resolve the conflict. Each brief lists the files also edited by the other jobs and the amount of editing permitted there. Each job then makes a limited edit that does not overlap the others.

- Name a fallback for every download a run needs.

  A sandbox or CI host may be unable to download from the vendor (an SDK repository, a package index). If no fallback is named, execution stops at that step and produces no output file. Name a fallback that records the blocked host in the result file and builds the parts that do not depend on the download.

- Write judgement calls as tables of values.

  Replace "assert the landing looks correct" with a comparand and a tolerance. State any judgement the agent must make in the brief as a value the author has already decided.

- Never end a procedure with "repeat until the state stops changing".

  A first interaction may leave the state unchanged: an accordion click opens a row without scrolling, a form takes focus before it moves. That causes the convergence loop to terminate early, and the agent reports that the expected end state was reached although it has not been reached. Give a counted number of repetitions, derived from a value obtained from the running system, then assert the expected end state explicitly.

- Allow a third outcome: `inconclusive`.

  Some checks depend on the harness successfully performing an interaction (synthetic touch, drag, clipboard, upload). When the interaction did not occur, record the check as `inconclusive` with the observed value, never as `fail`. If only two outcomes are allowed, a harness failure is recorded as a feature failure, and afterwards the two cases cannot be distinguished in the report. Synthetic input often does not trigger libraries that bind event listeners; a mouse drag will not trigger the GSAP Observer touch handling. Specify the low-level API instead (CDP `Input.dispatchTouchEvent`) and keep `inconclusive` as an allowed outcome.

- Write verification checks that can only match the artefact being checked.

  A string count over a generated artefact (`grep -c SLIPPED report.html`) also matches generated heading text and any prompt or brief text the generator inlines into its output, so the check fails although the data rows are correct. Scope every check to the structural element that contains the marker value (`grep -o '<td>SLIPPED</td>' report.html | wc -l`), and confirm the expected count against the artefact before issuing the brief. Apply the same restriction to checks run over a file containing the brief.

- Scope resource checks to the exact handles the brief authorises, never a range.

  "No listener on 89xx after the processes are stopped" fails because of an unrelated service that the brief never listed and does not allow the agent to kill, so the run reports failure although the resources in scope are correct. Enumerate the ports or PIDs assigned to the step and assert only those are no longer present. In the same line, say that everything else is out of scope.

- Forbid claiming a known defect was reproduced unless its precondition was reached.

  State the precondition as a separate assertion before the defect check: reaching the position, opening the panel and loading the record. If that precondition is not checked, an earlier failure is recorded as the expected defect, and the report records a defect incorrectly.

- Test a tree-comparison procedure on two identical copies before issuing the brief.

  If a brief tells the agent to compare two trees by hashing them, the procedure must produce the same result for identical trees. A `find`-based fingerprint that fails to exclude `.git`, `node_modules` and the fingerprint file returns different hashes for identical trees. The agent then stops because it detects a difference that does not exist or begins to ignore the check.

## Run one command per terminal call

One command per terminal call; never chain with `&&` or `;`.

The approval system checks the whole line. A compound like `chmod ... && git init && ./run.sh && git commit ...` is classified as script execution, remains pending until a person approves it and expires if no person approves it before the approval timeout, so the created files remain unverified. Put this rule in the brief body, and keep script execution separate from the commit that follows it.

When an approval timeout stops a run, complete the pending step in the parent session and commit it. Then give the agent the resulting handle plus "resume from step N". Do not restart the brief.

## Check the agent's report against the running system

- A FACT-MISMATCH or failing table often indicates an error in the brief.

  Check the agent's numbers against the running system before you correct the agent. In a scroll test, for example, evenly spaced positions, or a reverse traversal that produces exactly the same positions as the forward traversal, mean the page positions are consistent with each other and the brief's expected column was wrong. Say so plainly. An agent that stops after finding a wrong fact has followed the stop rule correctly. Report the stop as correct behaviour, never as a limitation of the model, so that authors keep using the stop rule.

  Re-issue the brief as "brief updated, F<n> was wrong (<one-line reason>), re-read the file in full, resume at step N", never as a patch quoted in chat. Keep the stop rule intact.

- Measure how much the probe varies before treating a delta as evidence of a change.

  A probe field that varies by a few units between runs of unchanged code cannot measure changes of that size. Before a brief asserts on a sampled field (frame counts, timings), have the agent run the unchanged baseline several times and record each field's baseline range. A delta within that range is measurement variation and cannot be reported as a regression. The section "Measure variation in probe readings" in `references/red-result-triage.md` describes the method.

- Determine whether a failure is a regression or pre-existing by running a differential test.

  When a check fails, run the same probe against a worktree at the parent of the earliest commit that may have introduced the failure and compare the results for each row. An identical failure set means the failure existed before the change. State in the report whether the failure is a regression or pre-existing. In `references/red-result-triage.md`, the section "Answer regression or pre-existing" describes the method and the section "Control the environment" lists the environment checks to run before relying on the worktree result.

## Rules for executing someone else's brief

The stop rule and the scope apply to you as well. Run the literal commands the brief names, in order, one per call.

- When a stop-rule check fails but the system state is correct, do not continue without reporting it.

  Print the check's output, then the more specific evidence that shows the state of the system, then say in the report that you continued after the stop condition was triggered and why. A false positive that was not declared in the report cannot be distinguished afterwards from a case where the stop rule did not trigger.

- When a selector the brief specifies matches zero elements, record the zero and say the dependent checks provide no evidence.

  If you substitute a selector that does match, an authoring error is recorded incorrectly as a pass or a defect, and the report does not show the substitution. Keep the observed count, mark the dependent rows as not proving a defect and report the selector problem to the author.

- Never expand the scope to make a check pass.

  An unlisted process, an extra file edit or a heading reworded so that a grep search succeeds all violate "nothing else is edited". None of them should be done; report the failing check instead. Leave it, and report the item with the reason it is out of scope.

- Withhold any "verified" artefact while a check is failing.

  Comments, sign-off rows and status changes can indicate completion. Post them only after the check on which they depend passes. Until then, offer them to the principal as a pending item with the exact text and timestamp.

- Report every check as a numbered ✓/✗ list with the mechanism stated for each failing check.

  If a second model ran as a cross-check, list where it disagreed separately, and name the model and the reason it ran. A prose summary does not identify which checks in the brief failed.

## Verification checklist

Each group heading names the stage its items belong to. Check a group when you reach that stage, then confirm every group above "While reading the agent's report" once more before you send the brief.

### Before scheduling a multi-session run

- [ ] Every selected item in a multi-session run classified before scheduling: ready, missing an input the author can fetch, waiting on the principal's decision or blocked on access outside the run
- [ ] Every task in a multi-session run has its own session or process handle, output directory, result contract and write boundary; the supervisor does not implement any part of the work

### While planning shared files, downloads and long runs

- [ ] Shared files in a parallel batch named in every brief, with the amount of editing each may make
- [ ] A fallback named for every download the run needs
- [ ] Long runs split per parameter under the timeout cap, kept in the foreground and merged by a separate step

### While writing the FACTS block and stop rule

- [ ] Stop rule present and facts referenced by number
- [ ] Every FACT path stat'd against the root named in the brief
- [ ] Every expected value read from the running system, not derived
- [ ] Absolute interpreter path in FACTS; runner script hard-codes it
- [ ] Pre-existing artefacts that differ from the brief named as accepted

### While writing the steps, prohibitions and report format

- [ ] Steps ordered, one commit per step, each with its exact message
- [ ] A completion checklist to mark as done or not done
- [ ] Prohibitions explicit: no push, no PR, no board changes, no questions
- [ ] One-command-per-call rule stated in the brief
- [ ] No "repeat until unchanged" loops; repetitions counted and the end state asserted
- [ ] Runs over 30 minutes keep `decisions.tsv` beside the report, one row per decision

### If the brief asks for review only

- [ ] Review-only briefs begin the FACTS block with the write boundary and name the one output file by absolute path
- [ ] Review-only briefs give every item one verdict from a fixed set, with evidence
- [ ] Review-only briefs name the artefact required before each later phase, and the pass is limited to the numbered items

### While writing the checks and assertions

- [ ] Starting-state checks made opt-in, and every recurring check able to pass at every stage of the run
- [ ] Every decision written as a value and a tolerance
- [ ] `inconclusive` defined as an outcome for every emulation-dependent check
- [ ] Known-defect checks preceded by an explicit precondition assertion
- [ ] Every grep-based check scoped to a structural element, run against the generated artefact and unable to match the text of the brief when the generator inlines it
- [ ] Resource checks enumerate the exact ports/PIDs owned, not a range
- [ ] Any tree-comparison procedure tested on two identical copies first
- [ ] Every asserted probe field has a measured baseline range, so a small delta cannot be reported as a regression smaller than the probe can measure
- [ ] Gate commands pinned to a clean checkout, not the shared working tree

### While reading the agent's report

- [ ] On a FACT-MISMATCH or a failing table, the agent's numbers checked against measured values from the system before the agent is corrected
- [ ] Any "is this a regression" question answered by a differential against the parent of the earliest commit that may have introduced the failure, with the report stating whether it is a regression or pre-existing

### While executing someone else's brief

- [ ] Any stop-rule check treated as a false positive declared in the report, with the check's output and the evidence of the actual system state
- [ ] A selector that matches zero elements recorded as zero matches, its dependent rows marked as not proving a defect and the selector flagged to the author
- [ ] Nothing outside the brief's scope modified so that a check succeeds; the failing item reported with the reason it is out of scope
- [ ] No comment, sign-off row or status change indicating completion posted while its check fails
- [ ] Every check reported in a numbered ✓/✗ list, with the mechanism on each ✗

## References

- `references/browser-journey-harness.md`: briefs that run automated browser journey tests.
- `references/overnight-orchestration.md`: runs lasting hours and crossing model context resets and quota boundaries.
- `references/red-result-triage.md`: deciding whether a failing check is harness misuse, variation in probe measurements, an accepted failing result or an actual regression.
