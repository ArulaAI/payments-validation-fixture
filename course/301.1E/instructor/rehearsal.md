# 301.1E rehearsal record

Pinned SPEED source: `ea31dfd` (`a8bde62` until 30 November 2026) (see [SPEED version](../../README.md#speed-version)).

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

A third run of the whole course from the snapshot, on 29 November 2026, used Claude Code
2.1.322 as SPEED's provider and SPEED `ea31dfd`. That is `3bcd89a` (branch `301`, which adds
the Audit retry) plus a change that reports Validate's gaps as a count without "Validation
FAILED". Every command was typed as the lab guide gives it. Define and Draft ran through
`claude -p` in one resumed conversation of 14 turns.

| Stage | Result |
| --- | --- |
| Orient | 93 tests pass |
| Validate | 3m17s. 12 critical findings and 20 warnings; four were about `specs/product/payments.md`. The decline-reason finding was among them, and Claude confirmed it with file and line citations |
| Define and Draft | About 22 minutes. Topics 1 and 3 to 8 decided and applied to both tech specs (239 lines added, 92 removed); the four session records written; no other file changed. Topic 2 was not applied: the answer named no preferred option, and the assistant asked for one instead of choosing. Asked whether it was ready, it said ready for review, not ready to plan |
| Audit, traveler spec | WARN, 5 warnings, no errors, 48s. Sizing suggested phasing (about 14 tasks) |
| Audit, card-testing spec | WARN, 3 warnings, no errors, 49s |
| Plan | The first attempt hung for 55 minutes: the laptop went to idle sleep on battery and the provider stream died without an error. Rerun with sleep prevented, it took 8m26s, reused the cached Guardian result, asked nothing at the coverage prompt (7 minor gaps), and produced 8 tasks. The decomposition gate passed. Gateway tasks 5 and 8 both mention `travellerTelevision`, and task 8 depends on task 5. Seven cross-cutting concerns; the topic 1 rule was not one of them |
| Verify | 14 minutes. First pass: 11 of 21 requirements covered, 2 critical. After three repair passes, 1 critical issue remained, and it was a plan defect, not an owner question: task 4 keeps the full card number in replica memory beyond the 10-minute limit. FAILED, exit 1. The fix agent edited seven task files and added none. Whether a `CARD_VELOCITY` decline must carry a reason was raised for the owner along the way |

On 29 and 30 November a trainer also ran the course interactively in Claude Code from the
same snapshot. Define reached five of the eight topics in the session. Audit returned WARN
for both specs. Plan produced 8 tasks. Verify PASSED after automatic repairs, leaving three
items for owners: timeout enforcement, production scheduling, and the velocity decline
reason.

On 30 November a new Claude Code conversation in the 29 November fixture ran
`/author-tech-spec adaptive-auth resume`. It checked every input against the saved
checksums, reported no change, and continued at the one open question (topic 2). It made
no edits.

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
  says so. A SPEED change that asks the Audit agent a second time before failing is on
  workbench branch `301` (`3bcd89a`) but is not in the pinned build.
- Verify can end FAILED after three repair passes. On 18 and 27 November what remained
  were owner questions; on 29 November it was a plan defect (task 4 holds the card number
  too long). The lab guide now asks learners to sort each remaining issue into one or the
  other and carry it into Handoff.
- Verify repaired the plan in every Claude Code run, and on 29 November the command took
  14 minutes against a 10-minute slot. The lab guide now has learners read the first
  report while the repair runs.
- A laptop that sleeps stops Plan without an error. SPEED's timeout uses a clock that
  does not count sleep, so it never fires. The lab guide now asks for a charger and
  `caffeinate -i`, and its "If you get stuck" table covers a silent Plan.
- A `speed()` function in a shell profile hides the course build. `command -v speed`
  then prints only `speed`, so the lab guide checks with `type speed`.
- Topic 2 needs the learner to name a preferred option. The assistant does not choose
  one for them.
- The topic 1 rule did not reach `cross_cutting_concerns.json` on 29 November. The lab
  guide already asks learners to note what is there instead.

## Not yet run

- Any cohort, and the line numbers quoted in the speaker script.
- A full run at `a8bde62`, the pin before 30 November. The 29 November run used `ea31dfd`,
  which is now the pin.
- The whole interview and resume on Codex.
