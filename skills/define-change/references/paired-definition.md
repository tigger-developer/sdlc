---
title: Paired definition and design
version: 1
last-updated: 2026-12-18
---

# Paired definition and design

Use this attended part of `define-change` for the first definition of a
shared outcome spanning several tickets, or when the operator requests it.
Stay on primary. This route authorizes definition only. Keep the normal
initialization, reservation, change control and approval rules.

## Discover the outcome together

Start with a concrete journey. Who needs what, where does the current
experience fail, what must the first usable release achieve and what must
it exclude? Walk through a failure case and ask what the operator would
observe in a successful rehearsal. Offer a specific interpretation for
correction. Ask only the next unresolved questions, up to three at a time.

- **Greenfield:** develop Vision and Architecture with the operator under
  `/opt/sdlc/skills/define-project-foundation/SKILL.md`. Obtain foundation
  sign-off before deriving feature specifications. Carry the agreed documents
  into the joint review and reconcile both with the resulting ticket set.
- **Brownfield:** apply ISSUES's brownfield context pass. Compare the approved
  baseline, observed behaviour and proposed change. For each shared contract,
  establish what stays, changes or retires, who depends on it and which open
  or approved tickets it affects. Resolve conflicting authorities with the
  operator. Preserve unrelated decisions and human edits. Separate defects
  against existing authority from requests for new behaviour.

Keep one short working brief under a descriptive heading in `docs/work.org`.
Use an ordinary heading without a ticket number or lifecycle keyword. Capture
open choices, constraints and proposed boundaries there while they evolve.
Distinguish proposals from decisions. Discussion, draft revisions and author
checks consume no audit rounds. Do not submit partial candidates.

## Design together before splitting

Follow the journey across component and trust boundaries. Discuss alternatives
where they matter, recommend a mechanism and record the reason for the choice.
Resolve shared interfaces, data ownership, state transitions, compatibility,
migration and recovery, failure behaviour, test boundaries and permitted
tooling. Verify external assumptions. If a separate spike is needed, identify
the question and obtain its own authority. Do not start it from this route.

Update **both** the project's Vision and Architecture alongside the tickets.
Use `docs/VISION.md` and `docs/ARCHITECTURE.md` or their named equivalents.
Where a brownfield authority is missing, agree its scope and location with
the operator and establish it before review.

- Vision records the agreed user outcome, scope, non-goals and relationship
  to the existing product. Where purpose is unchanged, show how the new
  capability fits it.
- Architecture records the shared mechanisms, contracts and constraints.
  Distinguish current operation from the approved target and transition.
  If existing boundaries suffice, document how the solution uses them.

Obtain explicit authority for material changes to the baseline before relying
on them. Preserve superseded decisions and their rationale. Keep feature ACs
in the owning spec. Replace working notes with links to the durable decisions
as they settle, retaining their history. Do not maintain a second plan.

## Derive the tickets

Split where an outcome can be implemented and verified coherently. Reuse
existing tickets when applicable. Reserve each new identity under DELIVERY
before using it. Turn the brief into the linked implementation plan in
`docs/work.org` under ISSUES. Identify the integration sequence, work safe
to run in parallel, and the shared user journey for acceptance.

Apply the normal `define-change` authoring rules to each specification.
Link exact shared contracts and give each builder the detailed local design,
tests and prerequisites needed without this conversation. Check that the
combined work covers the whole journey, including failures between tickets.

## Review and sign off the set

Freeze one identifiable candidate containing both updated authorities, the
work plan, every participating specification and relevant feedback. Run
`definition-audit` once across the set in the current context under REVIEW.
Preserve per-ticket findings, verdicts and round limits. Resolve findings
together and reassess affected tickets and shared boundaries. An independent
review still requires a specific operator request.

Present the reviewed package together with the named passing ticket revisions,
dependencies and holds. One explicit operator decision may sign off the listed
revisions together. Apply the normal sign-off and ledger transitions to each
covered ticket only. Preserve holds. Do not infer consent for other tickets,
implementation, acceptance, merge or closure.

For a later amendment, trace affected contracts and dependants through the
plan. Reconcile both authorities and the plan. Apply normal amendment,
reassessment and renewed sign-off rules to every materially affected spec.
Preserve unaffected evidence with reasons. An edit does not reset a round
allowance.
