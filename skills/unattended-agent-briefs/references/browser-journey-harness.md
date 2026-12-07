# Briefing a browser journey harness

For briefs that test a browser page at a sequence of scroll positions, using gestures and panels, and check the final scroll position. "Ladder" means the ordered list of scroll positions the page should stop at (section tops, snap points). The rules for writing the brief in SKILL.md still apply.

## Driving

- Click through the DOM (`el.click()` via an evaluate call), not the driver's element click, whenever a scroll position is being checked.

  Playwright and similar drivers scroll an off-screen element into view first, which makes every later measured position wrong.

- Dispatch touch through the low-level protocol (CDP `Input.dispatchTouchEvent`) for swipe and drag.

  Mouse-drag emulation often does not trigger the touch listeners registered by libraries, so the touch handlers are not invoked.

- Take the ladder from the site's exported function, never from a formula.

  Print it once per run so the report includes it.

## Asserting

- Assert the reverse pass relative to the measured current position, not a fixed subset of the ladder positions.

  Find the ladder index nearest the current scroll offset and expect the entries before it. The forward pass can end before the target position or exceed it, and a failure is then reported because the positions differ from the fixed expected positions, although the page's movement matches the specification.

- Check arrival before any defect check.

  Record a failure to reach the target position as `inconclusive`, never as a reproduction of the known defect.

- Count `inconclusive` separately from pass, fail and skip in the summary line.

  Counting `inconclusive` separately shows whether a failure is due to the harness or to the site.

## Artefacts

- Write one JSON file per viewport containing the measured rows and ladders. A merge step reads the files for the current date and source SHA and writes the Markdown table.
- A same-date re-run replaces only that viewport's file.
- Name failure screenshots `<test>-<viewport>.png` and gitignore them so stale PNGs are not mistaken for current files. Determine the latest status from the report.
- At the end, assert that `git status --short` in the source tree prints nothing. If it prints anything, the run modified the source tree, so its results cannot be used as a baseline.

## Scope of the result

An emulator PASS does not show a pass on a physical device. The harness does not measure touch latency, momentum scrolling, mobile-browser rubber-banding, font rendering or colour on a physical device. Say this in the harness README so no one mistakes a table containing PASS results for approval.
