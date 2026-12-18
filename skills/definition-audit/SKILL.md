---
name: definition-audit
description: Self-review a specification, design and test definitions in the current author context; never launch or act as an independent auditor.
---

Use only for a workflow-required or explicitly requested self-audit. Review in
the author's current context; do not delegate or select an independent role.
Read /opt/sdlc/docs/SELF-AUDIT.md and REVIEW.md's definition criteria, with
READING's retained-context reuse. Inspect original candidate evidence rather
than only the authoring summary. Apply REVIEW.md's design and technology
checks to the proposed mechanisms and test tools.
Record evidence for applicable constraints and permissions even on PASS.

Review the whole package:

- For paired definition, apply REVIEW's joint definition criteria to the
  updated Vision, Architecture, work plan and specs in one assessment.
  Return findings and a verdict per ticket, including shared blockers.
- Check the proposed stack for anti-patterns, including test tooling.
  For example, FAIL an unapproved introduction of Node.js even solely
  to run tests. Cite the applicable standard and evidence.
- On the first submitted audit candidate, require the full AC or existing
  requirement authority, traced test descriptors and detailed solution design
  together. FAIL a missing, placeholder or materially incomplete part; do not
  grant a provisional PASS or defer its design to implementation. This
  assessment consumes a definition audit round under REVIEW.md.
- Read the project's established Vision and Architecture, or its named
  equivalents. FAIL outcomes that conflict with purpose, scope or non-goals,
  and designs that conflict with approved boundaries, ownership, technology,
  data or trust flows. Require recorded approval and updated authority for a
  material departure; internal consistency of the ticket is insufficient.

- Requirements are bounded, observable, falsifiable, internally consistent and
  faithful to the authorized outcome. Scope exclusions and edge cases are clear.
- Every requirement has credible, traced verification. Test definitions specify
  actions and observable expectations at the real product boundary; a CLI is
  tested through CLI invocation. No source-grep substitutes for behaviour.
  Check the evidence basis and proof limits of external contracts, doubles,
  and real-system tests. A material unknown that determines design or an
  expected result cannot be handed to an unattended builder as a guess.
- For a D fix, verify that the reported failure violates cited, existing
  requirement authority. Reject new AC headings, new product behaviour or
  tests whose expected result depends on an unapproved requirement in the D
  ticket. A missing requirement needs separate W definition.
- Solution design resolves significant responsibilities, interfaces and data
  contracts, state and transitions, essential mechanisms, failure and recovery,
  compatibility, dependencies and security decisions where applicable. Check
  that a builder can follow the written after-state without inventing those
  decisions; leave only routine coding choices open. It fits project
  architecture without unnecessary machinery. For any
  proposed new test harness, mock layer or other test architecture, verify the
  proposed design explains why simpler existing facilities are insufficient.
  Record an unjustified addition as a blocking finding, not a future builder
  choice.
- Check scope expansion, over-engineering and template inflation. Optional
  improvements are not blocking findings. Do not invent requirements.
- Apply specification schema, title, Synopsis/detail consistency, traceability,
  annotation resolution and documentation rules. Do not demand execution results
  for tests that are only being defined.
- For paired/emergency retrospective review, assess the recorded authorized
  outcome and actual design; do not invent an advance-approval requirement.

List every concrete blocking finding together with location, violated criterion,
evidence and correction. Remediate within authority, rerun affected checks and
reassess. Record the actual internal method and result under SELF-AUDIT. Refer
human-only decisions to the operator; never waive findings or expand scope.
A current internal PASS supports operator sign-off, not implementation approval.
Record the result in audits.yaml under AUDIT-RECORD.md; never claim independence.
