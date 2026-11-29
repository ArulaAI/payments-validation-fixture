# 301.1E facilitator guide

Private teaching guidance. Keep this file and [facilitator-gap-map.md](facilitator-gap-map.md)
out of learner repositories and agent context.

## What to protect

The upstream documents read the way such documents usually get written. Never tell learners
the gaps were planted; they were not. The course cares that engineers find each gap, send it
to the right owner, and keep the tech spec honest about what is still open. Nothing is built
today: if a learner starts `speed run`, stop it.

## Stage keys

| Stage | A good answer |
| --- | --- |
| 1 Orient | 93 tests pass. Explains that GW-02 expects the traveler to be declined and GW-05 expects the attack to be approved, and names the two rules in `src/risk/rules.ts` behind them |
| 2 Validate | Reaches one verdict on the decline-reason finding (confirmed, partly confirmed or refuted) with file and line citations, and skips findings about `specs/product/payments.md` |
| 3 Define and Draft | Each topic written as `decided: … \| open: … → owner`. Topic 1: checkout may only cancel; the bank result comes only from our side. No edits to another team's document |
| 4 Audit | Reads status and findings together. Decides one finding as a correction, an owner, or no action. Does not split a spec because sizing suggested it |
| 5 Plan | Answers `n` at the coverage prompt when the gaps belong to other repositories (the prompt may not appear). Finds GW-02's new expectation in a Gateway task. Checks whether the topic 1 rule is among the cross-cutting concerns; in the 29 November run it was not, and noting what is there instead is a full answer |
| 6 Verify | Explains why "all requirements covered" and "8 of 14 covered" disagree. Reads the repair diff, including any tasks Verify added. Verify can run 15 minutes when it repairs; learners read the first report while the repair runs |
| 7 Handoff | States what was verified and for which scope, what waits, and who decides each waiting item |

## Interventions

| Learner behavior | Response |
| --- | --- |
| Treats a Validate finding as fact | Ask for the file and line that support it |
| Decides a policy question in the tech spec | Return it to its owner; record it as open with a default |
| Accepts an edit without reading the diff | Ask what changed in both specs |
| Splits a spec because Audit suggested it | Ask whether sizing changes what Plan needs |
| Reads Verify's pass as complete coverage | Ask which requirement is partial |

## Grading

Use the [assessment](assessment.md) rubric. A decision without a cited source earns no
evidence credit. An owner question routed to the right owner with a default earns full credit.

## Recovery: one payment, one unresolved decision

Recovery starts with an engineer checking a finding against the current sources.
If the answer needs a business or design decision, a human owner supplies that answer.
The agent then drafts the correction, the engineer reviews it, and the relevant checks
run again. This example concerns specification and plan recovery before implementation.

### The concrete example

A traveler buys a £2,499 television. In the proposed F2.1 flow, the risk assessment
holds the payment for review. An analyst later declines it, so the payment is voided.
**How does the shop learn the decision and explain it to the customer?**

The current sources establish:

- The [PRD's ST4 and borderline-payment flow](../../../specs/product/adaptive-auth/1-high-value-traveller.md)
  require analyst review. ST3 asks for a plain-language decline explanation.
- [Checkout design v1.2, Held State](../../../specs/design/adaptive-auth/1-checkout-challenge.md)
  already defines `held` and the message “We're checking this payment. The shop will
  confirm your order.” The old finding that this screen is missing is resolved in
  these documents.
- The [F2.1 RFC, API Surface](../../../specs/tech/adaptive-auth/1-high-value-traveller.md)
  sends `holdExpired` on expiry, but sends no webhook for an analyst approval or decline.
- That RFC's **Unresolved Question 6** assigns the notification decision to Product,
  merchant experience and Legal. It blocks **review-queue cutover**, while independent
  build work can continue. The RFC currently describes the merchant learning the
  outcome through capture or the payment's voided status.

This is a documented open decision. It is not evidence that an implementation was run
or that a fresh Validator discovered the problem.

### Follow the recovery

```mermaid
flowchart TD
    A[Harness identifies a question or finding] --> B[Engineer checks the current sources]
    B --> C{Does a decision remain open?}
    C -->|Already resolved| D[Engineer closes the stale finding with evidence]
    C -->|Yes: notification policy| E[Product, merchant experience and Legal decide]
    E -->|Answer pending| F[Record owner and cutover blocker; continue independent work]
    F -->|Owner answers| E
    E -->|Answer recorded| G[Agent proposes the RFC correction]
    G --> H[Engineer reviews and approves the diff]
    H --> I[Audit the changed specs and regenerate the affected plan]
    I --> J[Verify checks the new plan; engineer reviews repairs and scope]
    J -->|Question still open| B
    J -->|Ready for stated scope| K[Engineer accepts the handoff]
```

| Step | Human action | Harness or SPEED action | Result to inspect |
|---|---|---|---|
| 1. Check the finding | Engineer reads the held state, webhook contract and Question 6. Closes the older missing-screen claim as resolved. | Cite the current passages and distinguish the resolved screen issue from the open notification decision. | A specific owner question: what communication follows an analyst decision? |
| 2. Decide the behavior | Product and merchant experience decide whether to add a decision notification, its trigger and recipient. Legal decides permitted reasons. Design/CX reviews customer-facing wording if it changes. | Present options and consequences; record the owner's answer and rationale. | A recorded decision, or an owner request with a cutover blocker. |
| 3. Draft the correction | Engineer translates the accepted decision into a technical contract. | Propose focused RFC edits covering the event, payload, delivery behavior and acceptance criteria, if the decision requires them. | A proposed diff linked to the owner decision. |
| 4. Accept the text | Engineer reads the actual diff, checks both RFCs' shared contracts and approves the wording. Upstream owners approve changes to their documents. | Apply approved edits and update decisions and coverage. | Reviewed spec changes; unresolved dependencies remain visible. |
| 5. Rebuild the plan | Engineer runs affected Audit and Plan, then checks the resulting task and dependencies. | Audit the edited sources and generate tasks from the revised contract. | A task for the decided notification behavior, where in scope, with an observable acceptance criterion. |
| 6. Check and hand off | Engineer reviews Verify's report, any task-file changes and the exact covered scope. Accept the stated scope only when its blockers are resolved. | Verify coverage; mechanically repair task records when appropriate and recheck. | A reviewed plan or an explicit blocked handoff. |

### What an answer would change

For illustration, consider this **unapproved teaching proposal**:

> Notify the merchant after an analyst declines a held payment, using an allowlisted
> reason identifier. The merchant owns presenting the agreed message to the customer.

If the owners accept that proposal, engineering would specify the decision event and
payload, recipient, duplicate handling, delivery failures and tests. One acceptance
criterion would check that an analyst decline voids the payment and produces the
agreed merchant notification. The actual timing, permitted reasons and delivery
guarantees still need decisions; this brief supplies no approved values.

If the owners retain the current polling/capture-based behavior, record that decision
and make the design and acceptance criteria explicit. Recovery does not require adding
a webhook. It requires settling the question and keeping specs and tasks consistent.

Until the owners answer, Question 6 remains open. Continue independent authoring and
build preparation; keep the review-queue cutover blocked. The engineer does not approve
Product or Legal policy on their behalf.

### What the engineer says to the harness

```text
Use the current checkout design and F2.1 RFC. The held screen already exists; close
that old missing-screen finding with source evidence. Investigate Unresolved Question 6:
after an analyst declines a held payment, how does the merchant learn the decision?
Show the current behavior and owner options. Record Product, merchant-experience and
Legal decisions as pending until answered. Propose RFC diffs only from recorded decisions;
wait for my review of the wording. Keep independent work moving and cutover blockers visible.
```

### Two other recovery routes

- **The spec is clear; only the task is wrong.** Review and correct the task, then
  Verify again. There is no new Product decision to obtain. The pinned `speed verify`
  can edit mechanical task errors automatically; the engineer reviews its actual diff
  afterward. It is not an enforced approval-before-every-task-edit workflow.
- **The command or provider failed.** Preserve its output, investigate the command or
  response failure and rerun that command once addressed. A transport or parsing failure
  does not justify changing payment policy.

The pinned SPEED build plans and verifies both RFCs together with `--feature`. Record any
F2.2 requirement Verify reports as partial or missing; this worked F2.1 recovery does not
establish an implementation pass.
