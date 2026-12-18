---
title: "SDLC Standards: Design Learnings"
version: 54
last-updated: 2026-12-18
---

# SDLC Standards: Design Learnings

## Shared decisions and observations can serve several tickets

Splitting work before settling shared decisions spreads each amendment
across the ticket set. Develop the journey and design together, keep durable
decisions in Vision and Architecture and link the sequence from the existing
work ledger. A joint review still needs a verdict per ticket. Likewise,
one operator walkthrough can establish several outcomes while leaving an
unobserved one pending.

## A tool can enter the architecture through a test command

A project profile may describe only the production stack. Reviewers need to
trace actual commands as well as manifests and compare them with the approved
baseline. Even a built-in runner can introduce a runtime requiring permission.
A design that omits how tests will run leaves that decision to the builder.

## Review a project foundation separately from feature tickets

Definition audit checks whether one ticket fits the established foundation.
An operator may also need to assess the foundation itself. A separate manual,
read-only audit can examine Vision, Architecture and their evidence without
turning the review into a ticket gate, rewriting approved decisions or
claiming a full implementation audit from a limited code sample.

## Ticket consistency does not establish project alignment

A specification can contain internally consistent ACs, tests and design while
contradicting the project's approved purpose or architecture. Definition audit
must compare it with established Vision and Architecture authorities, treat a
material conflict as blocking, and require authorized changes to those
authorities before accepting a departure.

## Audit the first builder handoff as a complete package

Splitting definition from long-running implementation saves cost only when the
signed-off specification carries the author's resolved decisions. ACs and test
descriptors establish outcomes and evidence; they do not choose component,
interface, state, failure or security design. The first definition audit must
assess all three together and fail an incomplete package, so a less capable
builder does not have to rediscover the design during delivery.

## Testing standards need explicit audit verdicts

A test strategy can prohibit speculative harnesses while an audit still passes
their results unless each review gate checks the actual test architecture.
Definition examines the planned design, test-code examines the written tests and
scaffolding, and delivery-code rechecks the full candidate. RED, GREEN and
validator readiness establish different facts; none justifies an unplanned
framework or an unverified external simulation.

## Establish integration evidence before building a test harness

Test-first delivery works when the expected result has a credible basis. An
unverified external service, host, or device can make a large simulated harness
look rigorous while proving only the simulation's assumptions. Definition must
separate project-owned behaviour from external contract and live-system
behaviour, resolve material uncertainty before builder handoff, and choose
bounded real observation where automation cannot establish the result. Coverage
percentages and duplicate test layers are poor substitutes for evidence at the
boundary that carries the risk.

## Retiring a binary includes its unrelated read-only operations

The old audit harness also resolved native goal limits. Removing its deployed
binary while leaving goal activation dependent on `goal-config` broke hands-off
delivery before implementation. Move still-needed operations to an active
installed command and check skill references when retiring an executable.

## A defect is evidence against existing authority

A defect report records observed non-compliance; it must not become a route for
approving new product behaviour. Its later fix specification can define tests
and design against existing requirements without declaring local ACs. A missing
requirement belongs in a separate linked work item. The validator must allow
that zero-AC D fix shape while leaving judgement about the cited authority to
the author and auditor.

## Review an implementation pattern before it spreads

A final complete-candidate audit can discover a design defect only after it has
been repeated across a large change. Deliberate current-context self-audits at
coherent functional or architectural boundaries expose that risk earlier. Keep
their scope and timing proportional to the actual implementation, and reserve
formal gate verdicts and limited audit rounds for the complete delivery
candidate. Independent reviews incur separate model cost, so each requires its
own explicit operator invocation.

## Markup rules belong to their own formats

Markdown and Org use similar punctuation for different structures and emphasis.
Keep their authoring rules in separate format standards, and distinguish a
source convention that requires renderer conversion from syntax guaranteed by
the format itself.

## A retired executable needs a retirement path

Removing a readiness claim while continuing to build and expose a broken tool
leaves the wrong operational contract in place. Stop packaging retired tools,
remove only installation links with verified ownership, and retain the prior
canonical bytes in the installer rollback record. Independent reviews should
use the current agent invocation contract directly.

## Retired transports are not installation readiness gates

An installer should verify active protections and report failures, but not
print per-harness success claims that imply a live native hook check when it
only exercised the local guard script. Retired transport source may remain as
history, but its executable should not stay packaged without a working,
explicitly supported compatibility contract. Its adapters do not gate current
installation.

## A handover invocation supplies destination authority

When the operator invokes the handover skill, choosing a dated filename in the
project's handover directory is a routine implementation detail. The skill can
select a collision-free name without a separate filename approval while keeping
the note on the recorded primary branch and preserving existing handovers.

## A skill load is not an audit

The delivery workflow must require a deliberate assessment of written tests,
recorded against the exact candidate, before production implementation. A
validator result or reading the audit skill does not satisfy that gate. A FAIL
continues hands-off remediation and re-review within the existing round limit;
only a current, published PASS admits the build step.

## Preserve the established primary checkout during concurrent builds

Keeping the established project directory on its recorded primary branch lets
ticket records and linked project tooling retain a stable checkout. Separate
shallow temporary clones provide isolated implementation branches for concurrent
tickets. The builders publish candidate evidence through serialized updates to
the primary ticket authority, without moving that authority into their clones.
An operator-directed merge uses a separate temporary integration checkout, then
fast-forwards the established checkout after primary is published. Merge
authority does not silently confer deployment, release or closure authority.

## Ticket authority and candidate evidence live on different branches

The primary branch owns ticket status and canonical specification, validation
and audit records throughout delivery. A feature branch owns the implementation
candidate and its raw outputs. The primary records refer to an exact candidate
revision without implying that it has merged. A shallow builder checkout does
not become ticket authority: publish records through a synchronized primary
checkout, and reconcile stale ticket snapshots before integrating code.

## Fresh-process review is an invocation boundary

A selected audit harness can run as a new headless process when an independent
review is authorized. The caller must translate the effective audit tuple to
that CLI's current controls, verify a separate context and read-only access,
and record what actually ran. A headless flag alone does not enforce read-only
tools, and a child process does not by itself prove independent evidence.

## Model preferences belong to the invocation boundary

A skill may advertise a preferred harness, provider, model and reasoning effort,
but loading the skill does not itself switch a running session. Generate global
preferences into installed skill metadata and refresh them on installation;
resolve project overrides and verify actual launch settings when a fresh review
context starts. Record the actual independent review and its invocation in the
canonical audit record.

## Canonical trees and user homes have different ownership boundaries

The canonical installation is a complete versioned instruction set, not a
shared user directory. Stage a fresh tree and replace its contents, retaining
the previous contents for rollback. Preserve operator configuration explicitly.
The root directory under `/opt` remains in place: owning that directory does
not grant permission to rename its entry in root-owned `/opt`.

A short non-atomic activation window is accepted for local installation.
Journalling and adapter snapshots recover failed or interrupted updates; they
do not replace instructions already loaded into a running agent's context.
Housekeeping paths must never become routing paths. Home skill-link inventories
remain scoped to shared discovery directories, where unrelated content exists;
they are no longer needed for canonical skill or document retirement.

## Hook migration must reconcile old and current registrations

Finding the current guard does not establish a valid installation: an older
registration may still execute and fail. Identify known installer-owned command
vectors, migrate them and collapse duplicates. In mixed hook groups, preserve
unrelated handlers and their matchers by giving the global guard its own group.
Exercise old-plus-current configurations and a second installation for every
supported harness. Unknown plugin additions remain conflicts, not permission
to overwrite them.

## Skill retirement requires installed ownership evidence

Source-only synchronization cannot distinguish a removed owned skill from an
unrelated destination addition. Record source fingerprints after installation,
and use that inventory for later retirement. Keep discovery inventories local
to each selected home so bare deployment cannot claim its links and later
provider installs can still retire stale links. Refuse modified retirement
candidates rather than discarding local additions. Unknown pre-inventory
content needs separate provenance review; source absence alone is not ownership.

## Canonical deployment and home adapters are separate responsibilities

A declarative host may own every provider configuration and discovery link.
Bare installation must bypass home inspection and migration during planning,
not merely discard adapter writes after inspection. Share the canonical asset
plan with ordinary installation, omit home operations before they are planned,
and retain post-install verification of canonical content. Global configuration
already under the canonical root can be updated without reading a user's
legacy configuration.

Provider integration assets can belong under the canonical root without
activating a provider. Bare installs supply the generated Goose plugin for
declarative hosts; discovery links and native execution verification remain
host responsibilities. Reuse the normal generator so hook policy cannot drift
between deployment modes.

## First-install choices must read the migration source

The shared root is created before provider selection, but its `sdlc.yaml` is
written later in the install plan. On a first migration, selecting providers
from only the new path asks an unnecessary question despite a legacy
`active-harness` list. Use the old configuration for that selection only while
the new file is absent; once the new file exists, it is authoritative.

## Keep sudo separate from buffered installer input

The installer uses a buffered reader for its own questions. Passing that reader
as `exec.Cmd.Stdin` makes Go copy from the terminal in a separate goroutine;
`Cmd.Wait` can then remain blocked after a passwordless sudo command has exited.
Let sudo use its own terminal authentication route instead of forwarding the
installer's input reader.

## Source skill discovery needs a skill manifest

An abandoned, ignored source directory can contain only `.DS_Store` and empty
subdirectories. Discovering skills by directory name alone makes the installer
try to migrate that directory against a release where it never existed. Include
only directories with a regular `SKILL.md`; skip metadata-only directories and
reject other source content without a skill manifest. Confirmed sudo consent
should be acknowledged before privileged setup begins.

## A managed link path is not ownership evidence

Moving a real skill directory or plugin to Trash before installing a symlink
is safe only when its complete contents match a known SDLC installation.
Confirm an old skill against the recorded release, check plugin structure and
content, and accept only known prior link targets. Extra files or changed
content require manual review, even when the directory name matches a public
skill. Ignore recognized Finder and Explorer metadata files during skill and
plugin comparison, while retaining the old directory in Trash. Keep other
files and directories in the ownership check. Recheck immediately before
replacement because a destination may change after the install plan is printed.

## Shared fixed paths need narrow privilege and explicit adapters

Agent pre-instructions use one absolute SDLC path so path resolution does not
cause extra framework reading on every invocation. A shared `/opt/sdlc` tree
works on workstations and managed builders, while harness discovery still
requires per-user skill-directory and plugin links. Keep personal global
instructions in provider homes. Installation must establish ownership of the
shared root with at most the two approved sudo commands; all framework content
is then installed as the normal user. Existing global YAML must be carried
forward when the canonical configuration path moves.

## Model roles follow work boundaries

Signed-off test definitions belong to definition. Writing executable tests is a
delivery activity that can use a separately selected model from implementation.
An independently invoked test-code job also needs its own harness and provider;
a model setting alone cannot select an executable agent context.
Configuring that model does not by itself create a CI phase boundary or change
the delivery skill's continuation contract.

## Dry run suppresses mutations, not evidence

Sharing step descriptions does not establish shared discovery or validation.
Keep identity resolution, read-only checks and action selection common to dry
run and apply; switch modes at the mutation boundary. Unknown state is not
absence, deferred validation is not a passed check, and successful preparation
is not verified activation. A short illustrative pattern makes the contract
concrete without requiring a framework; its semantics remain authoritative.

## Layout migration is not project reinitialization

Detect an existing v3 profile before legacy migration orchestration. A root
rename needs git mv and reference replacement, not configuration discovery,
ticket reclassification or model calls. Ticket prefixes classify work while
the numeric component stays in one allocation namespace. Keep illustrative
numbers inside example blocks so they are not mistaken for reserved tickets.

## Review records belong to the process, not its executor

Use one structured audit record for self and independent reviews. Preserve method,
candidate and reset provenance so future automation can consume the same contract.
A five-round ceiling stops autonomous loops; explicit operator reset authority
starts a new cycle without deleting history or waiving review criteria. Retiring
a harness must remove its ownership and revival rules from active templates.

## Ticket identity needs one serialized authority

Parallel definitions cannot allocate numbers safely from independent branch
snapshots. A primary-branch reservation must be published before its number is
used as an identity. A rejected push requires renewed allocation checks, not
blind replay. Feature branches isolate implementation; they must not fork the
project's ticket register or silently replace its newer lifecycle state.

## Maintained rules are not maintainer instructions

A rule being edited governs its declared consumers, not the session maintaining
it. Full-SDLC branch policy must not leak into personal instructions or activate
when standalone coding standards are loaded. Maintainer branch choices belong
in repository-local instructions, separate from framework source.

## Branch defaults must agree across phases and configuration

The initializer's feature fallback applies to implementation, not definition.
Definition stays on primary with the canonical ticket register; implementation
branches start from that published baseline. This supersedes the earlier
whole-change branch rule. Explicit current-branch settings remain implementation
overrides; emergency primary-branch work retains its separate authorization.

## Native hook contracts and nested homes

An execution event is not necessarily a policy boundary: Goose's PreToolUse
can block, whereas BeforeShellExecution cannot. Set hook-failure behaviour
explicitly and distinguish local policy tests from native runtime validation.
Provider homes need not be direct children of the user home; resolve shared
assets independently of nested configuration directories.

## Disclosure and verification serve different purposes

Clearly identified recollection can answer an ordinary question without repeated
source reads. It cannot establish successful execution, a test result, approval
or deployment, or authorize an action. Preserve mandatory loading and meaningful
evidence checks while avoiding verification rituals for disclosed recollection.

## Audit limits are process policy

Count candidate assessments, not agent messages. Each ticket and phase has its
own finite allowance, retained across retries and context changes. Rejecting an
unfinished submission must not become free implementation planning. Transport
failures remain distinct from findings and need their own bounded recovery.
Both the requester and auditor enforce live-supervision eligibility for a
provisional result; initiation by a human is not continuing human supervision.

## Independent review is a role, not a transport dependency

An independently invoked agent can own review under the public auditor entry
without the old audit harness. Keep that role contract separate from invocation,
retry, scheduling and host choices. A workflow promising independence must leave
an unavailable review unresolved rather than silently substitute self-review.
Authorization to deliver is distinct from initiation of execution.

## Decision authority follows the execution mode

Hands-off delivery can permit bounded minor departures without permitting changes
in architecture or major product outcomes. Judge their cumulative consequences
against the original approved baseline, not their effort or diff size. Record
blocker evidence and operator disposition rather than rewriting prior approval.
A spike's non-merge branch is not architectural freedom: agree its technology
stack upfront and distinguish packages within it from new ecosystems. Keep these
permissions out of the continuation contract shared by both modes. Reviewers need
assessment criteria, not the author's delivery workflow.

## Review isolation includes transitive instructions

Excluding MAIN from a review package is insufficient when shared testing,
documentation or Git standards still route to delivery actions. Keep technical
criteria available to both author and reviewer; put scheduling, record mutation,
branch operations and closure in an author-only document. Preserve the rules at
their new owner rather than weakening them to reduce context.

Self-review skills should have one role. A fresh reviewer instead receives one
independent entry, original evidence and a bounded task without author history.
The caller owns isolation, invocation limits, remediation and acceptance; the
reviewer owns findings only. A native isolated sub-agent and an external harness
are different invocation routes and need distinct authorization. Context
separation is observable; independence from shared model biases is not promised.

## Select the agent's role before loading its workflow

An independent auditor needs engineering criteria and evidence, not the author's
delivery workflow. Route the explicit fresh-context role before project-marker
checks, and enforce the same boundary in the evidence transport and optional
reference inventory. A warning in MAIN is only a fallback, not the primary route.
Retained contexts from an older broader contract must be replaced; merely
omitting the old documents from the next request does not remove them from context.

Separate substantive criteria, review method, delivery gates and transport.
Self-audit preserves the criteria when independent execution is unavailable,
but must disclose its lack of independence. Share universal safeguards without
requiring the auditor to read delivery orchestration. Reuse unchanged fully read
text rather than restarting every skill's reading chain. Preserve superseded
rules and history outside active paths; measure selected paths, not repository
size, when assessing context cost. These changes do not establish a runtime
speedup without observations from the deployed harnesses.

## Instruction source code is distinct from session authority

A repository maintaining agent instruction sets must distinguish the source
code it deploys from the instructions governing its maintainers. Markdown and
imperative wording do not give source files session authority. Inspecting or
editing instruction source must not activate the workflows described in it.
State this boundary in the project-local instructions so it applies before
source inspection begins.

The governing global instructions are the version deployed to the current
harness's home directory. They may differ from the source under maintenance.
Use instructions already supplied in full, or read the deployed copy there
when missing; do not substitute repository source or reload it as authority.

## Test categories must agree across validation and workflow routing

Recognizing an identifier is only part of supporting a test category. Parsing,
inventory counts, evidence requirements, readiness checks and workflow skip
rules must agree. Automated tests outside the retained regression pack still
require meaningful execution evidence; zero RTs does not mean zero automated
tests. Acceptance criteria are requirement records and must never be counted
as tests. Verify the complete contract through the validator executable.

## Review criteria are separate from reviewer execution

Definition, test-code and implementation reviews need explicit criteria even
when the external execution route is suspended. Focused skills can run in the
author's current session without pretending to provide independence. Route each
workflow step to its skill and record internal evidence; no external failure
is a prerequisite. Keep external protocol documentation clearly suspended so
global instructions cannot accidentally reintroduce calls or recovery waits.

## Auditor availability must not remove review or stall authorized work

When an external auditor terminates without a usable verdict, perform a deliberate
internal review in the current session immediately. Waiting for the operator to
request that review adds a dependency without improving assurance. Record the
internal evidence separately and disclose its lack of independence; do not
fabricate a harness verdict or bypass a valid FAIL, readiness rejection, human
approval or test requirement. Provider repair and reset remain outside caller
authority. The fallback is a workflow policy, not another external model service.

## Audit execution policy is separate from persisted gate state

Every audit route needs the same bounded provider recovery and safe reporting;
only managed gates need persistent budgets and reset. Coupling those decisions
silently weakens standalone and spike reviews. Configuration layers must not
combine a changed harness with an inherited model from another route. Native
error events are not tool operations, and a terminal isolation incident must
survive later metadata. Atomic file replacement and reset generations do not
alone establish one active context owner: claim the next round under the lock,
then reject checkpoints from earlier rounds. Test these boundaries through local
processes and native event doubles rather than relying on a passing broad suite.

## Quiet auditors still need actionable failure reporting

Caller scope restrictions must prohibit auditor repair, not conceal failure
causes. Report safe typed reasons and the next recovery action while keeping raw
responses and provider identities private. Separate a rejected request from an
unavailable route: cooling a provider for a context-limit error penalizes other
work items without making the payload fit. An operator reset must restore
harness eligibility by clearing applicable cooldowns as well as counters and
context. Serialize those changes with generation checks so an obsolete run
cannot restore the state that was reset. Provider quota remains external.

## Preserve provider failure classification across adapters

An adapter must retain the native failure classification before discarding
display output. Otherwise model rejection and quota exhaustion become generic
launch failures and attract futile outer retries. Export only safe structured
metadata, fail closed even if a failed turn contains apparent verdict text,
and give permanent primary errors one distinct fallback opportunity. Keep
native credential exhaustion separate from project-local audit cooldowns;
an audit reset cannot replenish a provider allowance. Model aliases belong to
their native entry point and must not be assumed portable between adapters.

## The journey from v1 to v3

The first SDLC brought engineering rules and a delivery process together. It
helped agents preserve scope, record decisions, test changes, and seek review.
As the rules grew, every session had to carry more instructions, including
material unrelated to the work at hand. The context cost made the discipline
harder to apply consistently.

V2 tested whether Spec Kit could own the workflow while this SDLC supplied
standards and independent review. The integration established useful boundaries:
project rules could be selected rather than copied wholesale, and an agent
should not treat an informal request as authority to write code. In routine
delivery, however, the combined stages and reviews imposed too much time,
context, and cost for the value they added.

V3 kept the useful constraints and changed their shape. A small entry point
routes agents to task-relevant standards. One specification holds requirements,
tests, and solution design. Reviews sit at definition, test, and delivery
boundaries, with deterministic readiness checks and retained auditor context.
Standard, paired, and emergency routes allow different work to receive proportionate
process while preserving human authority.

The sections below record the individual decisions and their evidence.
Current rules live under `src/`.

HTML-Preview began here as a quick Markdown preview script. When the SDLC
adopted Org for its richer document structure, the script grew into a viewer
for both Markdown and Org. Browser annotations then let the operator review
specifications, designs, and architecture in context, placing feedback beside
the material it addressed so an agent could incorporate it into revisions.
That review use reached beyond this SDLC, and the viewer's growing complexity
warranted the separate [HTML-Preview project](https://github.com/tigger-developer/HTML-Preview).

## Privileged tests require operator execution

A test's need for `sudo` determines its classification even when privilege
elevation occurs inside a helper or requires no password. Keep that evidence
as an operator-executed user test rather than embedding privileged execution
in the automated regression pack. The current policy lives in
[`src/TESTING.md`](src/TESTING.md#choose-durable-evidence).

## Avoid field-separator mutation before managing its lifetime

Manual restoration of `IFS` depends on control flow reaching the restoration.
Prefer Bash 5+ record readers and explicit arrays that avoid the mutation.
Where field splitting genuinely requires an exception, command-scoped `read`
assignments or subshell containment preserve the caller's state without a
cleanup step. Automatic containment makes an exception safer; it does not
make mutation the default. The current policy lives in
[`src/technologies/SHELL.md`](src/technologies/SHELL.md#field-separators).

## Classify the tool before interpreting its text

A pre-tool guard once treated a document patch's `command` field as shell input.
Its hand-written tokenizer then read prose and Ruby heredoc data as executable
commands, while missing commands after newlines and inside substitutions.
Classifying the native tool first establishes whether its text is code at all;
parsing actual shell syntax then separates executable nodes from data. A guard
that cannot classify or parse an executable request must fail visibly rather
than silently allow it.

An operator may also need one trusted shell bootstrap to restore an inherited
environment. Exempt the exact operator-owned `~/.envrc` source form, not the
`source` builtin generally. Continue inspecting commands after that source;
the bootstrap's contents are trusted operator configuration and are outside
the submitted command's syntax tree.

## Why the Spec Kit integration ended

V2 was a useful but unsuccessful delivery experiment. Spec Kit offered a
coherent artefact sequence, and the SDLC supplied engineering standards and
independent audits. Together they introduced repeated contexts, overlapping
documents, and review loops for decisions that could be made at fewer
boundaries. Small changes became slow to define and deliver.

This judgement rests on observed work, not on a general objection to Spec Kit
or to audits. The [lean-orchestration record](#lean-orchestration-is-part-of-correctness)
describes routine work taking roughly four times as long, a small script
change producing about 1,400 lines of artefacts and nine audits without
delivery, and a sharp rise in subscription use. V3 kept independent review but
combined the definition decision into one specification and one gate, then
reused the implementation auditor across test and delivery review. The
[decision-boundary lesson](#audit-decision-boundaries-not-every-intermediate-document)
explains the resulting audit topology.

## Reset invalidates ownership rather than guessing liveness

A persisted running flag is not evidence of a live process. Operator reset must
invalidate the selected context even when its last invocation was interrupted.
Generation checks prevent late writers from undoing that decision. Checking and
writing require one short record transaction; atomic rename alone does not
prevent lost updates. Process-name searches cannot identify project ownership.

## Audit recovery belongs behind the tool boundary

Verdict limits measure review iterations, not provider availability. Charging
malformed output or failed calls to the same allowance obscures that distinction
and spends the project's remediation budget without obtaining findings. Keep a
separate bounded failure streak, clarify malformed responses internally, and route
authentication failures directly to fallback. A reset is an explicit operator
decision that retires context and clears both counters without erasing evidence.

Calling agents need verdicts or an actionable intervention diagnostic, not native
session IDs and provider retry instructions. Private bounded logs preserve the
rejected response needed for investigation without making it an audit verdict.

## Cooldown policy follows project configuration

The v3.4.4 shared-state design assumed provider availability should be shared
across projects. It is superseded: projects own their effective audit settings
and cooldown state. A configurable duration measured from local failure is
predictable across harnesses; parsing human-readable reset messages is not a
portable interface. Keep state limited to route and expiry, separate from audit
verdicts and budgets. Source verification uses temporary project fixtures;
installation remains an independent operator action.

## Product documentation is not a conversation record

An impersonal-voice rule alone leaves room for third-person conversation summaries.
Restore the explicit distinction and examples from v1: record the system, decisions,
rationale and outcomes, not who requested, permitted or reported them. Templates
must demonstrate that distinction, and existing documentation reviews must check it.
Approval dates and user-test evidence remain necessary; personal attribution does
not. Keep original feedback provenance in its designated record rather than copying
it into Vision, Architecture or specifications. No additional audit gate is needed.

## Name the audit purpose, not its admission check

Definition, test-code and delivery-code are distinct review decisions. Readiness
is a deterministic prerequisite selected by the audit gate, not a second caller
choice. The latter two gates share one implementation session, with separate verdict budgets;
their verdicts and caches must still distinguish test approval from delivery approval.

TDD needs executable assertions, not compilation failures. Permit only the minimal
scaffolding needed to reach meaningful RED, and inspect it with the tests. An
approved change using only OT/UT evidence has no RT package to review and skips that
gate. Product docs belong at final delivery review; retrospective specification
consolidation in paired/emergency work is a different activity.

The extra test review is a cost hypothesis: it should prevent downstream rework,
not become another per-edit loop. Readiness checks do not eliminate provider
incidents or repeated evidence transport. Assess the effect through bounded real
deliveries before introducing further process.

## Check readiness deterministically; spend audits on judgement

An auditor should not be the first component to discover missing test records or
an unfinished delivery package. Org already provides addressable headings, tags
and declared states: no parallel YAML evidence ledger is needed. Derive the test
inventory from the spec, keep one execution heading per ID in validation.org,
and return the validator's inventory and diagnostics as YAML. Schema validity is
not readiness, and readiness is not proof of good tests or truthful evidence.

Review the complete written test package before normal production implementation,
then resume the same auditor for the completed code and changed tests. This
introduces an earlier quality checkpoint without a second context. It does not
justify auditing each edit. Final RT/OT results must precede delivery review; UTs
can await the operator. Review-stage provenance prevents test approval from being
misread as delivery approval. The effect on delivery cost remains to be measured.

## Budget unattended verification without building a billing system

A ticket-level OT allowance permits useful hands-off verification without
per-call interruptions. Conservative cost estimates and explicit execution
bounds are enough; account-balance APIs and budget tooling add unrelated scope.
UTs wait for the operator, while configured audits retain their own authorization.
Exhausting an OT allowance defers that verification, not other executable work.

## Audit findings require resolution, not unquestioning implementation

Auditing every edit wastes rounds on incomplete packages. Normal delivery should
reach a coherent solution and test package first, then address the whole finding
set before rerun. Requiring remediation without allowing a reasoned challenge can
turn auditor mistakes into unauthorized scope. Every finding needs either a valid
remediation or an evidence-backed challenge; unresolved disputes belong with the
operator, and the harness remains the sole audit-result recorder.

## Retained context must not imply a lifetime retry cap

Reusing an auditor across delivery sessions saves context, but its lifetime
attempt number cannot also represent the current delivery allowance. That
conflation exhausted old work items and prevented fallback after a provider
failure. Keep historical numbering intact and record explicit operator-authorized
budget boundaries. A spec edit must invalidate stale cached results, not silently
replenish retries. Budget reset, provider-session recovery and result caching
are distinct operations.

## Fallback follows result usability, not guessed failure causes

A subscription usage limit can block delivery as effectively as an expired
login. Audit failover should handle a terminated invocation without a usable
verdict, not maintain a growing list of provider error phrases. Preserve valid
verdicts and distinguish running work from terminated attempts. Keep evidence,
record and budget checks outside fallback, and retain the fallback session for
later reviews instead of repeatedly trying the unavailable primary.

## Separate deployment recovery from configuration history

Adjacent backups of deployed instructions and merged configuration accumulate
stale context that agents may rediscover. Move each exact replaced path to
Trash before writing its replacement, including configuration containing
user-owned values. Initialization archives serve a different purpose: they
preserve project history and remain intact. Test the replacement boundary with
disposable recovery trees rather than filling the operator's real Trash.

Renaming an obsolete command in its PATH directory does not retire it: the
renamed file may still execute or appear in command discovery. Move recognized
retired remnants out through Trash. Public convenience aliases should point to
the deployed binary, while workflow instructions may retain an absolute path.

## Resolve structure before delegating implementation

Review shared standards as a framework, not isolated documents. Existing coding,
testing and documentation rules need design-stage application rather than copies
in every standard. Useful refinements are risk-based scrutiny, persistent rationale,
feasible verification and explicit transitions. A small change can be hard to
reverse; justified compatibility paths and bounded live tests are not failures
of simplicity.

Design detail should expose unnecessary complexity, not require it. Template
headings are prompts for relevant decisions, not a quota of components or prose.
Review for both unresolved significant decisions and mechanisms without a present
need; retain mandatory security assessment without padding unrelated sections.

High-level outcomes and detailed tests do not alone explain how responsibilities,
reuse and boundaries should fit together. Definition must resolve significant
design decisions and identify their verification before handing work to a delivery
agent. Behavioural tests establish outcomes; structural review checks establish
design conformance where tests cannot. Both belong to the existing gates.

KISS means a proportionate, coherent solution, not duplicated operations per case
or a speculative framework. Record enough structure to guide implementation,
without prescribing every function or filename. Routine details remain open only
within the approved decisions; an auditor's preferred design is not authority to
expand scope. Stronger design preparation should reduce avoidable remediation,
but does not guarantee an audit PASS or make every audit failure author error.

## Annotations are a review inbox, not a second specification

Keep pending feedback beside the passage it concerns, but separate its semantics
from authoritative requirements and approval. Process it in batches: record the
original feedback and disposition, reconcile the specification, then remove the
resolved annotation. A clean document alone is not evidence of resolution; retain
revision-linked history separately from harness-owned audit state. Define this
workflow before fixing the tool's encoding, without inventing a parallel format.

## Verify each boundary without repeating the whole workflow

Local provider doubles prove orchestration and cache behaviour, not native
authentication, session continuity or model quality. Bounded native one-off
tests establish those adapter behaviours; an independent audit assesses the
change; deployed binary and prompt checks establish which version is installed.
Keep these claims separate. Do not repeat metered reviews merely to satisfy a
mechanical documentary condition, or turn native probes into regression-pack
entries. Record the tested revision and carry evidence forward only when the
relevant behaviour is demonstrably unchanged.

## Cache the audit contract, not just the primary file

An unchanged spec can receive a different audit when its standards, supporting
evidence, instructions or selected model change. Reuse the existing SHA-256
manifest and fingerprint the complete supplied request. Cache all valid verdicts,
including FAIL, but never confuse a provider incident with an audit result.
Returning a cached response must not consume a round or rewrite its provenance.
Unlisted ambient inputs remain outside this guarantee.

## Session continuity is an optimization, not a dependency

Provider contexts can disappear and configuration can change. Retain native
ownership and history, then recover within the same budget on an explicit
missing-session diagnostic. Authentication fallback needs a complete alternate
tuple, not a mixture of primary and fallback settings. Neither silence nor a
generic failure justifies another provider or invented evidence.

## Qualify native adapters through their real interface

A command accepting an option does not prove that its selected execution path
honours it. Native start/resume probes exposed a Hermes shortcut that bypassed
session options. Use its chat interface and native stderr identity. Where an
adapter cannot expose read-only file tools, verified text over stdin preserves
review capability without granting writes. This resends evidence on resume;
path-capable adapters retain the more economical path-based approach.

## Version the template, not a second copy of the release

A specification needs to identify the format it follows, independently of the
installed SDLC. Use `#+SCHEMA:` as the canonical template's version and copy it
into new specs. Increment once per published template or authoring-contract
revision; do not relabel older specifications without an authorized conversion.
This identifies a documented contract, not an executable schema validator.

## Readability depends on structure, not a word limit

The reviewed HTML-Preview specifications retained useful detail but exposed
dense summary bullets, long test-case paragraphs and repeated contracts.
Use outlined Synopsis categories, short bullets and selective functional
emphasis. Keep detailed outcomes in ACs, contracts in design and reproducible
expectations in tests, linking between them. Group test cases without inventing
more IDs or harnesses. Administrative prerequisites belong in Context and
Handoff, not artificial product ACs. Keep optional sections proportionate while
retaining security analysis and enough detail for a fresh delivery context.

## Templates must respect state ownership

A copied definition-gate field contradicted the harness-only audit record and
could make template-conforming specs fail audit. Keep verdicts, findings and
sessions solely in `audits.yaml`; human approval belongs in the specification,
lifecycle in `work.org` and test results in `validation.org`. Design approval
does not lift a delivery hold. Place optional decision logs last and keep dummy
records inside authoring comments so they cannot resemble real history.

## Document titles and section headings have different purposes

Repeating a specification's change title as its first section heading duplicates
the title in rendered HTML and the Org outline. Keep the change name in
`#+TITLE:` and name the opening summary section `Synopsis`. Retain its stable
anchor and summary-to-detail contract; presentation changes need not change
requirements or traceability.

## An evidence manifest is not a native permission grant

Naming an external file in the audit prompt does not authorize the provider's
file tool to read it. Translate the explicit manifest into exact read permissions
on both start and resume; retain write restrictions and native deny policy.
Permission patterns must preserve literal filenames and resolved aliases without
opening their parent directories. Local adapter tests prove the emitted contract;
native access still requires bounded live evidence.

## Auditor capability and billing are setup decisions

An inexpensive auditor is not necessarily a cheaper review: difficulty assessing
the author's work can produce unnecessary scope expansion and repeated rounds.
Select for the complexity being reviewed, then confirm the harness can run that
model and retain its session. A separate model offers a different perspective;
a different harness name alone establishes neither capability nor independence.
Authentication support and included subscription usage are separate questions.

## Reading an authority does not expand project scope

An infrastructure contract, consumed API, or SDLC instruction may govern the
current project without making its owning project part of the task. Report
external blockers; do not take over their diagnosis or design without explicit
operator scope. A filesystem sandbox can constrain writes, but cannot replace
this responsibility boundary. Instruction compliance and enforced isolation are
separate claims.

## Distinguish provider buffering from runner buffering

A final-only provider format cannot emit progress before completion; a runner
cannot flush bytes it has not received. Conversely, retaining an already received
error until process exit, then discarding it on failure, hides the cause behind
an exit status. Use a provider's streaming format where supported, decode events
incrementally, and preserve bounded failure diagnostics separately from the final
response. Heartbeats establish runner liveness, not provider progress or success.
Test unsuccessful exits and unterminated records as well as successful output.

## Audit timing must match the delivery route

Test definitions and implemented tests answer different questions. Definitions
belong with requirements and design; implemented tests belong with production
code in a shared implementation review. A separate pre-code test audit adds a
gate without replacing meaningful RED evidence.

Paired work needs a skeleton ticket before coding; emergency work needs the fix
before ticket ceremony. Both need a durable authorized scope before implementation
audit and a retrospective definition review afterwards. That review must detect
misrepresentation and material design defects without pretending to grant prior
approval or expanding the change. Documentary corrections can be remediated;
behaviour and design decisions return to the operator.

## Goal configuration is not native activation

Hands-off instructions alone do not ensure that a provider continues after a
response boundary. A delivery skill must activate an exposed native control and
verify its state, or disclose the operator action needed. Configuration parsing,
goal activation, native limit enforcement and real-task completion are separate
claims. Goal continuation never replenishes the audit allowance or replaces
operator approval. Native availability is qualified per harness, not inferred
from a shared skill file.

Budget parsing must inspect original YAML scalars before number conversion.
Permit decimal digits or comma-separated groups of three; reject periods rather
than guessing locale. Stripping a period can inflate an intended 100-token
budget to 100,000. Validate grouping before stripping commas, and bound integers
to exact JSON transport. Human-readable examples and schema defaults must agree.

## Qualify audit isolation independently of normal harness configuration

W007 begins with an opt-in, tool-free Claude safe-mode experiment. Instruction
suppression, file-access enforcement and retained-session behaviour are separate
claims; none follows merely from changing the provider or removing skills.
Keep normal personal configuration intact while qualifying an isolated invocation.

The first live probe with Claude Code 2.1.236 stopped at authentication after
redirecting runtime state to a scratch configuration directory. It returned no
audit result. Safe mode retaining authentication in an existing configuration
does not establish that a separate configuration can reuse that authentication.
Do not extract credentials or silently change billing routes to make a probe run.

A later login discrepancy was traced to a literal newline inside the quoted
configuration path, creating a different profile identity. After login to the
intended path, the synthetic audit caught its deliberate defect in 2.970 seconds;
the same-session correction passed in 2.524 seconds without repeating the
requirement. Neither synthetic instruction marker appeared in the transcript.
Only the internal structured-output tool was observed. These results qualify
the small invocation/resume experiment, not original-file isolation or the
duration and scope discipline of a realistic audit.

A subsequent native permission probe returned in 6.183 seconds: an exact-path
grant allowed the original synthetic file, while an unlisted sibling and a
symlink with an allowed name but an unlisted target were denied. The transcript
contained actual error tool results, not merely a model assertion of restraint.
This used safe mode, only Read, dontAsk, an empty read-denied working directory,
and explicit runtime-state denies. It required no custom reader. The result is
specific to the tested paths and Claude Code 2.1.236, not a universal filesystem
sandbox claim.

The subsequent resume kept the same native session identity, read changed
fixture content from disk and again denied the unlisted file and symlink in
6.087 seconds. The prompt supplied neither the replacement contents nor the
paths again. New tool results establish fresh reads and permission checks;
remembered model statements alone would not. Permission revocation and realistic
audit scope still require separate qualification before production integration.

The first real-code qualification reviewed the retained-timeout recovery delta
with original-path grants and no operational tool except Read. Its five-minute
external timeout terminated it without a structured result. All 13 observed
reads stayed in the allowlist, with no permission failures; all 22 supplied
original files retained their hashes. Isolation and a small synthetic response
do not establish practical audit latency. Retain the native session and report
the missing result rather than declaring failure of the reviewed code or
assuming the response was buffered. Finding quality remains unassessed.

## Recovery instructions need recoverable state

Telling an agent to resume after timeout is insufficient when native identity
and evidence are saved only after a final response. The harness now checkpoints
attempts before invocation and native IDs when observed. Codex and Hermes IDs
must come from their output, not the runner's generated placeholder.

Timeout is an incident, not an audit finding. It consumes a bounded attempt but
permits unchanged evidence to be resubmitted. The caller receives an actionable
recovery diagnostic; the retained auditor receives a distinct continuation
instruction. Both texts live in the YAML prompt registry. Missing identity or
exhausted bounds still stop automatic continuation. These changes address lost
continuation, not why a provider took longer than its timeout. Path manifests
neither prove remembered context nor guarantee lower audit duration.

## Retained audit context needs stable evidence identities

Copying every input into a new temporary directory on every audit added file
handling and unstable paths without establishing what the auditor remembered.
The harness now supplies original paths and compares SHA-256 manifests retained
once per recorded round in `audits.yaml`. This replaces the copied-bundle design;
it does not introduce a document cache or a purge policy.

Unchanged bytes are not proof of a previous read or retained understanding.
Resume instructions prioritize changed evidence while permitting rereads after
compaction or where a change affects an unchanged authority. Pre/post hashing
detects mutation, not prevents it, and is not an immutable snapshot. Existing
provider read-only controls remain in place. Token savings and live provider
file-access behaviour require separate bounded observation, not assertions from
the manifest alone.

## Delegate document rendering to its maintained tool

`tigger-developer/HTML-Preview` owns Markdown and Org rendering, presentation
assets, and cleanup. The SDLC pins it as a submodule and delegates installation
to its own Makefile only when `htmlpreview` is missing from PATH. This avoids
maintaining a second renderer or requiring manual preview configuration.
`HTML_PREVIEW_TOOL` remains an optional executable override so that the supplied
default does not prevent operators from choosing another viewer.
The checkout lives under `tools/`, because Go reserves `vendor/` for dependency
vendoring.

## The harness is the audit boundary

An auditor cannot reliably apply a standard it cannot discover. Keep the
installed Markdown inventory in harness-owned hashed evidence, with a small
mandatory core for each audit route. The auditor selects further applicable
documents; inventory availability alone does not make workflow rules applicable
to standalone projects. Tools-disabled adapters need verified content transport,
not paths alone. A bounded request-and-supply exchange within the retained audit
session gives them access without preloading every standard or treating a document
request as a verdict round.

Individual audit skills encouraged accidental context proliferation and made
session ownership ambiguous. Composite gate prompts belong in a versioned YAML
registry, while the harness owns timeout, round limits, start/resume selection,
and the durable `audits.yaml` session mapping. This keeps audit policy
inspectable without deploying a separate skill for every criterion.

The external prompt must return findings only; it must not edit the project or
the audit record. The harness persists the response, and one-way migration
preserves any legacy `audits.org` content in YAML before removing the duplicate.
This keeps audit state canonical without discarding historical evidence.

Work-item numbering is similarly a project convention: new v3 work uses
`WNNN`, while migration preserves an existing project's established prefix and
never reuses a number.

This document records why the public SDLC is structured as a standards library
and how its harder rules were derived. Normative requirements live under
[`src/`](src/).

## Lean orchestration is part of correctness

SDLC v2 demonstrated that a standards library can integrate successfully with
an external specification framework, but the combined process was not usable in
routine delivery. Small changes accumulated separate specification, plan, task,
audit, constitution, and migration artefacts. Independent one-shot audits then
reloaded the same project context repeatedly. High-quality review arrived, but
delivery was delayed by ceremony, context cost, and remediation loops.

This was an observed production cost, not merely a preference for fewer
documents. More than a dozen refinements still left ordinary work running five
to ten fresh-context audits and taking roughly four times as long for the
operator to define and deliver. The final case was a small script change,
comparable to a one-line operator edit, that generated about 1,400 lines of
artefacts and ran nine audits. Five audits belonged to the test-and-build cycle,
which ultimately failed its own gate without delivering the change.

The direct financial signal was equally clear. The operator is an independent
developer who rarely exhausted the weekly allowance of a Codex subscription
costing €90 ($105) per month. After adopting Spec Kit, that allowance was
consumed in one afternoon. Continuing required an upgrade to €180 ($210) per
month, without a corresponding improvement in delivery value.

SDLC v3 retains the valuable constraints and removes the duplicate lifecycle:

- one unified specification defines requirements, tests, and solution design;
- automated tests still precede implementation;
- focused audits remain distinct criteria, but each human gate combines them;
- authors review locally before paying for an independent context; and
- one external auditor context is retained across retries rather than recreated.

The lesson is not that audits or specifications are excessive. A poor first
definition makes every downstream review expensive, while separate artefacts
make contradictions easier to introduce. A concise context-independent handoff
and bounded audit topology improve both safety and throughput.

## Delivery mode must be explicit

The former MODE DELIVER experience exposed a useful distinction that should not
be lost in a lean workflow. Definition requires an attended operator because
unresolved product and scope decisions cannot be guessed safely. Delivery has
the opposite cost profile: once a specification is signed off, a premature
agent handback wastes the operator's unattended delivery window. V3 therefore
uses one preflight question set, then continues hands-off unless the operator
selects attended. Routine reversible assumptions belong in the specification's
decision log; human decisions, genuine blockers, and exhausted audit limits
remain valid stopping conditions.

## Project-local workflow copies do not scale

Spec Kit installed workflow skills into each project. Any framework correction
then required every initialized repository to be refreshed. Stable global skills
under `~/.agents/skills`, with standards at the canonical SDLC root, eliminate
that fleet-wide update problem. Project repositories retain only durable facts,
work, specifications, audits, and validation evidence.

## Configuration must be safe for agents to read

An application's `.env` may contain secrets and shell expressions. It was the
wrong home for SDLC settings. V3 uses readable YAML: global defaults in
`~/.agents/sdlc.yaml` and explicit project facts or overrides in
`.sdlc/project.yaml`. A shell wrapper imports only allowlisted historical keys
once, then removes those exact keys while preserving unrelated content; agents
never read `.env`.

## Match the storage format to the authority

No single text format serves configuration, narrative documentation, and a
human-operated work ledger equally well. SDLC v3 assigns each format one
semantic role:

- YAML stores machine configuration in `.sdlc/project.yaml` and
  `~/.agents/sdlc.yaml`;
- Org stores the canonical work ledger, context-independent specifications, and
  metadata through its native keywords and property drawers;
- Markdown with required YAML frontmatter stores explanatory project
  documentation such as README, vision, and architecture documents; and
- Markdown frontmatter is adopted when documents are created or materially
  updated; existing documents do not require a fleet-wide migration.

This division keeps each fact canonical. The TODO keyword in `docs/work.org` is
the sole current lifecycle state. Org tags classify a work item, properties
hold stable metadata, and links point to requirements, design, evidence, and
history without copying their authority. A specification defines the change; it
does not repeat the work item's lifecycle state.

The Go Org ecosystem includes a parser and writer that expose headings, TODO
states, tags, properties, links, and an outline tree. That is useful for
validation and queries, but broad parse-and-render mutation would place
operator formatting and unsupported Org syntax at the mercy of a partial
implementation. Initial ledger creation therefore renders the canonical
template, and migration performs narrow structure-aware insertions. A Go Org
parser may validate the resulting supported subset after the format stabilizes;
it should not rewrite the whole document merely to insert known nodes.

Migration must honour the same single-source rule. Archived Spec Kit
specifications retain their definitions and evidence, but their obsolete
top-level lifecycle Status field is removed after the untouched source has been
preserved on the dated archive branch. A completed `docs/ACs.org` is different:
its complete requirement hierarchy is folded into `docs/work.org`, its Status
field becomes the legacy AC headline state, and the redundant source file is
removed only after the embedded copy is verified.

## Deterministic migration needs a bounded semantic fallback

Historical ledgers contain presentation and vocabulary variations that a
deterministic importer must not guess at. Expanding the parser for each observed
variant would silently turn uncertain interpretation into policy. Stopping for
manual repair, however, makes a once-only migration unnecessarily operator
intensive.

The safe middle ground is one bounded semantic repair. The initializer keeps
the deterministic importer as the acceptance boundary. Only when that importer
rejects `docs/ACs.org` does a fresh agent normalize the ledger against the
canonical template, without touching other project files. The same importer
then validates the result. A failed or still-invalid repair stops migration and
preserves the source ledger. This keeps inference visible and constrained while
making known legacy variance recoverable without hand editing.

## Semantic discovery can remain human-controlled

Configuration code can validate paths and persist lists, but it cannot reliably
decide whether a README owns product policy or merely introduces a repository.
Asking the operator to recall every authority path is equally unreliable,
especially after migration has moved or created documents.

V3 therefore separates semantic proposal from deterministic control. Authority
paths come from a bounded Git inventory and remain explicit operator choices.
Where classification needs semantic judgement, a bounded read-only agent
returns strict structured YAML that the initializer validates before use. The
model proposes or classifies; it never silently grants authority.

Technology selection has the same recall problem but a narrower, mechanically
detectable answer space. The schema now owns basename, extension, exclusion,
and implication heuristics over the bounded Git inventory. Their result is a
preselected recommendation, not hidden configuration or proof. This avoids
loading an agent and the SDLC merely to recognize familiar project files while
retaining operator confirmation for ambiguity and omissions.

Likewise, a populated global default needs no repetitive project question.
Initialization inherits it without copying it; an explicit command option
reopens those questions when a project needs local overrides.

Technology standards should distinguish an established ecosystem reach-for from
an unconditional dependency endorsement. Rust makes that boundary especially
important: mature crates can provide strong defaults, but features, transitive
dependencies, minimum compiler versions, security history, and operational
cost remain project-specific evidence. The standard therefore names common
choices by concern while retaining the same dependency review required for any
new library.

## Migration preserves history without processing dormant work

A production process cannot be replaced by pretending its existing work never
existed. V3 creates an archive branch before mutation. SDLC v1 projects retain
their lossless ticket corpus and acceptance-criteria ledger. SDLC v2 projects
retain their complete Spec Kit state under the archive branch and move active
artefacts unchanged into a project archive, but incomplete work is not
normalized until
the operator deliberately resumes it. This separates lossless preservation from
unnecessary migration-time ceremony.

Initialization and delivery branching solve different problems. Initialization
always protects the prior state on a dated archive branch and performs the
migration on a temporary branch. The configured delivery branch strategy
governs later changes only; it must not weaken or complicate the once-only
migration boundary.

## Migration readiness is authority convergence

Moving files is not enough to establish a usable migrated project. Readiness
requires the live repository to have one work and requirement authority, valid
project authority paths, no active superseded workflow, and an explicit
classification for preserved unfinished work. Archived material remains
evidence and provenance; it does not silently retain current authority.

Framework-specific authority text needs the same care as files. Exact known
obsolete clauses may be removed deterministically during migration. An unknown
reference must be preserved and surfaced for operator review rather than
deleted or reinterpreted by pattern matching.

## Historical SDLC v2 learnings

The remaining sections record decisions and observations from SDLC v2. They
are retained as design history. Where they conflict with the v3 sections above
or the current normative documents under `src/`, the current v3 material
governs.

## Separate standards from orchestration

The original framework combined engineering standards with delivery modes,
approval gates, ticket structure, bespoke audit sequencing, and closure
ceremonies.
That supplied discipline, but it also made every coding session load a large
instruction set before the task's actual context.

Different agent harnesses already have their own orchestration. Spec Kit, in
particular, owns a coherent sequence and durable artefacts:

- `spec.md` defines behaviour;
- `plan.md` records implementation design;
- `tasks.md` decomposes the work; and
- the project constitution records enduring project rules.

Reimplementing those concerns in this SDLC would create competing authorities.
The standards-only model keeps the hard-won engineering rules and lets Spec Kit
own its workflow. The four independent audits are evidence preconditions on
Spec Kit's existing stages, not a second delivery lifecycle.

## Load less to follow more

Instruction volume is not free. Rules that do not apply to the current work
compete with the rules that do. Some models respond to that competition by
following the visible process vocabulary while missing a craft constraint
buried hundreds of lines later.

The resulting loading model has three layers:

1. `MAIN.md` contains the small set required before any code work.
2. The project constitution selects applicable standards documents once.
3. Each Spec Kit command loads only the selected documents needed for that
   activity.

This is progressive disclosure without duplication. The shared document remains
authoritative; project artefacts record the selection and local decisions.

## Copy stable adapters, not evolving instructions

Spec Kit materializes project-local skills, so placing full SDLC command
instructions in a preset creates stale copies in every initialized project.
Maintaining a project inventory or provider-dependent symlinks would add another
deployment problem.

The preset now contributes only a small, stable adapter for each command. The
adapter reads the corresponding full instruction file from the exact canonical
SDLC root at invocation time and refuses filesystem discovery when it is absent.
Ordinary instruction and specification-template changes then propagate through
`make install`; project initialization is needed only to install a changed
adapter shape or other structural project material.

The same boundary removes runtime specification-template composition. The
specification command reads the canonical template directly, so an optional
preset parser dependency cannot block ordinary specification work.

## A specification is the coding boundary

"A question is not an instruction" prevents an agent from turning discussion
into mutation. "Never write code without a defined specification" supplies the
positive boundary that a process gate previously approximated.

A useful specification states observable behaviour, scope, boundaries,
constraints, and important failure cases. It does not need to dictate routine
implementation details. It must, however, settle choices that change product
behaviour, architecture, security, persisted data, access, compatibility, or
irreversible outcomes.

An emergency exception is still necessary while a project is adopting Spec
Kit, and for rare small changes where constructing the normal artefact chain
would obscure rather than clarify the request. `BYPASS-GATE-7` therefore makes
the human's same-message request a temporary specification. It is deliberately
narrow: it removes missing workflow artefacts as a blocker but does not remove
safety, evidence, scope, or engineering constraints.

Spec Kit makes this boundary durable. A plan cannot silently change a
requirement, and an implementation cannot use ambiguity as authority to invent
one.

## Paired work preserves live validation

Some outcomes cannot be specified efficiently before the operator sees them.
Visual hierarchy, typography, interaction feel, editorial presentation, and
similar work improve through short implementation and review cycles. Requiring
the complete staged Spec Kit chain for every adjustment replaces useful human
judgement with ceremony.

The paired-development track keeps the specification boundary without that
overhead. The bounded objective and each explicit instruction define the current
iteration. The operator's observed approval is first-class user-test evidence,
not a prompt to manufacture an automated browser imitation afterwards.

Automation remains valuable when it protects stable, objective behaviour. Audit
scope follows the same proportionality: review the changed implementation and
necessary context, not the untouched legacy codebase. Durable architectural,
specification, or test-design decisions still use their corresponding audits.

This is deliberately not an agent-wide mode. It exists only while the operator
is present and explicitly directing the bounded change.

## Constitutions should be generated, not hand-written repeatedly

A generic global constitution either becomes another large prompt or fails to
capture the project stack. A fully bespoke constitution per repository creates
manual work and drift.

The initializer therefore renders the stable constitutional base before an
agent sees it. The generated template lists:

- the universal standards;
- the selected technology documents;
- an optional external infrastructure owner and contract;
- the independent audit transitions;
- project-specific additions and explicit deviations; and
- bounded placeholders for evidence-derived project principles.

The full standards are referenced, not copied. The agent may add supported
project facts but cannot remove or weaken the generated base. A current rerun
asks nothing, writes nothing, and does not relaunch an agent.

## Audit skills remain independent

Spec Kit analysis checks consistency among its artefacts. That is useful but is
not the same as an adversarial review of specification, design, tests, or code.

The audit skills remain findings-only. They:

- inspect an existing artefact or implementation;
- cite evidence and the applicable requirement or standard;
- recommend a concrete correction;
- do not modify the thing they judge; and
- emit a machine-checkable PASS, PROVISIONAL, or FAIL verdict identifying
  provider and model, with exact deterministic conditions for PROVISIONAL.

Each audit runs in a fresh context. A blocking finding or malformed result
prevents PASS. A later relevant change preserves the earlier verdict as evidence
for its revision but makes it non-current for completion. Exact PROVISIONAL
conditions may be corrected and verified mechanically without another model
audit. This avoids self-review while keeping detailed standards in one place.

## Brownfield authors need the auditor's source discipline

An independent auditor may find established constraints that the author missed
when drafting from a single requirements ledger. That is an authoring-process
gap, not a reason to weaken the audit. Brownfield specification and design must
first reconcile the relevant requirement and design authorities, historical
work records, maintained regression tests and traceability, and affected
implementation. Recording what the change preserves, changes, supersedes, and
leaves unaffected makes that investigation reviewable without copying the
existing system into every feature artefact.

## Better input prevents ceremonial audit loops

Spec Kit accepts the text supplied with its specification command as the
feature description and encourages informed assumptions where detail is
missing. That works for a mature brief, but a short operator request can become
an overgrown specification containing plausible rather than authorized
requirements. A rigorous audit then spends several iterations correcting
precision the author invented instead of omissions in the requested outcome.

The answer is not a weaker audit. Specification creation now treats command
text as a brief and asks one bounded batch of ordinary-prose questions when the
outcome, boundary, validation path, or material risk is unresolved. Every
requirement must derive from operator input, an approved requirement, or a
necessary boundary directly implied by one of them. Industry convention may
prompt a question; it cannot silently become product scope.

One template supports two feature profiles. Compact specifications define one
bounded outcome without manufacturing sections or edge cases. Full
specifications carry the detail justified by multiple outcomes or material
data, security, external-contract, compatibility, or irreversible-operation
risk. The profile belongs to the feature rather than the size or age of the
project.

Test evidence follows the same credibility rule. Human validation is stronger
than an automated imitation for visual, ergonomic, editorial, and operational
judgement. A third-party double proves only the project's handling of a known
contract; it does not prove undocumented or live provider behaviour. Live
checks are bounded one-off tests with explicit authority, effects, call and
retry limits, timeout, cost, cleanup, and stop conditions. This retains strict
audits while preventing false confidence and uncontrolled external activity.

## Behaviour is not source text

Persistent tests must exercise an observable boundary. A grep proving that a
phrase exists in a prompt, document, template, or source file says nothing about
whether the product behaves correctly and couples the test to wording that may
legitimately evolve.

The useful distinction is:

- **source:** implementation material, unsuitable as proof of external
  behaviour;
- **rendered or built output:** the artefact consumed by another program,
  suitable for format-aware assertions; and
- **presented result:** post-execution or visual behaviour, requiring a browser
  or human judgement.

One-off technical review remains legitimate. It simply is not mislabelled as a
regression test.

## Test strategy, code audit, and validation are separate concerns

The current delivery route separates the definition, test-code, and delivery-code
gates. The test-code gate reviews written tests after deterministic readiness;
the delivery-code gate reviews the implemented tests, solution, affected
documentation, and current execution evidence in the same retained
implementation-auditor context.

Only automated regression tests use RED/GREEN. One-off and user tests remain
bounded evidence recorded in `validation.org`; they must not be converted into
artificial automation. RTs and OTs must be GREEN before the delivery-code gate;
UTs may remain AMBER for operator validation.

## Audit decision boundaries, not every intermediate document

The initial Spec Kit integration treated specification, clarification, design,
test definition, and implementation as separate ceremonial transitions. Even a
small change could accumulate several overlapping artefacts, independent
contexts, audit loops, and operator handbacks before producing evidence.

The useful decision boundaries are simpler. One unified specification can carry
the requirements, traced test definitions, and concise solution design needed
for an implementation decision. Its author should first challenge the whole
document using the applicable criteria, then pay for one independent combined
definition audit. After operator approval, TDD implementation and its tests
pass through separate test-code and delivery-code gates that share one retained
implementation-auditor context. Individual audit skills are not the workflow.

Paired and emergency work converge on the same durable authority without
pretending they followed the normal chronology. Paired work has explicit human
direction and live validation before each slice; emergency work has an exact
temporary specification before the fix. Both reconcile the accepted or verified
result afterwards. Retrospective documentation records authority and evidence;
it must not invent advance ceremony.

## Structured data needs structured tools

Text processors are attractive because they are available everywhere and can
produce a quick-looking result. They are also easy to apply across a syntactic
boundary they do not understand.

The standards prohibit `sed`, `awk`, and Perl one-liners for agent shell work
and direct agents toward parsers and explicit editors. The same reasoning
forbids embedding SQL, YAML, HTML, shell, or another language inside ad hoc
string construction when a serializer, parameterized interface, or template
engine exists.

Direct `python` and `python3` commands are also operator-controlled. This does
not prohibit Python projects. It requires an agent to use the project's
documented environment and task entry points instead of running arbitrary code
to answer a question or manipulate files.

## Error suppression compounds failures

Patterns such as `|| true`, broad catches, discarded stderr, disabled hooks, and
unchecked return values make a transcript look successful while removing the
evidence needed to understand it. The same problem appears across languages,
so the prohibition belongs in the cross-language standards.

Expected failure needs a specific branch and a defined recovery. Unexpected
failure remains visible.

## Shell is glue

Shell works well for short coordination across stable command interfaces. It
becomes fragile when it owns application state, nested control flow, several
external systems, structured transformations, or complex cleanup.

Complexity tripwires do not automatically demand a rewrite. They require the
architecture choice to be visible in the plan before more application logic is
added. The current shell standards also reject `IFS=$'\n\t'` as a universal
"strict mode" rule because it changes correct parsing semantics; quoted
expansions and arrays provide safer command construction.

Fish demonstrates why a broad "shell" category is not always a useful context
boundary. It is intentionally not POSIX-compatible, and its variables, lists,
expansion, functions, startup files, formatter, and parser differ materially
from Bash. Loading a Bash-focused standard for Fish-only work adds irrelevant
instructions and risks invalid mechanical translation.

Technology routing should therefore follow the maintained source language, not
an umbrella label. Fish has its own automatically discoverable standard;
`SHELL.md` remains the Bash and POSIX-style authority. A mixed project selects
both explicitly.

## Reproducibility files are source inputs

Lockfiles and dependency checksum files make builds repeatable and dependencies
auditable. They are not disposable local output. In particular, `go.sum`
belongs in source control.

## Public means standalone

A public SDLC cannot rely on personal provider instructions, shell functions,
private tools, private filesystem topology, or knowledge of the author's other
repositories. Installation therefore creates one literal root:
`~/.agents/sdlc`.

Every independently invoked skill or composed command either uses that literal
path or does not require the standards. It never searches the filesystem to
infer an installation. Provider-native copies exist only for discovery.

## Installation is a comparison, not an event

An idempotent installer decides from owned source and destination files. It
prompts only for actual variance, shows only variance by default, and writes
nothing when all detected destinations match. A verbose mode may expose the
full comparison without changing the decision.

Destination-only files are deliberately preserved because provider and user
material shares some adapter directories. Omission alone therefore cannot
retire a previously deployed path safely. The v2 installer uses a finite list of
the commands and drafting skills removed by this migration. Each active legacy
path is renamed to an adjacent backup; no generalized destination deletion or
ownership inference is introduced.

## Schema identity is not release identity

`version: 3` in SDLC YAML identifies the configuration schema, not the installed
framework release. The annotated semantic-version Git tag is the sole release
authority. The installer derives a separate global `release` value from the
latest tag reachable from its build commit and updates it without replacing the
operator's other defaults.

Global skills and standards move together, so copying that release into every
project would create stale duplicate state. `.sdlc/project.yaml` records only
project facts and explicit overrides; projects follow the release installed in
`~/.agents/sdlc.yaml`.

## Deterministic retirement must tolerate presentation wrapping

A known obsolete sentence may share a paragraph with retained text or wrap
across different lines. Matching only a standalone paragraph turns harmless
presentation differences into migration blockers. Remove the exact known text
with whitespace-tolerant matching, preserve adjacent content, then surface only
unknown references for human interpretation.

## Interrupted migrations must retain enough evidence to resume

An interruption marker must not permanently block the command that created it.
When the current migration branch, dated archive branch, source generation, and
original primary branch remain unambiguous, rerun the idempotent migration steps
in place. Ambiguous state must stop rather than create replacement branches.

## Compare Org sections by identity, not presentation spacing

Alignment spaces before Org tags are presentation. A generator that compares
the complete heading line can mistake its normalized output for a missing
section on rerun. Use the stable section title or `CUSTOM_ID` as identity and
test the render-normalize-render sequence.

## Generate the invariant and ask an agent for the evidence

A generic constitution scaffold asks an agent to invent both universal
engineering discipline and project-specific principles in one pass. The result
can be lengthy while still omitting coding standards, ownership boundaries, or
independent review.

The initializer therefore renders the invariant parts deterministically:
universal standards, selected technology standards, external infrastructure
ownership, and the four audit transitions. The agent receives that baseline
only to add durable facts supported by project evidence. Detailed shared
standards remain references rather than copied text, so there is one source of
truth and less prompt dilution.

The design audit uses a lightweight scenario and trade-off review. It challenges
the design's traceability, boundaries, failure and recovery behaviour, quality
trade-offs, security, migration, operability, and testability without imposing
one architecture method or technology stack. Its portable core draws on
[ISO/IEC/IEEE 42010 architecture-description concepts](https://www.iso.org/standard/74393.html),
the [SEI Architecture Tradeoff Analysis Method](https://www.sei.cmu.edu/library/the-architecture-tradeoff-analysis-method/),
and [OWASP threat-modelling guidance](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modelling_Cheat_Sheet.html),
then applies the selected SDLC standards as project-specific constraints.

## Why the migration used a prototype branch

Moving from an SDLC-owned lifecycle to Spec Kit was a material change in working
practice. The `spec-kit-prototype` branch made the experiment reversible while
the v2 model was validated:

- deploy it to exercise the standards-only model;
- observe context load, agent compliance, and artefact quality; and
- switch branches and redeploy if the model is not useful.

The pilot tested the boundary without pretending that documentation design alone
proved better agent behaviour. The validated model was merged for the v2.0.0
release; release tags now provide the stable rollback points.

## Presentation is part of specification correctness

A specification is both an authority document and a human approval surface. A
generic title, dense multi-claim prose, or emphasis consumed by labels makes the
change harder to identify and review even when all required sections are
present.

Org already provides structural semantics for these jobs. Headlines express
the document hierarchy and description lists label facts. Bold emphasis can
therefore be reserved for the smallest functional phrases that identify the
distinctive state, action, qualifier, quantity, boundary, or outcome. Read in
sequence, those phrases provide a compressed view without creating a second
summary that can drift.

Presentation requirements must be enforced at three points: the canonical
template demonstrates them, the authoring skill applies them, and the
specification audit rejects material violations. Treating presentation as a
late cosmetic edit is too unreliable for an artefact that requires operator
sign-off.

## Executables belong to the deployed release

A global command that links into a mutable source checkout can silently change
when that checkout switches branch or advances beyond the installed standards.
Its executable and governing documents then describe different releases.

The installer must copy public commands into the canonical deployed SDLC tree
and make global command links target those copies. The installer itself remains
a repository-internal build artefact invoked by `make install`. Command files,
links, retirements, standards, skills, and release metadata belong to one
installation plan and one confirmation. Declining that confirmation makes no
changes. The installer is recoverable and idempotent, but does not claim atomic
rollback after application begins.

## Preferred linters still require reproducible CI provisioning

Developer convenience is not a CI contract. For web projects, the preferred
tools are `tidy-html5`/`tidy` for HTML, `oxlint` for JavaScript and TypeScript,
and Biome for CSS. Their availability through Homebrew on one workstation does
not establish that a build or deployment environment can run the same checks.
CI must provision and pin the selected versions through its declared toolchain,
using a pinned Nixpkgs input or a documented Debian/Ubuntu package or source
where available. This preserves the no-casual-Node/npm rule while making the
chosen checks reproducible.

## Model selection is not an execution role

An inexpensive audit-configured model can also be appropriate for bulk ticket
migration. Reusing its configuration must not import the auditor's read-only
permissions, session lifecycle or verdict protocol. The initializer invokes a
writing migration directly. Experience across migrated projects subsequently
favoured the definition profile for all requirements-preserving migration work,
including ticket reconciliation; cheap bulk processing was not sufficient reason
to select a less capable model. Deterministic parsing remains the
admission boundary: valid ledgers need no model, and a repair must pass the same
validator before consolidation.

Regression tests belong at that invocation boundary, using local command
doubles for task selection, arguments, failure propagation and resume. They do
not establish native authentication or the model's migration quality, and must
not turn repeated test runs into metered migration attempts.

## Recovery follows lineage, not unchanged branch tips

An interrupted initializer can outlive a merge back into the primary branch.
Requiring that branch to equal the original archive rejects preserved, valid
history. Validate ancestry instead, reuse the existing migration branch, and
ask before switching from the primary branch. Ambiguity and conflicting edits
still require intervention; recovery is not permission to reset or stash.

## Status names must describe the same concept as their definition

Using HOLD/HOLDING for a legacy requirement that remained applicable conflicted
with the operator's ordinary meaning of blocked work. The canonical label is
now VALID. Applicability, delivery and test results are distinct facts: renaming
a status must not fabricate evidence or reinterpret an actual blocked item.
Compatibility belongs in the scoped legacy importer, not the new vocabulary.

## Shared harness selection belongs in global configuration

Provider executables do not establish which configuration homes exist or which
harnesses the operator wants an installer to modify. Installation selection
therefore begins with the supported provider-home directories and remains a
human choice when no durable preference exists.

The top-level `active-harness` list in `~/.agents/sdlc.yaml` is the shared
durable preference for both public SDLC and private agent installation. Its
presence replaces the question, but it does not authorize creating missing
provider homes. Explicit command-line selection remains the deliberate local
override.

## Installer labels must not outrun installer evidence

Constructing a harness command proves only that the local adapter accepted its
request. Passing a provider-shaped payload through the installed guard proves
only that the local guard projection handled that shape. Neither check invokes
or authenticates the provider, exercises an interactive session, or validates
initializer behaviour. Installer output must name these local facts rather
than collapse them into a broad `READY` claim.

## Spikes reuse existing review rather than a new gate

Paired development already serves as the attended spike: live direction
replaces an advance specification. Unattended exploration needs the same
bounded question, but its answers must arrive while nobody is watching, so
every human decision moves into one clarifying question set and a signed-off
brief before hands-off work begins.

Exploratory code still receives independent review. Adding an SDLC gate for
spikes would change the audit harness at its riskiest point, so the spike
reuses the existing standalone review through one opt-in flag. The SDLC gate
path is untouched when the flag is absent. A spike answers a question; it
never delivers behaviour, and adoption returns to normal definition.

## Mandatory audit rules need guaranteed delivery

A hashed inventory establishes availability, not delivery. Mandatory standards
therefore arrive as verified text before review, independently of model-selected
fetches. Three routing profiles separate SDLC gate obligations, non-SDLC
engineering review and spike coding/testing scrutiny. Reading workflow text
does not activate that workflow.

Native file tools bypass a delivery ledger, so audit adapters isolate those
tools and use one controlled reference-fetch protocol. Successful transport
records document identities and hashes against the retained context. Unchanged
standards are not supplied again; changed text supersedes its prior version.
Unconfirmed delivery or context loss needs a replacement context, while cache
reuse requires proof of mandatory delivery. This establishes supplied contents,
not model comprehension.

The earlier inventory-first design remains useful for optional references;
it is superseded for mandatory standards. Giving every provider turn its own
timeout also prevents a reference request from consuming the next turn's
entire execution allowance.

## Response activity needs its own deadline

Process liveness does not establish that a model has started responding.
Separate initial-response and response-idle deadlines detect silent providers
without treating heartbeat or retry notices as progress. A quiet CLI can conceal
real reasoning; use its native response interface rather than inferring activity
from arbitrary output. Hermes's Python interface justifies a small embedded
bridge using its installed runtime, while the public audit coordinator remains Go.
The bridge adds no runtime packages; locked Ruff is a development dependency.
Standard-library unittest suffices for the narrow verified native-interface
fixtures without adding a testing framework.

Each provider turn retains its own limit, while one shared invocation budget
bounds recovery, fallback and reference fetches. An individual timeout may be
recoverable; human intervention belongs at the terminal recovery decision.

## Document history

- Version 12 (2026-10-11): Distinguish response activity from liveness and bound
  recovery with a shared invocation deadline.

- Version 11 (2026-10-10): Make mandatory audit standards delivery independent
  of model requests, with separate mode applicability and context-bound reuse.
- Version 10 (2026-10-10): Record the hands-off spike's reuse of standalone
  review.
- Version 9 (2026-10-06): Keep installed audit-rule evidence under harness
  ownership so project-only input validation does not conflict with gate rules.
- Version 8 (2026-10-06): Bind audit scope to the invocation project rather
  than trusting a caller-selected project path or a curated evidence list.
- Version 7 (2026-10-06): Keep standalone standards review distinct from SDLC
  gate state and reject temporary audit inputs before provider execution.
- Version 6 (2026-10-05): Apply Trash recovery consistently to replaced
  configuration and avoid redundant aggregate installation confirmation.
- Version 5 (2026-10-05): Distinguish local installer validation from provider
  and harness readiness.
- Version 4 (2026-10-04): Record the shared active-harness installation
  selection boundary.
- Version 3 (2026-10-02): Record the tool-boundary and shell-parsing lesson.
- Version 2 (2026-10-01): Added a novice-facing v1 to v3 narrative and a
  focused explanation of why the Spec Kit delivery experiment ended. The
  detailed design records remain in place.

## Licence

Apache License 2.0. See [`LICENSE`](LICENSE).
