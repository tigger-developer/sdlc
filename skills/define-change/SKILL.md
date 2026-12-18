---
name: define-change
description: Define a change or pair with the operator on a multi-ticket outcome and design through definition audit and sign-off.
---

## Initialization prerequisite

Before creating or editing any ticket or candidate, require a readable
`.sdlc/project.yaml` declaring version 3 and no project-root `specs/`
directory. If either condition fails, stop this skill and tell the operator to
run `sdlc-init` from the project root. Do not allocate an ID, edit a record,
start a review or write code until initialization/migration succeeds. Do not
work around the check, migrate by hand or infer permission to invoke the
initializer. Recheck the profile and layout before resuming.


Follow `/opt/sdlc/docs/READING.md`; reuse required documents already read in
full, unchanged and retained in context. A skill transition does not reload them.

Read `/opt/sdlc/docs/MAIN.md`, `ISSUES.md`, `TESTING.md`, `CODING.md`,
`ARCHITECTURE.md`, `GIT.md`, `DOCUMENTATION.md`, and `ORGMODE.md`, then the project
profile and its selected standards and authorities. Read the project's
`docs/VISION.md` and `docs/ARCHITECTURE.md` when established, or the equivalents
named by its profile, before drafting. Resolve any conflict with their scope,
non-goals or approved architecture before submitting the definition for audit;
record and obtain required approval for a material departure rather than
silently overriding those authorities.

Work on the project's recorded primary branch under `GIT.md` and
`DELIVERY.md`. Do not create a feature branch during definition. Primary's
`docs/work.org` is the ticket authority; synchronize it and publish a minimal
reservation under `DELIVERY.md` before treating a number as allocated. Record,
review and publish the definition on primary. Branching for code belongs to
admitted delivery, not ticket creation.

Definition defaults to **ATTENDED**. Ask the bounded clarification questions
required to make the specification safe and context-independent. If the
operator explicitly invokes **HANDS-OFF** definition mode, declare that mode
and assume the operator is unavailable for the remainder of the definition
window. In that mode, make sensible, reversible assumptions to keep the work
moving and record each one in the specification's decision log; do not stop for
routine status, incidental uncertainty, or approval requests. Stop only for a
genuine blocker, an unsafe or unauthorized action, the configured audit limit,
or a decision that cannot be made safely from the available evidence. An
ordinary progress report is not a handback. Any interruption or operator
response returns the skill to ATTENDED until HANDS-OFF is explicitly invoked
again.

For the first cut of a shared outcome spanning multiple tickets, default to
**paired definition**. Also use it on explicit request for a single change.
Read `/opt/sdlc/skills/define-change/references/paired-definition.md` for
that route only. Follow its discovery and design steps before allocating
tickets, then apply the rules below per ticket with one joint review and
sign-off presentation. Explicit HANDS-OFF may elaborate settled decisions
but cannot supply missing operator decisions or claim paired participation.

For an ordinary single change, ask no more than three concise free-form
questions needed to define product scope. If operator direction raises
unresolved test or design choices, ask no
more than three additional questions for each affected area. Do not use
multiple-choice UI.

For each new ticket, reserve the next shared numeric ID on primary under
`DELIVERY.md`, using W for a new work item. Reuse a defect's D identity and its existing ticket
directory when defining its fix. Create `tickets/WNNN-descriptor/spec.org` for
new W work or add `spec.org` beside the existing D ticket's `defect.org`, from
`/opt/sdlc/docs/templates/v3/spec.org`. Include context, falsifiable acceptance
criteria for W work, traced AT/RT/UT/OT test definitions (including at least one
meaningful UT under TESTING.md), edge cases, solution design,
mandatory security impact, and a context-independent delivery handoff. Apply
`/opt/sdlc/docs/ORG-SCHEMA.md`: every AC carries `:ac:` and every test `:testdef:`.
For a D fix, cite the existing requirement or approved AC that the observed
behaviour violates. Keep the template's Acceptance Criteria section as links to
that authority, removing its example AC heading; do not define any AC in the D
ticket. If the desired behaviour lacks an existing requirement, define it as
separate W work linked to the defect, not as a new requirement in the D fix.
Create `validation.org` by delivery admission; do not invent execution states
in definition. Record reviews in `audits.yaml` under `AUDIT-RECORD.md`;
do not create parallel audit documents. Add or update the descriptive work item in `docs/work.org`. Apply the
change-specific title, Org hierarchy, description-list, and semantic-emphasis
requirements in `ISSUES.md`; generic titles and visually unscannable drafts are
not ready for audit.

Finish all three definition components before submitting the **first** audit
candidate: complete ACs for W work (or cited existing authority for a D fix),
traced test descriptors with actions and observable expected results, and a
detailed solution design. The design must make significant implementation
decisions and after-state contracts explicit enough for a delivery agent to
write test code and implement without reconstructing the author's reasoning.
Resolve material ambiguity before audit; do not use audit rounds to develop an
outline into a design. Test descriptors are part of the signed-off definition;
executable test code is written in the separate delivery step. Keep design
detail proportional to the change and leave routine coding choices to delivery.
Walk each material flow through the proposed solution under ARCHITECTURE.md.
Check the relevant technology standards for prohibited patterns and permissions,
including the intended test runner, before submitting the candidate.

Identify affected documentation in Delivery Handoff. Where neither AT nor RT is justified,
record why OT/UT evidence suffices for definition review; this permits delivery
to skip test-code review, not to omit the final delivery-code gate.
For integration-heavy work, record the ownership and verified contract behind
each automated test and the limits of its evidence. Resolve material unknown
service, host, or device behaviour with authorized bounded observation or a
separate spike before calling the specification builder-ready. If it cannot be
resolved, retain the blocker and do not invent a service simulation or obtain
sign-off for an unsupported expected result.

When annotations are present, apply the annotation-review contract in `ISSUES.md`
before audit or sign-off. Reconcile feedback as a batch, retain unresolved items,
and move resolved annotations with their dispositions to `feedback.yaml` before
removing them from the specification. Only the agent edits the specification body;
a question is not an instruction. Include the feedback log as audit evidence when
present. No annotation records, even resolved or empty ones, may remain at the gate.

Copy the template's `#+SCHEMA:` version. Keep `Synopsis` distinct from the
change-specific `#+TITLE:`, with its eight level-two categories and short bullets.
Its summary must accurately and completely represent the detail below
its section break. Load `/opt/sdlc/skills/definition-audit/SKILL.md` and conduct
the composite review internally in this session. Address **every** finding as a batch:
remediate valid findings and challenge incorrect or out-of-scope findings with
evidence under `/opt/sdlc/docs/AUDITS.md`. Raise doubtful or unresolved disputes
to the operator; never silently waive findings or expand scope to obtain a PASS.
Do not launch an external reviewer.

After current internal PASS is recorded in `audits.yaml`, move the work
item to `REVIEW`. Self-review requires no external verdict; an explicitly requested independent
review uses the same canonical record with its actual method.
Never copy the verdict into
spec metadata. Open the specification with the previewer selected by `MAIN.md`
and return it for operator sign-off. Preview is presentation, not a gate. After
explicit sign-off, record `APPROVED YYYY-MM-DD` in `OPERATOR_SIGNOFF`, adding scope
only where approval is limited; follow `DOCUMENTATION.md`, not conversation narration.
Move its work item to `ACTIVE` unless the operator explicitly defers delivery;
retain `REVIEW` and the hold in that case. Design approval never lifts a hold.
Do not implement code.

Review orchestration and evidence ownership follow `AUDITS.md`; current-session
review uses `SELF-AUDIT.md`. No external call or new reviewer is authorized.
