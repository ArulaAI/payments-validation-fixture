# 301.1E trainer brief

Handoff date: 12 October 2026. Repository: `ArulaAI/payments-validation-fixture`, branch
`course/301e`.

Teach **Define, Audit, Plan** in 120 minutes. Engineers take F2 adaptive authorization from
its upstream documents and code to reviewed technical specs and a verified plan. Nothing is
built.

The feature is **all of F2 adaptive authorization**: F2.1 genuine travelers and F2.2
cross-merchant card testing, including their shared gateway and bank-confirmation contracts.
Define is the main teaching block: engineers turn supplied PRDs, design and architecture into
reviewed technical specifications.

## Pickup order

| Resource | Use |
| --- | --- |
| [Framework](framework.md) | The loop, the stages, the agents and what SPEED grounds itself on |
| [Speaker script](speaker-script.md) | Presenter wording, commands, prompts and checkpoints |
| [Lab guide](../learner/lab-action-guide.md) | The learners' commands and checklists |
| [Facilitator gap map](facilitator-gap-map.md) | The answer key: every gap in the upstream documents and its owner |
| [Facilitator guide](facilitator-guide.md) | Stage keys, interventions, grading and the recovery walkthrough for one held payment |
| [Assessment](assessment.md) | Individual packets and rubric |
| [Rehearsal](rehearsal.md) | What the recorded run did and what is still unchecked |
| [SPEED reference](../learner/speed-reference.md) | The commands, and which course requirements the pinned SPEED build meets |
| [Input manifest](../../../.agents/skills/author-tech-spec/references/input-manifest.md) | Required learner inputs, existing RFC drafts and template discovery |
| [Authoring workflow](../../../.agents/skills/author-tech-spec/references/authoring-workflow.md) | Interview, decisions, reviewed edits, coverage and resume behavior |
| [Specification index](../../../specs/README.md) | Product, design, architecture, implementation boundaries and both tech drafts |
| [Overview PDF](../overview.pdf) | One page per section |

The framework and facilitator gap map are background material. Verify their claims
against current sources; the RFC folder already contains drafts. Keep facilitator answer
keys out of the authoring inputs.

## What learners start from

The snapshot, [`../snapshot/fixture.bundle`](../snapshot/fixture.bundle), holds the seven
upstream documents, the code and its 93 tests, the two draft tech specs and the authoring
skill. See the [course README](../README.md). The held-payment checkout finding is one
Validate example.

## Before class

1. Open the repository root with the IDE on the left and the native harness TUI on the
   right, approximately 50/50. Follow the script's preparation and evidence steps.
2. Start `codex` or `claude` in a repository-root shell. Inside that harness, invoke
   `$author-tech-spec adaptive-auth` or `/author-tech-spec adaptive-auth`, respectively.
   Both load shared references; no hooks are required.
3. Existing local sessions save `session.md`, `questions.md`, `decisions.md` and
   `coverage.md` under `.speed/authoring/adaptive-auth/`. Add `resume` to the invocation to
   continue. These ignored records and historical reports do **not** come with a fresh
   clone; a fresh invocation creates its own authoring records.
4. If you rehearse on your own machine, delete or move your own
   `.speed/authoring/adaptive-auth/` before class, or the skill resumes your session
   instead of starting fresh. On resume it rechecks the recorded digests of every input
   and reopens any question whose sources changed.
5. Run `type speed`: it must print a path, not "shell function". Run `claude auth status`;
   if the sign-in ends during the course dates, run `claude auth login` first. Keep the
   laptop on its charger with sleep prevented (`caffeinate -i` on a Mac): a laptop that
   sleeps during Plan hangs it without an error.
6. Check that the trainer's `speed` is the pinned build. It plans the whole feature with
   `speed plan --feature adaptive-auth`, and Verify checks the plan against the same
   documents. Audit still takes one spec file per run.

## Timing

The slots are Orient 6, Validate 12, Define and Draft 33, Audit 13, Plan 15, Verify 10,
Handoff 10 and Close 5 minutes, with introductions and transitions inside the 120. Plan
takes about 10 minutes (8.5 in the 29 November run). Let it finish. Verify's first report
appears after about 2 minutes, but its repair passes took the whole command to 14 minutes on
29 November, beyond its 10-minute slot. Teach from the first report while the repair runs.

The script, skills and static document checks are complete. The recorded runs are in
[rehearsal.md](rehearsal.md). The 29 November run used Claude Code end to end: the whole
interview, accepted RFC edits, Audit, Plan and Verify. A resume in a new conversation was
checked on 30 November. The Codex route has not been rehearsed that far.

The assessment packet is handed out at the close and completed after class.

## Boundaries

Stop at the reviewed plan or an explicit blocked handoff; task execution belongs to the next
course. Product, Design, Risk and Legal decisions remain with their owners. Keep any F2.2
requirement Verify reports as partial or missing in the handoff.
