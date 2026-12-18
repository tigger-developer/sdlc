---
title: Delivery Review Gates
version: 24
last-updated: 2026-12-18
---

# Delivery review gates

This is the delivery agent's gate contract. An explicitly invoked independent
fresh-context auditor stops here and follows `INDEPENDENT-AUDITOR.md`, without loading MAIN
or delivery workflows. Read `READING.md` and reuse retained standards.

## Active invocation policy

Delivery reviews use `definition-audit`, `test-code-audit` and `code-audit`
in the current session through `SELF-AUDIT.md`. These skills perform only
self-audit and never launch a reviewer.
These skills are authorized by a required workflow review or an explicit audit
request, not by their mere availability in a non-SDLC project.

An explicitly requested independent audit uses INDEPENDENT-AUDITOR.md directly,
not one of the self-audit skills. A manual fresh session, an isolated native
sub-agent, or a headless invocation of the selected harness may perform it.
The operator initiates each independent audit directly or requests an agent to
launch that specific audit. Workflow configuration is not standing authority
to incur the additional model cost of independent reviews.

### Unattended profile requiring independence

An operator-initiated independent agent job uses INDEPENDENT-AUDITOR.md
with the specification and frozen candidate evidence. Infrastructure owns
execution. An unattended profile does not authorize automatic scheduling.

When the selected workflow promises independent review, lack of isolation or
review availability leaves that requirement unresolved. Continue other safe work
and bounded recovery; do not silently substitute self-review or report readiness
for human acceptance without the required independent verdict. Internal-review
routes remain available for other profiles. Changing mode requires explicit human
authority and disclosure of the reduced assurance.

### Calling an independent reviewer

Only the caller preparing a specific operator-requested independent review
reads `/opt/sdlc/docs/INDEPENDENT-CALLER.md` before launch. Skip that
procedure for self-audit. The reviewer starts at `INDEPENDENT-AUDITOR.md`.

Read `REVIEW.md` for shared criteria, candidate validity, evidence ownership and
verdict semantics. Read `SELF-AUDIT.md` for internal records, continuation and
review limits. Preserve still-current independent verdicts. Do not repeat
a review merely to change its method.

In a live session, the operator may explicitly request self-audit or independent
external audit and authorize a count reset. REVIEW defines that authority;
AUDIT-RECORD records it without erasing prior cycles or findings.

## Audit rounds and readiness

REVIEW owns the five-round process limit independently for each ticket's define,
write-tests and deliver gates (definition, test-code and delivery-code in existing
records). Supply the current round and preserved history to the auditor; record
assessments durably. Count auditor rejections of incomplete submissions, but not
local checks that prevent submission. No effective PASS after round five means a
hard gate failure and operator alert. Stop autonomous reviews; an explicit
operator-authorized reset permits a new cycle under REVIEW and AUDIT-RECORD.
Infrastructure determines timeouts and bounded recovery, not a larger audit limit.

## Composite gates

| Gate | Candidate and prerequisite | Next otherwise-authorized step |
|---|---|---|
| Definition | Complete specification, design and traced AT/RT/UT/OT definitions; shared definition criteria | Operator sign-off, not implementation |
| Test-code | Written AT/RT package and minimal execution scaffolding; intended RED or justified preservation GREEN; recorded OT/UT state | Implementation within signed-off scope |
| Delivery-code | Production delta, affected tests, settled AT/RT/OT GREEN and required current product docs; UT may be AMBER | Operator validation, not closure |

Apply ARCHITECTURE at all gates. Review a coherent package, not each file or
keystroke. Ordinary author checks are not additional review rounds. Before an
implementation review, read the installed validator's `--help` once and run the
matching readiness check under `ORG-SCHEMA.md`. Readiness refusals and historical
valid FAIL findings are not bypassed. Definition has no execution-readiness gate.

If the approved specification has neither AT nor RT, the definition review must
justify OT/UT evidence; skip test-code but retain delivery-code. Never remove or
reclassify approved tests to evade review. A test-code PASS approves tests only;
old unlabelled implementation rounds are not current-stage evidence.

Normal delivery uses the signed-off definition. Paired work records a skeleton
before code and reviews each coherent increment; emergency work fixes first,
records the durable scope/evidence, then reviews. Both may proceed directly to
delivery-code and consolidate a retrospective definition afterwards. Do not
invent advance definition approval or retrospective pre-build test-code gates.
Required product documentation is current before delivery-code in every route;
the later retrospective specification does not defer it.

## Findings, continuation and human boundaries

Address every finding as a batch: remediate valid findings and substantiate
challenges to incorrect or out-of-scope findings. Reassess changed candidates
and rerun affected checks. Do not expand scope to obtain PASS, split known
findings across rounds, silently waive them or replace a reviewer to evade FAIL.
Refer unresolved disputes or behaviour/design changes outside DELIVERY.md's
Hands-off delivery decision authority to the operator. Apply REVIEW's departure
criteria to permitted logged changes; do not require the auditor to load DELIVERY.
Correct retrospective documentary defects within the existing review allowance without
redesigning the delivered behaviour. Report immediate safety risks promptly.

A recorded current internal PASS under SELF-AUDIT satisfies that exact review
prerequisite, including definition admission to operator review. It is not an
independent external PASS. Continue safe authorized work after it; provider
unavailability alone is not a blocker. Stop for a human-only decision that no
safe reversible assumption resolves, an unremediable mandatory failure or the
applicable review limit. Human sign-off, holds, test evidence, scope, closure
and spike non-merge/non-deployment boundaries remain unchanged.

Only the operator approves definitions, accepts departures, authorizes architectural
or major product changes and closes delivered work. DELIVERY.md permits bounded
minor departures during hands-off delivery pending final operator acceptance.
`BYPASS-GATE-7` waives only advance definition
admission, retaining applicable TDD, delivery review and retrospective evidence.

## Evidence ownership and transport

Self-audit records belong in the locations defined by SELF-AUDIT. Manual
fresh-context findings are returned for recording as a separate manual review,
with actual separation, candidate, evidence and limitations; never relabel them
as author self-review. Managed manual-review records belong beside the spec, never
in parallel Markdown records. Record all methods in `audits.yaml` under
`AUDIT-RECORD.md`. Workflow consumption still checks current
readiness and applicable gate criteria before accepting any result.
An operator-requested manual independent PASS that meets those same criteria
satisfies the review prerequisite. Apply and verify any mechanical conditions
before accepting PROVISIONAL PASS, which requires live operator supervision
confirmed by requester and auditor under REVIEW. Without supervision, the auditor
must return FAIL for a would-be provisional result and the requester must reject
any provisional response as FAIL; it is not permission to progress. Workflow references to internal PASS describe
the default self-review route; they do not require a duplicate self-audit
of an already accepted manual result. No method replaces human sign-off.

`audits.yaml` is the sole canonical audit record for every method. Authorized
self-reviewers or callers write it under `AUDIT-RECORD.md`; independent reviewers
return findings for the caller to record. Never create or continue a parallel
`internal-review.md`, `reviews.md` or independent-review ledger. Link existing
files as immutable history. Preserve prior verdicts and unresolved findings.

# Canary

Append " AUDIT" to the governing delivery canary after reading this contract.
This is not a claim of independent review.

## Document history

This revision separates independent review, author self-audit and delivery-only
responsibilities. Earlier rules remain in their canonical owners and Git history.

Shared safeguards reside in REVIEW and SELF-AUDIT. Each reviewer loads
the standards selected for the applicable profile.
