# 301.1E rehearsal record

Pinned SPEED source: `a8bde62` (see [SPEED version](../../README.md#speed-version)).

## How the snapshot was made

`course/make-snapshot.sh 301.1E` squashes this branch's fixture into one commit, without
`course/` and without the README's course-only section. It holds the seven upstream
documents, the code and its 93 tests, the two draft tech specs, the authoring skill, and the
`speed diagnose` configuration used later in 301.3E.

## What has been run

One run of the whole course from the snapshot, on 18 November 2026. Its output became the
301.2E snapshot.

| Stage | Result |
| --- | --- |
| Orient | 93 tests pass |
| Validate | 7 critical findings and 16 warnings. The decline-reason finding was among them |
| Define and Draft | Topic 1 decided by the engineer; topics 2 to 8 took the recommended option. Both tech specs edited (about 130 lines); session records written |
| Audit, traveler spec | WARN, 14 warnings. Sizing suggested four child specs (about 18 tasks) |
| Audit, card-testing spec | FAIL on one L1 error: the placeholder `<card-testing reason>` in the Basic Example. Since fixed in the fixture |
| Plan | First stopped by its own audit gate on that placeholder. Two attempts then crashed in SPEED's provider layer (`plan.sh: line 210: arithmetic syntax error`, `jq: invalid JSON text`) after the provider exited 1; see Observed limits. Then the coverage check found 5 critical gaps, all UI or production-store work in other repositories, and asked whether to add tasks; the answer was no. 8 tasks |
| Verify | 8 of 14 requirements covered on the first pass. After three repair passes, 2 critical issues remained, both owner questions. The repair added tasks 9 and 10, taking the plan to 10 |

A second run of the whole course from the snapshot, on 27 November 2026, used Claude Code as
SPEED's provider and SPEED `8748096` (branch `301`), which adds bug fixes after the pin.
Define and Draft ran through `claude -p`, taking the recommended option on all eight topics.

| Stage | Result |
| --- | --- |
| Orient | 93 tests pass |
| Validate | 8 critical findings and 20 warnings. The decline-reason finding was among them, and Claude confirmed it against the specs with file and line citations |
| Define and Draft | All eight topics decided (D001 to D008). Both tech specs edited (about 270 lines added); the four session records written; no upstream document changed. Asked whether it was ready, the assistant said ready for review, not ready to plan, and listed why |
| Audit, traveler spec | WARN, 4 warnings, no errors. Sizing about 16 tasks |
| Audit, card-testing spec | WARN, 8 warnings, no errors. The placeholder fix holds |
| Plan | First stopped by its audit gate: the audit of the checkout design returned a report that was not valid JSON (one closing brace missing), so the gate saw no verdict. A second `speed plan` passed with 8 tasks and the decomposition gate passed. Run again in a terminal, its coverage check passed with 7 minor gaps and asked nothing. GW-02 expects a step-up in the F2.1 gateway task |
| Verify | 9 of 19 requirements covered and 4 critical issues on the first pass. After three repair passes, 1 critical issue remained, an owner question: analyst declines and expiries carry no reason (gap map A8). The fix agent once left a task file invalid; Verify restored it. No tasks were added |

## Observed limits

- Plan's coverage prompt (`[y/N]`) needs a terminal. The lab guide now says to answer `n`
  for gaps that belong to other repositories.
- Verify's repair can add tasks a class cannot build and take the plan above `max_tasks`.
  The lab guide now asks learners to check added tasks.
- On Codex as provider, SPEED's JSON calls failed until its Codex adapter was fixed locally
  (schema strictness, event-stream output, stdin). Those crashes are provider plumbing, not
  course behavior; a Claude Code run does not use that adapter.
- On a non-Claude provider, Audit treated real TypeScript in braces as unfilled
  placeholders. On Claude, the guide's example run only warned; in the 27 November run, one
  audit inside Plan listed `${bin}:${last4}` as an L1 placeholder but still returned WARN.
- An audit reply can be unreadable JSON, which stops Plan with "Audit gave no pass, warn or
  fail verdict". Running Plan again clears it, and the lab guide's "If you get stuck" table
  says so. A SPEED change that asks the Audit agent a second time before failing is ready
  on workbench (`3bcd89a`) but is not in the pinned build.
- Verify can end FAILED with owner questions left after three repair passes. Both recorded
  runs did. The lab guide now says this is expected and goes into Handoff.

## Not yet run

- Any cohort, and the line numbers quoted in the speaker script.
- A full run at the pinned `a8bde62` with Claude Code. The 27 November run used `8748096`.
