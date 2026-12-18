---
name: project-architecture-audit
description: Manually review an established project's Vision and Architecture against its actual boundaries and selected standards; report findings without changing the project.
---

Use only on an explicit operator request. This is a read-only review of the
project foundation, not a feature definition or a managed ticket gate. It may
run in the current context, but must not claim independence unless the operator
separately starts a fresh, isolated review with that mandate. Do not launch an
auditor, edit the candidate, amend a ticket, or grant project approval.

Follow `/opt/sdlc/docs/READING.md` and its retained-context reuse rule. Read
`/opt/sdlc/docs/ARCHITECTURE.md`, `DOCUMENTATION.md`, `SECURITY.md`, and the
selected technology and domain standards. Read the project's profile and
current `docs/VISION.md` and `docs/ARCHITECTURE.md`, or the equivalent
authorities it names. Consult the project's approved decisions, relevant
integration or infrastructure contracts, and representative implementation
evidence needed to test architectural claims. Treat implementation as evidence
of the current state, not authority to change the intended design. If an
authority or essential evidence is unavailable, state the limitation and do
not award an unsupported PASS.

Assess the foundation as a coherent whole:

- Vision identifies purpose, users or consumers, intended outcomes, scope,
  non-goals and material constraints without smuggling in feature-level ACs.
- Architecture fits that Vision and the project profile. Its component,
  ownership and deployment boundaries are explicit, including contracts with
  other projects and services. A documented departure has the required
  operator authority; a ticket or implementation does not silently amend the
  foundation.
- Check actual and proposed tooling, including test and CI commands, against
  project exclusions, technology-specific anti-patterns and required approvals.
  Technology choices, dependencies and integration contracts must meet actual
  needs and comply with applicable standards. Identify unsupported
  external assumptions rather than treating a simulation as proof.
- Data and state ownership, trust and privilege boundaries, sensitive-data
  handling, failure and recovery, compatibility and operational constraints
  are sufficiently defined where the project needs them. Assess security and
  safety proportionately to the consequences of failure.
- The documents describe the actual supported system or clearly distinguish
  approved target state, current state and planned transitions. Compare
  material claims with representative code, configuration and observed
  evidence; do not infer a full implementation audit from a small sample.
- The design remains simple and maintainable. Identify concrete unnecessary
  machinery or contradictory ownership, not aesthetic preferences or
  speculative future improvements.

Return the reviewed document revisions, scope, standards, evidence and
limitations. Give every blocking finding a location, violated authority or
demonstrated defect, supporting evidence and required correction. Separate
optional improvements and human decisions. PASS requires sufficient evidence
and no unresolved blocking finding; otherwise report FAIL, including missing
authorities or material evidence gaps. A PASS is a review result for the stated
revision and scope, not operator sign-off, ticket approval, code-review PASS,
merge or deployment authority. Do not create an `audits.yaml` ticket gate or
apply REVIEW.md's five-round ticket limit to this standalone review. Write a
review record only if the operator separately authorizes a location and write.
