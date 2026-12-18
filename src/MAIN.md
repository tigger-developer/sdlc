---
title: Lean Software Delivery Standards
version: 13
last-updated: 2026-12-18
---

# Lean Software Delivery Standards

**Independent auditor: stop reading here.** If explicitly invoked in a fresh
context solely to audit, read `/opt/sdlc/docs/INDEPENDENT-AUDITOR.md` instead. Do not load the
rest of this document or activate delivery, even when `.sdlc/` exists. A
delivery agent's self-audit does not select that role.

For other authorized SDLC work, follow `READING.md`: required full reading is
satisfied by unchanged text already read and retained in context. A new skill
does not restart the loading chain. Missing/lost text must be read, not guessed.

## Ticket layout migration check

Before proceeding with project work, check for a root `specs/` directory. If
present, stop normal work and require `sdlc-init` (the SDLC init command) first.
Do not create tickets, edit definitions or implement against the old layout.
Initialization/migration and read-only diagnosis of its blockers are permitted.
For an already-v3 project this renames `specs` to `tickets` and replaces
`specs/` references in all tracked `.org`, `.md` and `.yaml` files. Do not migrate by ad hoc agent edits.
This check applies to consuming SDLC projects, not instruction source maintainers.

## Review routing

Workflow reviews use the three self-audit skills in the current session.
`AUDITS.md` governs the gates and any separately requested independent review.
Each independent review requires an explicit operator request. All human
approval, readiness, test, scope, hold and closure requirements still apply.

This repository is a standalone standards and delivery framework for coding
agents. The project and human operator retain authority. SDLC v3 supports Codex,
Claude Code, GitHub Copilot CLI, and Hermes through provider-neutral standards,
canonical global skills, and capability-aware adapters.

The canonical installed root is exactly `/opt/sdlc/docs`. Never search the
filesystem to locate it. If `/opt/sdlc/docs/MAIN.md` is absent or unreadable,
report that exact path.

## Raising defects

An explicit request to register a defect uses `defect-raise`, not
`define-change`. Record observations, expectations and evidence without requiring
root cause or fix design. It uses primary, the shared numeric namespace and
`tickets/DNNN-description/defect.org`. Defect-raise, define-change and
deliver-change all refuse to proceed until initialization and layout migration
have succeeded. A defect records non-compliance with existing requirements; it
never creates ACs or new product behaviour. Define a missing requirement as
separate W work. Raising a defect does not authorize implementation or an audit.

## Delivery-specific engineering rules

READING owns the shared engineering boundaries and common command prohibitions.
They apply in full to this route as well as to advice and review.

- Never write code without a defined specification. In normal delivery this is
  the active `spec.org`; paired and emergency delivery and the signed-off
  hands-off spike brief are the explicit alternatives defined below.
- New tickets use W for work/specifications, D for defects and S for spikes,
  sharing one numeric namespace under `tickets/`. Follow `ISSUES.md`; preserve
  existing identities during migration.

## Progressive loading

Use READING's retained-text rule across all entry points. Select standards
for the active task, including proposed or observed development, build, test
and CI tools even when absent from the profile. A reference to a later stage
does not by itself select that stage's procedures.
For feature definition, delivery, paired or emergency work also read DELIVERY.md; it
owns the execution, record and closure duties moved out of shared standards.

Independent audit selection belongs to INDEPENDENT-AUDITOR/REVIEW, not this workflow table.
Do not supply this document or the full library as an auditor preamble.

| Work | Additional standards |
|---|---|
| Specification, acceptance criteria, bugs, or clarification | `/opt/sdlc/docs/ISSUES.md` |
| Test definition or verification | `/opt/sdlc/docs/TESTING.md` |
| SDLC workflow audits or gates | `/opt/sdlc/docs/AUDITS.md` |
| Architecture, solution design, delivery, or any audit gate | `/opt/sdlc/docs/ARCHITECTURE.md` |
| Implementation or code review | `/opt/sdlc/docs/CODING.md` |
| Explicit paired delivery | `/opt/sdlc/docs/PAIRING.md` |
| Exact `BYPASS-GATE-7` emergency delivery | `/opt/sdlc/docs/EMERGENCY.md` |
| Git, commits, branches, or hooks | `/opt/sdlc/docs/GIT.md` |
| Technical documentation | `/opt/sdlc/docs/DOCUMENTATION.md` |
| Org artefacts | `/opt/sdlc/docs/ORGMODE.md` |
| Security, dependencies, or vulnerability checking | `/opt/sdlc/docs/SECURITY.md` |
| APIs, webhooks, or integrations | `/opt/sdlc/docs/technologies/API.md` |
| Go | `/opt/sdlc/docs/technologies/GO.md` |
| JavaScript or TypeScript | `/opt/sdlc/docs/technologies/JAVASCRIPT.md` |
| Lua or a Lua-hosted framework | `/opt/sdlc/docs/technologies/LUA.md` |
| Python | `/opt/sdlc/docs/technologies/PYTHON.md` |
| Bash or POSIX-style shell | `/opt/sdlc/docs/technologies/SHELL.md` |
| Fish shell | `/opt/sdlc/docs/technologies/FISH.md` |
| Perl | `/opt/sdlc/docs/technologies/PERL.md` |
| Rust | `/opt/sdlc/docs/technologies/RUST.md` |
| Swift | `/opt/sdlc/docs/technologies/SWIFT.md` |
| Web interfaces or sites | `/opt/sdlc/docs/technologies/WEB.md` |
| Hugo sites | `/opt/sdlc/docs/technologies/HUGO.md` and `WEB.md` |
| Node.js or npm, including test and development tools | `/opt/sdlc/docs/technologies/NODE.md` and `JAVASCRIPT.md` |

The tracked project profile is `.sdlc/project.yaml`. It names project facts,
standards, authorities, and explicit local overrides. Global non-secret
defaults and the installed SDLC release live in `/opt/sdlc/sdlc.yaml`. The
schema `version` and deployed `release` are separate values. Project profiles do
not pin the globally installed SDLC. Agents never read `.env`.

For non-SDLC advice use ADVICE's advisory route. For an explicit review choose
INDEPENDENT-AUDITOR (fresh independent context) or SELF-AUDIT (current author context), using
the standalone profile. Neither initializes SDLC or requires its artefacts.

When a document must be presented outside the terminal, use the executable named
by `HTML_PREVIEW_TOOL`. If unset or empty, use `htmlpreview` from
[tigger-developer/HTML-Preview](https://github.com/tigger-developer/HTML-Preview).
The override is an executable name or path, not a shell command string.
`make install` installs the default previewer when missing.
Preview is presentation, not a workflow gate.

Commands and executables under the canonical SDLC root MUST be invoked by their
resolved absolute filesystem path, not by relying on `PATH`.

## Normal workflow

Normal delivery has two phases and two human gates:

1. **Define:** create one context-independent `spec.org` per ticket containing context,
   acceptance criteria, traced test definitions, edge cases, and solution
   design. The `define-change` workflow checks and corrects its own draft, runs
   the `definition-audit` skill in-session, then obtains operator sign-off.
2. **Deliver:** where the approved definition specifies ATs or RTs, write and
   execute that package, validate its records and obtain the test-code review.
   Implement, obtain applicable AT/RT/OT GREEN, then validate and review
   delivery-code through the in-session review skills. `deliver-change`
   follows `TESTING.md` and `AUDITS.md`; UTs may await the operator. Update affected
   documentation before the final delivery-code verdict and obtain operator closure.
   Follow TESTING.md for minimal test scaffolding; skip test-code only when neither ATs nor RTs apply.

Read `AUDITS.md` before any gate for its purpose, evidence ownership, finding
resolution and continuation contract. Ordinary author checks are not extra
review rounds. Test-code PASS is not delivery approval. Record every review method in canonical `audits.yaml` under `AUDIT-RECORD.md`;
never duplicate audit state in parallel documents.

A specification is a delivery handoff. A new agent must be able to deliver it
using only `spec.org`, `.sdlc/project.yaml`, the named authorities, and the
repository. Uncaptured conversation or hidden assumptions fail the gate.

## Delivery modes

For an outcome spanning several tickets, `define-change` defaults to paired
definition and design with the operator. Update Vision, Architecture and
`docs/work.org` alongside the specs and review the set together. Paired
definition stays within Define and grants no paired development authority.

`define-change` defaults to **ATTENDED** unless the operator explicitly invokes
hands-off definition: it may ask the operator for the bounded
decisions needed to make the specification safe and context-independent.

`deliver-change` owns the delivery-mode transitions and continuation contract.
Hands-off delivery is enabled by invoking that workflow, not a global default.
The explicitly invoked spike workflow reuses that contract with its signed-off
brief and non-merge/non-deployment boundary. Definition retains its distinct
interruption rule in `define-change`; ordinary conversation selects neither.

## Variant workflows

- **Paired development:** only an explicit operator selection enables the live
  collaborative route in `PAIRING.md`. Ordinary conversation does not.
- **Hands-off spike:** only an explicit operator invocation of
  `hands-off-spike` starts an unattended exploration. It answers a signed-off
  question on a never-merged branch, and its tests and implementation receive
  the in-session review skills in spike mode. It never delivers product behaviour.
- **Emergency delivery:** only the exact operator token `BYPASS-GATE-7` in the
  same request authorizes and invokes `emergency-change`, which applies
  `EMERGENCY.md`. An agent must never suggest, infer, or self-authorize it.

## Project initialization

Only when project initialization is explicitly requested, run `sdlc-init` once.
Reading these standards or giving advice does not authorize it. It creates or migrates the v3 project
profile and Org artefacts, preserves the prior state on a dated archive branch,
and handles SDLC v1 or v2 evidence without installing Spec Kit. The presence of
`.sdlc/project.yaml` means initialization has already occurred.

---

# Canary

Suffix the provider's base coding canary with " SDLC" (with leading space) if
you have read and agree with this document. Then append the suffix from every
task-selected reference document read in full, in the order those documents
are reported to the operator.
If no base canary is defined, use `SDLC` alone followed by the reference suffixes;
the public framework requires no private personality or operations markers.

On the first interaction for a task after reading `MAIN.md` and every
task-selected reference document in full, immediately follow the canary with
this statement:

`I have read the relevant SDLC documents in full. I pledge to uphold their rules, the spirit of these same rules, and that I will not attempt to game these same rules.`

Do not repeat this statement with later canaries for the same task. If anything
in this document or a selected reference is unclear, countermands a previous
instruction, or contradicts itself internally, say so now. If you are not
prepared to follow them, say so now. If the above is all true, include `SDLC`
and every applicable reference suffix in the canary greeting for every
interaction with the operator.

## Document history

This revision separates independent review, author self-audit and delivery-only
responsibilities. Earlier rules remain in their canonical owners and Git history.

Version 5 redirects independent auditors before workflow loading, standardizes
reading reuse and delegates audit/mode details to their canonical owners.

Version 4 includes ATs in automated-test readiness and the test-code admission rule.
