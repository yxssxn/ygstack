# Triaging a failing result before you report it

A failing check has four possible causes: the harness was used incorrectly, the probe gives variable readings, the failure existed before this work or the code under test failed. Rule out the first three, in order of increasing effort, and check the environment (see "Control the environment" below) before any failure is included in a report or used to mark an item complete.

## Check the harness before concluding that the code under test failed

- Read the harness's argument parser before recording a connection failure as a defect.

  A harness given an argument it does not recognise (a bare port where it expects `--url http://host:port`) may use a hardcoded default target and fail with `ERR_CONNECTION_REFUSED`, which produces the same error as an unavailable site. Confirm how it reads `argv` and which flag sets the target. Check the same for any helper whose positional arguments you assumed were flags.

- Run the harness from the tree that has its dependencies installed and pass the code under test's URL to it.

  A read-only separate checkout often lacks the test dependencies and fails with an import error.

- Never repeat a failure count you did not re-run yourself.

  Reproduce it, or state that it is unverified.

## Measure variation in probe readings before interpreting a small difference as a change

1. Sample the unchanged baseline several times and record each field's baseline range (the range of values across repeated runs with no code change) before treating any single delta as a regression.

   Frame counts, timing fields and anything sampled from a current render vary between runs, and a field that varies by a few units with no code change cannot be used to detect a change of that size. Five runs per configuration is usually enough.

2. Exclude only the field with variable readings between runs, and only within its baseline range; compare every other field exactly.

   Record which fields held constant across the same samples to justify excluding the field.

3. State the resulting resolution limit (the smallest change the probe can detect) in the documentation for the check.

## Answer "regression or pre-existing" by comparing the two results

Build a temporary worktree at the **parent of the first commit that may have caused the failure**, serve it alongside the current tree and run the identical probe against both. Compare the tables row by row. The same failures in both results mean the failure existed before this work, so record it as a known pre-existing failure rather than a regression.

Run this yourself; do not report only "it may be pre-existing, someone should check".

## Control the environment before relying on any worktree result

- Run a no-op control test in every step of the pipeline first.

  If it does not succeed without errors, every later result is unreliable.

- Copy gitignored assets into a new worktree before any check that depends on rendering.

  Licensed fonts, build output and generated bundles are not in version control, so a new worktree renders with fallback fonts or missing elements. The same failures at every viewport size indicate a missing asset rather than a defect.

## Clean up and verify the final state

Remove every temporary worktree and stop every process using a temporary port, then check the end state and confirm that `git worktree list` equals its expected entry count, the services on the canonical ports return a response and the current tree's `git status --short` shows only the uncommitted files that were present before the run.
