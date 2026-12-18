---
title: Changelog
version: 2
last-updated: 2026-12-18
---

# Changelog

## v4.0.40 - 2026-12-18

- Pair with the operator on shared outcomes and design before splitting
  tickets. Update Vision and Architecture, maintain the implementation plan
  in work.org and review the set together with per-ticket decisions.
- Allow one operator walkthrough to supply evidence for several tickets.
  Keep individual UT definitions, observations and results. Advance the
  spec and validation templates to schemas 15 and 3 respectively.
- Make the restriction on introducing Node.js without permission explicit
  in the design audit, including use as a test runner.

## v4.0.39 - 2026-12-18

- Require evidence of design decisions, technology restrictions and necessary
  approvals at review, including development and test tooling. Advance the
  specification template to schema 14.
- Load independent review launch instructions only for the caller of an
  explicitly requested review. Clarify reuse across entry points. Archive obsolete
  automatic audit guides and keep their prompts out of installed instructions.
  Align the Quickstart with current review and evidence ownership.

## v4.0.38 - 2026-12-16

- Add a manually invoked, read-only project architecture audit skill for
  established projects. It checks Vision, Architecture, selected standards and
  representative implementation evidence without creating a ticket gate.
- Project the configured audit model preference into the installed skill.

## v4.0.37 - 2026-12-16

- Make definition audit fail a ticket that conflicts with the project's
  established Vision or Architecture, or relies on an unapproved departure.
  Require both authorities in definition authoring and review where established.
- Bump the specification template schema to 13 for its updated design contract.

## v4.0.36 - 2026-12-16

- Require complete ACs or existing defect authority, traced test descriptors,
  and a detailed builder-ready solution design in the first definition audit
  submission. Reject partial packages instead of passing design work to the
  delivery agent.

## v4.0.35 - 2026-12-05

- Make definition, test-code and delivery-code reviews fail an unplanned or
  unjustified test harness or unsupported external simulation, irrespective of
  validator readiness, intended RED, prior audit PASS or GREEN test results.

## v4.0.34 - 2026-12-04

- Require a verified evidence basis for integration tests at definition and
  reject speculative simulations of uncertain external behaviour before
  builder handoff.
- Keep TDD for justified automated tests while permitting bounded early live
  observation needed to establish their expected results.
- Replace the universal new-code coverage floor with project thresholds and
  risk-based evidence at the smallest set of relevant boundaries.

## v4.0.33 - 2026-11-24

- Move read-only native goal-limit resolution from the retired `sdlc-harness`
  command to an installed `sdlc-init goal-config` subcommand. Update the
  delivery skill, native goal reference, and configuration guidance to use it.

## v4.0.32 - 2026-11-22

- Keep D tickets tied to existing requirements: `defect.org` records failure
  evidence, and a later fix specification links existing authority and defines
  tests without creating ACs. Define uncovered desired behaviour as separate
  W work linked to the defect.
- Permit zero local AC headings for a D fix specification in the readiness
  validator while retaining the existing AC requirement for W specifications.
  Update the specification template, review criteria and validator help.

## v4.0.31 - 2026-11-20

- Require current-context self-audit at selected functional or architectural
  checkpoints during multi-slice implementation, with remediation before a
  pattern spreads. Keep checkpoints outside the formal delivery-code audit
  rounds and retain the final full-candidate audit.
- Require a separate, explicit operator request for each independent audit;
  workflow configuration does not authorize automatic invocation or its
  additional model cost.

## v4.0.30 - 2026-11-19

- Require straight ASCII quotation marks and apostrophes in Markdown and Org
  source, leaving any typographic conversion to the renderer or exporter.

## v4.0.29 - 2026-11-19

- Define Markdown source conventions for en and em dashes, with rendering
  responsibility stated explicitly, and prefer `***` for Markdown section
  breaks. Document Org horizontal rules independently so the two formats are
  not conflated.

## v4.0.28 - 2026-11-19

- Stop building and installing the retired `sdlc-harness` binary. Retire only
  installer-owned `sdlc-audit` links; preserve unrelated same-name files and
  links. Canonical installation replacement retains the old binary in its
  rollback contents.
- Point independent review guidance to fresh headless invocation of the
  selected agent harness. Keep historical transport source and documentation
  outside the active installation path.

## v4.0.27 - 2026-11-19

- Remove per-harness installer success lines, including Goose's unverified
  native-hook status and all external-audit adapter claims. Continue to fail
  installation when the local command guard check fails.
- Stop using the retired audit harness adapters as an installer readiness gate.
  The legacy binary was still packaged in this release; v4.0.28 retires it.

## v4.0.26 - 2026-11-15

- Let the handover skill choose and write a dated, descriptive note under
  `tickets/handover/` without a filename confirmation. Preserve existing notes
  by selecting a new name on collision, and use the project's recorded primary
  branch rather than assuming `master`.

## v4.0.25 - 2026-11-14

- Make `deliver-change` enforce the written-test, deliberate test-code self-audit,
  then production-build sequence. Require a published PASS for the exact test
  candidate before implementation; remediate and re-audit FAIL findings within
  the existing hands-off continuation and review limit.

## v4.0.24 - 2026-11-14

- Keep the established project checkout on its recorded primary branch for
  ticketing and project tooling. Use a separate shallow temporary clone per
  admitted feature-branch ticket, allowing concurrent builds without switching
  the primary checkout; serialize canonical ticket updates there.
- Treat an explicit operator instruction to merge a named feature branch as
  merge authority without reconfirmation. Integrate in a separate temporary
  checkout, reconcile ticket paths, push primary without force and fast-forward
  the established checkout; merge authority does not imply deployment or closure.

## v4.0.23 - 2026-11-14

- Assign all canonical ticket status and SDLC evidence to the recorded primary
  branch, including validation and audit records, while keeping code, tests and
  raw candidate output on the implementation branch. Require committed,
  published ticket updates before workflow progression.
- Require primary synchronization and ticket-path reconciliation before merging
  and pushing an implementation branch, including from shallow build checkouts.

## v4.0.22 - 2026-11-13

- Document an authorized headless independent-audit route for Codex, Claude
  Code, Copilot, Hermes and Goose. Map the effective audit model preferences to
  each CLI, require fresh context and verified read-only scope, and retain the
  actual invocation and verdict in `audits.yaml`.

## v4.0.21 - 2026-11-13

- Add optional `reasoning_effort` to the definition, test-code, build and audit
  configuration fields. Project global phase preferences into advisory installed
  skill metadata, refreshed by `make install` when `sdlc.yaml` changes.
- Require independent-audit callers to resolve the configured model selection,
  disclose unsupported invocation controls, and record actual launch settings
  and findings in the canonical audit record.

## v4.0.20 - 2026-11-12

- Stage and verify a complete canonical SDLC tree, preserve operator
  `sdlc.yaml` through release migration, and replace active contents while
  retaining the previous tree beneath `.installer`. Stale artefacts leave the
  active tree without canonical file-retirement inventories or additional sudo.
- Journal replacement and snapshot affected home adapters for automatic rollback
  after failure or interrupted installation. Reject concurrent installers and
  leave dry-run non-mutating. Retain source-to-target mappings with each update.
- Generate canonical Goose plugin assets as part of every complete tree;
  keep discovery and shared harness configuration separate from bare deployment.

## v4.0.19 - 2026-11-11

- Migrate known legacy command-guard paths and collapse duplicate SDLC hooks
  for Codex and Claude through one normalizer. Preserve unrelated handlers and
  their matchers rather than broadening an entire mixed group.
- Migrate Copilot guards without dropping unrelated hook entries. Recognize
  known Goose plugin generations for unattended migration while preserving
  unknown-content conflicts. Verify migration and repeatability across all
  five supported harnesses, including Hermes's existing duplicate handling.

## v4.0.18 - 2026-11-11

- Record installed canonical skills and selected discovery links in separate
  inventories. Retire removed, unchanged skills and recorded links through
  Trash, reject modified retirement candidates, and preserve unrelated skills.
- Publish the canonical inventory in bare mode for declarative consumers;
  leave home inventories and links to their owner. Adopt current source skills
  on the first inventory without claiming unknown destination-only content.

## v4.0.17 - 2026-11-11

- Include the generated Goose command-guard plugin under
  `/opt/sdlc/plugins/sdlc-command-guard-goose` in bare installations for
  declarative hosts to expose through Goose's plugin discovery. Reuse the
  ordinary installer's generator, preserve fail-closed policy, and reject
  conflicting plugin files without prompting or modifying user homes.
- Document the plugin location and activation boundary in help and the README.

## v4.0.16 - 2026-11-11

- Add `sdlc-install --bare` for noninteractive canonical deployment under
  `/opt/sdlc`, leaving user-home links and provider configuration to a
  declarative manager. Skip discovery and legacy home configuration migration.
- Document bare installation and its `--dry-run` preview in CLI help and the
  installation guides. Require unprivileged directory creation or a prepared
  writable root; bare mode never requests sudo.

## v4.0.15 - 2026-11-11

- Use `active-harness` from the legacy `~/.agents/sdlc.yaml` during first
  installation, before copying that configuration to `/opt/sdlc/sdlc.yaml`.
  Avoid asking for agent selection when the existing configuration already
  provides it.

## v4.0.14 - 2026-11-11

- Stop forwarding the installer's buffered prompt input to sudo. The stdin
  copy could wait on the terminal after a passwordless sudo command exited.

## v4.0.13 - 2026-11-11

- Move the fixed-path and limited-sudo rationale into a dedicated installation
  document. Keep the README install steps brief and point the installer's sudo
  prompt directly to the explanation.

## v4.0.12 - 2026-11-11

- Require handover notes to be written, committed and pushed on `master` only,
  after pushing the agent's work on its other worked branches. Account clearly
  for work, commits and push status on each branch.

## v4.0.11 - 2026-11-11

- Explain why fixed `/opt/sdlc` paths justify the installer's limited sudo
  request, and reject root execution before building or installing.
- Ignore abandoned source skill directories containing only desktop metadata
  and empty subdirectories. Make acceptance of `yes` at the sudo prompt visible.

## v4.0.10 - 2026-11-11

- Require the handover skill to commit attributable work and push every branch
  used for the task, with remote verification before reporting the handover.

## v4.0.9 - 2026-11-11

- Exclude recognized Finder and Explorer metadata files when verifying older
  SDLC skill and Goose plugin directories for symlink migration. Continue to
  reject unrelated files and directories.

## v4.0.8 - 2026-11-11

- Ignore incidental Finder `.DS_Store` files when proving an installed skill
  matches an SDLC release. Keep the replaced directory recoverable in Trash.

## v4.0.7 - 2026-11-11

- Restrict migration links to verified SDLC-owned skill directories, Goose
  plugin files, and known earlier link targets. Unknown or altered destinations
  now stop for manual review instead of being moved to Trash.
- Correct explicit-provider installation paths so shared skill and command
  links use the user's home directory.

## v4.0.6 - 2026-11-11

- Require explicit operator approval before a major version increment in
  projects governed by the SDLC Git standard.

## v4.0.5 - 2026-11-11

- Make the Git tag prefix follow the project's applicable convention instead
  of implying that a `v` prefix is generally suitable.

## v4.0.4 - 2026-11-11

- Name Semantic Versioning as the fallback release convention and distinguish
  its version number from a `v`-prefixed Git tag.

## v4.0.3 - 2026-11-11

- Direct release numbering to project and ecosystem conventions, with a
  `v0.0.0`-form fallback where none applies.

## v4.0.2 - 2026-11-11

- Add an ISO date suffix to the confirmed Markdown destination proposed by the
  handover skill.

## v4.0.1 - 2026-11-11

- Require explicit operator authorization before selecting a major SDLC release
  increment.

## v4.0.0 - 2026-11-11

- Move the canonical public installation to `/opt/sdlc`, with standards under
  `docs`, skills, hooks, commands, plugins and binaries as sibling directories,
  and global configuration at `/opt/sdlc/sdlc.yaml`.
- Link SDLC skill directories into harness discovery locations while leaving
  personal skills in their existing homes. Update all active standards, skills,
  adapters and command defaults to use the fixed paths.
- Add a normal-user installation preflight. If the shared root is absent and
  the operating system denies its creation, explain the choice before asking
  for permission to run only `sudo mkdir` and `sudo chown`. Existing unwritable
  roots stop installation. Preserve existing global configuration values when
  migrating from `~/.agents/sdlc.yaml`.
- Keep the optional HTML-Preview installation behind its separate
  `make install-preview` target, so `make install` has no unrelated installer.

## v3.9.4 - 2026-11-11

- Complete `delivery.test_code` with separate harness and provider settings
  alongside its model, so a test-code job can select its full agent tuple.

## v3.9.3 - 2026-11-11

- Add `delivery.test_code.model` for a separately selected model that writes
  executable tests from signed-off test definitions. Keep test definition under
  `delivery.definition` and implementation under `delivery.build`.

## v3.9.2 - 2026-11-11

- Clarify that Markdown outside `src/` is project material, not governing
  session instructions; retain `AGENTS.md` and its `CLAUDE.md` link as the
  project instruction entry points.

## v3.9.1 - 2026-11-07

- Add a concise dry-run and preflight pattern to the coding standards, sharing
  discovery and action selection while suppressing operational mutations.
- Require truthful handling of unknown state, deferred checks, changed
  preconditions and partial or unverified outcomes without prescribing a new
  orchestration framework.

## v3.9.0 - 2026-10-31

- Use flat tickets directories and W/D/S prefixes sharing one numeric sequence.
  Preserve existing IDs; keep spec.org, defect.org and spike.org filenames.
- Add a deterministic v3 initializer migration: rename specs to tickets and
  replace specs/ references in tracked text, preserving configuration and numbers.
- Require migration before normal SDLC work when specs remains. Update skills,
  templates and the defect-raise skill. Define, deliver and defect-raise refuse
  uninitialized or old-layout projects; v1/v2 initialization remains supported.

## v3.8.24 - 2026-10-31

- Revise the defect-raise draft to place new reports under specs/defects while
  retaining shared ticket numbering and work.org. Withdraw the tickets-root
  proposal; existing feature, spike and defect records are not migrated.

## v3.8.23 - 2026-10-31

- Draft defect-raise as a reporting and ticket-registration skill, separate from
  diagnosis, change definition and implementation. Keep the draft outside deployment.
- Propose shared ticket identity and defect.org records, retaining the existing
  specs root pending a separate decision about tickets naming and migration.

## v3.8.22 - 2026-10-29

- Make audits.yaml the single structured audit record for every method; prohibit
  parallel review ledgers and preserve legacy files as linked history.
- Define a versioned harness-independent record contract with candidate identity,
  methods, findings, cycles and explicit operator reset provenance.
- Bound autonomous reviews to five rounds per ticket/gate/cycle while allowing
  interactive operator-directed reviews and resets. Retire harness revival rules.
- This release specifies the record contract; it does not implement a new CI
  harness, validator or automatic migration of existing records.

## v3.8.21 - 2026-10-29

- Keep definition and the canonical work register on primary. Create feature
  branches only for admitted code delivery, including test implementation.
- Require published ticket reservations with collision checks on rejected pushes;
  preserve assigned identities and reconcile lifecycle updates on primary.
- Correct definition/delivery skill routing without changing personal or
  maintainer branch policy, emergency timing or implementation overrides.

## v3.8.20 - 2026-10-26

- Restrict feature and emergency branch defaults to full-SDLC work. Reading
  standalone standards does not impose branch policy on personal work.
- Record the SDLC maintainer's primary-branch policy separately from the
  instruction source it maintains. This corrects v3.8.19's overbroad scope.

## v3.8.19 - 2026-10-26

- Default to a feature branch for definition and delivery, reusing the change
  branch across phases. Preserve explicit current-branch configuration overrides.
- Default exact-token BYPASS-GATE-7 emergency work to the recorded primary branch
  unless the operator specifies otherwise. Retain Git safety and approval rules.

## v3.8.18 - 2026-10-26

- Add Goose installer selection, native skill projections and a PreToolUse
  command-guard plugin with blocking hook-failure policy. Preserve Goose config.
- Resolve shared files outside Goose's nested configuration home. Verify local
  policy decisions without claiming native hook execution or a legacy audit adapter.

## v3.8.17 - 2026-10-25

- Permit explicitly disclosed answers from retained context or memory without
  automatic rereading. Preserve applicable evidence for consequential state,
  mandatory instruction reads and authorization; disclosures cannot replace them.

## v3.8.16 - 2026-10-24

- Set a hard five-round audit ceiling per ticket and gate: define, write-tests
  and deliver. Preserve counts across sessions and candidate/reviewer changes;
  no effective PASS by round five requires a hard gate failure and operator alert.
  Infrastructure owns timeouts and bounded transport recovery, not the ceiling.
- Reject phase-incomplete submissions with FAIL rather than using reviewers as
  next-step planners. Auditor rejections consume rounds; pre-submission checks do not.
- Require requester and auditor to confirm live operator supervision before
  PROVISIONAL PASS. Without it, the auditor returns FAIL and the requester also
  rejects any provisional response as FAIL. Preserve the original response.
- Reconcile internal review limits without changing or re-enabling legacy harness
  code. These are rules and caller/reviewer contracts, not new runtime enforcement.

## v3.8.15 - 2026-10-24

- Describe provisional-verdict eligibility as a live operator-initiated build,
  rather than tying it to the paired-delivery workflow. Automated delivery still
  requires PASS or FAIL.

## v3.8.14 - 2026-10-24

- Permit PROVISIONAL PASS only for explicitly paired delivery in a live human
  session, with conditions verified before it becomes effective.
- Automated delivery uses only PASS or FAIL semantic verdicts. Would-be
  provisional results are FAIL until remediation and reassessment support PASS.
  Reconcile shared criteria, independent-auditor instructions and caller rules.

## v3.8.13 - 2026-10-24

- Abandon the old audit harness as the unattended profile's execution path.
  Define independent CI review as an agent job using the public auditor entry,
  specification and candidate evidence, without private configuration.
- Prohibit silent self-review fallback where independence is promised. Separate
  delivery authorization from dispatch; preserve overriding holds, affected-evidence
  revalidation and combined human acceptance of UTs and logged departures.
- Preserve historical harness code and other internal-review routes. No runtime
  deployment, CI implementation or audit invocation is part of this change.

## v3.8.12 - 2026-10-24

- Permit evidenced, localized minor departures only during hands-off delivery of
  an agreed specification. Preserve architectural and major-product red lines,
  prohibit effort/difficulty shortcuts, assess cumulative effects against the
  original baseline, and require a decision log and final operator acceptance.
- Reconcile delivery, architecture and review rules without routing independent
  auditors into delivery workflow. Spikes retain separate authority within an
  upfront agreed stack; new ecosystems require an approved brief amendment.
- Require at least one meaningful UT per managed specification and all required
  UTs GREEN before acceptance, merge or closure. Update template schema to 10.
  This is a standards/review requirement; no new deterministic validator check
  or automatic migration of historical specifications is introduced.
- Keep the audit harness suspended. These changes do not introduce a rules engine,
  cloud execution or a replacement audit transport.

## v3.8.11 - 2026-10-24

- Make definition-audit, test-code-audit and code-audit self-audit skills only.
  Rewrite independent review as INDEPENDENT-AUDITOR.md, usable in a manual
  fresh session or an explicitly authorized isolated native sub-agent without
  inherited author conversation. The external audit harness remains suspended.
- Move delivery execution, record and closure instructions from shared
  standards into DELIVERY.md, and advisory routing into ADVICE.md. Keep shared
  engineering criteria free of routes into those workflows.
- Preserve former entry names as compatibility redirects. Select only the new
  independent entry and criteria in harness evidence; contract version 3
  replaces broader retained contexts without resetting review budgets.
- Reconcile the public quickstart, provider example, caller contract, skills
  and specification-template review evidence. Increment template schema to 9;
  do not rewrite existing specifications merely to update the version.

## v3.8.10 - 2026-10-24

- Select the explicitly independent fresh-context auditor before delivery
  routing. AUDIT loads shared safeguards and applicable review criteria without
  MAIN or workflow orchestration; SELF-AUDIT retains author review with an
  explicitly non-independent result. Automatic external auditing stays suspended.
- Reuse required text already read in full and retained unchanged. Route advice
  by project mode; keep non-SDLC advice and review outside delivery workflows.
- Centralize review criteria, gate orchestration, internal evidence, delivery
  continuation and documentation metadata. Preserve the former AUDITS body and
  history in a separately selected suspended transport reference.
- Restrict harness evidence to review references and select technologies from
  project declarations and original files. Exclude workflow documents from
  optional requests; replace legacy retained contexts without resetting budgets.
- Validate selection, forbidden reference requests, technology prerequisites,
  retained-context reuse and legacy-context replacement with local fixtures.
  Record preservation and verification boundaries in docs/instruction-routing.md.

## v3.8.9 - 2026-10-23

- Identify the current harness's home directory as the authority for deployed
  global instructions. Read them there only if not already read, and preserve
  their authority when the repository maintains a different source version.

## v3.8.8 - 2026-10-23

- Clarify the repository's role as maintainer of deployable agent instruction
  sets. Treat everything under `src/` as agent source code, not governing
  instructions for the session inspecting or editing it.

## v3.8.7 - 2026-10-19

- Recognize Automated Test (AT) records in the local validator and report a
  separate AT inventory count. Acceptance criteria remain distinct from tests.
- Require ATs and RTs to have RED/GREEN execution evidence, including COMMAND,
  before test-code review; require AT/RT/OT GREEN before delivery review.
  Preserve existing IDs, RT diagnostics and UT deferral rules.
- Align the four test categories across testing standards, schema, templates,
  workflow skills and CLI help. An AT-only change still requires test-code review.
- Exercise the compiled validator with AT-only and mixed-category records,
  readiness failures and schema errors; verify input files remain unchanged.

## v3.8.6 - 2026-10-18

- Suspend external auditing until explicitly re-enabled. All audit steps now
  run internally in the current session without an external attempt first.
- Add definition-audit, test-code-audit and code-audit skills with explicit
  scope, mode-specific readiness, review criteria and internal evidence contracts.
- Route definition, delivery, paired/emergency and spike workflows through the
  skills. Retain human gates, actual test evidence and harness-owned audit history.
- Reconcile global workflow guidance and caller help with the suspension.
- Document that the independent auditor is suspended and under review. A
  separate audit can be manually invoked in a fresh session on any supported
  agent harness through the relevant skill, without invoking the audit harness.

## v3.8.5 - 2026-10-17

- Require immediate current-session internal review when an eligible external
  audit fails or times out without a usable verdict. Apply the fallback across
  definition, delivery, paired, emergency, standalone and spike workflows.
- Record internal review separately from harness-owned audit evidence and permit
  otherwise-authorized continuation after internal PASS. Preserve readiness,
  valid external findings, human approval, test and closure requirements.
- Update workflow skills and caller help to prevent intervention diagnostics
  from becoming an unnecessary wait for permission to review internally.

## v3.8.4 - 2026-10-17

- Update the HTML-Preview submodule to upstream commit `ae3365c`, including
  native Org and Markdown conversion, annotation improvements, portable service
  lifecycle handling, local SVG rasterization, and diagram rendering.

## v3.8.3 - 2026-10-13

- Reject partial primary overrides that change harness or Hermes provider
  without a replacement model. Changing to Hermes also requires an explicit
  provider. Remove a partial project override to inherit the global route.
- Distinguish Codex error items from native tool operations, preserve model
  rejection through later warnings, keep Hermes finding text separate from
  native telemetry, and latch isolation failures until exit.
  Non-fatal Codex error and todo-list items do not reject an otherwise valid turn.
- Atomically claim the next audit round. Reject duplicate context owners and
  obsolete checkpoints or cooldown writes without holding locks during review.
- Apply bounded recovery, fallback, response correction and safe reporting to
  SDLC, standalone and spike audits. Standalone diagnostics use an ignored
  `.audit-diagnostics/` directory without creating an SDLC project or gate record.
- Reject symlinked diagnostic directories and non-private log-directory
  permissions before creating logs. Project roots and runtime parents writable
  by other users are refused; existing permissions are not altered.

## v3.8.2 - 2026-10-11

- Report bounded failure reasons and recovery actions to callers while keeping
  provider bodies, credentials, session identities and retry counts private.
- Classify context-limit rejection across Claude and Hermes, select fallback
  without repeating the oversized request, and avoid cooling a healthy route
  because one request was too large.
- Make authorized reset expire the current and recorded primary route
  cooldowns as well as resetting gate counters and context. Preserve history,
  unrelated routes and provider-owned credential state. Serialize reset and
  cooldown writes so obsolete invocations cannot restore a reset cooldown.

## v3.8.1 - 2026-10-11

- Preserve safe structured Hermes failure reasons, HTTP status and retryability
  in audit diagnostics and typed incidents; never accept a failed native turn's
  apparent verdict, including after context compression.
- Select one distinct fallback for permanent model, quota and provider errors,
  then stop failed recovery without repeated outer attempts or consuming a
  verdict round. Preserve the fallback opportunity when max_failures is one.
- Reject Claude Code short model aliases on Hermes Anthropic routes before
  native initialization, with explicit full-model-ID guidance. Document the
  separation between audit cooldowns and Hermes-owned credential exhaustion.

## v3.8.0 - 2026-10-11

- Add audit-wide total_timeout (15m), response_start_timeout (3m) and
  response_idle_timeout (2m), with unit-bearing duration strings such as 90s
  and project/global/environment overrides. Audit turns default to 10m.
- Bound provider recovery, fallback and reference fetches by one shared deadline;
  persist terminal managed lockout without accepting a late response as a verdict.
- Observe Hermes native content/reasoning callbacks through an embedded bridge
  using its installed runtime via offline uv. Retain native credentials and
  session persistence, disable tools/background review and clear inherited
  ephemeral instruction overlays. Development checks use locked Ruff and local
  native-interface fixtures, never hosted models.
- Keep recoverable timeout diagnostics distinct from terminal human-intervention
  messages, and document the new limits in help, standards and configuration.

## v3.7.0 - 2026-10-10

- Supply mandatory standards as verified text before every auditor's first
  review, independently of provider file tools. SDLC gates use gate and
  technology rules; non-SDLC reviews receive the full library; agent-spike
  reviews receive all coding and TDD/testing standards without SDLC workflow,
  gate or documentation requirements.
- Reject caller-selected standards and audit prompt overrides. Isolate native
  tools on all four audit adapters and serve additional standards through one
  hash-bound protocol. Codex audits retain credentials but ignore user configuration.
- Record context-bound standards delivery, reject duplicate fetches and
  invalidate cached verdicts lacking mandatory delivery evidence. Resume sends
  changed contents only; unconfirmed delivery or context loss requires a fresh
  package in a replacement context.
- Give each standards-fetch provider turn its configured timeout. Reject
  oversized caller context and provider prompts instead of trimming documents;
  transport Claude audit prompts over stdin.
- Resolve the executable's symlink target before locating the installed
  standards and prompt registry, including the `sdlc-audit` command alias.

## v3.6.1 - 2026-10-10

- List the hands-off spike route in the README delivery modes and the
  Quickstart variant workflows.

## v3.6.0 - 2026-10-10

- Add the operator-invoked `hands-off-spike` skill: the unattended counterpart
  to paired development. It first clarifies the objective in one question set,
  records a signed-off exploration brief, works hands-off on a never-merged
  spike branch, records experiments as one-off tests, and hands back findings
  for the operator to adopt through `define-change` or discard.
- Add `sdlc-harness --agent-spike`, which selects the existing standalone
  standards review inside an SDLC project so spike code is always
  independently reviewed without an SDLC gate, budget or `audits.yaml` record.
  The flag accepts only the audit phase and standalone options; SDLC gate
  behaviour is unchanged when it is absent.
- Extend `STANDALONE-AUDIT.md`, the harness guide and help, and MAIN's variant
  workflows to the spike route.

## v3.5.14 - 2026-10-09

- Require every test that needs `sudo`, including indirect invocations, to be an operator-executed user test and exclude it from automated regression packs and persistent automation.

## v3.5.13 - 2026-10-06

- Replace tools-disabled preloading of every installed standard with a bounded, hash-verified standards request inside the retained audit session.
- Keep the full standards inventory visible while sending project evidence first; reject unknown, repeated and malformed document requests.

## v3.5.12 - 2026-10-06

- Make the full installed SDLC Markdown inventory available as hashed audit evidence, while retaining mandatory gate-specific standards and standalone workflow exclusions.
- Supply verified evidence contents to both tools-disabled auditors, Hermes and Copilot, and require definition review to check the Org specification schema.

## v3.5.11 - 2026-10-06

- Supply installed core and selected technology standards automatically for
  managed audit gates, with gate-specific documentation and coding standards.
- Clarify `sdlc-audit --help` and audit routing: callers pass project evidence
  only; installed SDLC paths are not valid `--input` values.

## v3.5.10 - 2026-10-06

- Bind audits to the invocation Git root or non-Git directory and refuse
  caller-selected projects, evidence and records outside that tree.
- Exclude provider runtime and scratch-directory variants from project evidence
  while retaining legitimate hidden directories. Supply a bounded project file
  inventory so auditors can identify missing context without treating paths as
  reviewed contents.

## v3.5.9 - 2026-10-06

- Add a standalone `sdlc-audit --input FILE` route for projects without an
  SDLC profile. Supply coding, documentation and standalone routing standards
  automatically; keep its verdict separate from SDLC gates and records.
- Refuse audit project roots, evidence and explicit prompt registries under
  system temporary directories before provider startup, including symlinked
  paths. Document the limit of this deterministic path check.

## v3.5.8 - 2026-10-05

- Apply an interactively selected installation plan without a redundant final
  aggregate confirmation. Retain a separate confirmation only when replacing
  an unknown same-path provider configuration conflict.
- Move replaced provider and global configuration files to Trash before
  writing their merged replacements. Do not leave adjacent `.bak` files.

## v3.5.7 - 2026-10-05

- Replace the v2 Spec Kit and constitution routing in the public provider
  instruction template with v3 routing by `.sdlc/project.yaml`, falling back to
  `CODING.md` for code work in projects without a profile.
- Move the current installation, configuration, and repository-layout reference
  from the archived v3.5.2 README into `docs/CONFIGURATION.md`, add
  `active-harness` selection, remove retired focused audit skills from the
  layout, and repair the broken Quickstart configuration link.
- Correct the audit-record template to name the operator-authorized `--reset`
  that replaced `resume --reset-session` in v3.5.0.
- Express every standard's canary suffix in one form with a leading space,
  matching `MAIN.md`.

## v3.5.6 - 2026-10-05

- Replace unsupported installer claims of interactive, external-audit, and
  initializer readiness with the local facts actually validated: command-guard
  projection validity and external-audit adapter-command construction.
- Report a failed guard projection without making an unevaluated claim about
  the harness adapter or provider.

## v3.5.5 - 2026-10-04

- Detect installable harnesses from existing Codex, Claude, Copilot, and Hermes
  home directories, then ask which detected homes should receive native SDLC
  adapters.
- Use the shared top-level `active-harness` list in `~/.agents/sdlc.yaml` as a
  pre-authorized selection that bypasses the question, while skipping missing
  provider homes and retaining explicit `--agent` as an override.

## v3.5.4 - 2026-10-03

- Prefer shell mechanisms that leave `IFS` unchanged; prohibit global changes
  and manual save/restore sequences, and require justified exceptions to use
  command-scoped `read` assignments or subshell containment.
- Permit the exact operator-owned `~/.envrc` shell bootstrap while continuing
  to block arbitrary sourced files and commands following it that violate policy.
- Route native file operations and shell commands separately so patch prose and
  heredoc data do not trigger command-policy blocks.
- Parse shell syntax to catch prohibited commands after newlines, in command
  substitutions, and through nested shell strings; block `eval` and fail closed
  when the classifier is unavailable.
- Install the internal classifier with the shared hook and retain its
  provider-specific block responses and protected-file checks.

## v3.5.3 - 2026-10-01

- Recast the README as an onboarding guide with a short purpose, design
  history, quickstart, and explanations of the main workflow steps.
- Add an accessible v1 to v3 journey and a focused Spec Kit retrospective to
  the design learnings while retaining the detailed decision records.
- Preserve the previous detailed README under `docs/archive/` for historical
  and operational reference.
- Distinguish the SDLC and pinned HTML-Preview Go build requirements from
  running installed commands, and document the cross-platform `trash` command
  without requiring Homebrew.

## v3.5.2 - 2026-09-28

- Explain delivery readiness and frozen audit inputs in help and at each provider
  start. Changes during or after review invalidate the audit for the changed
  candidate; checks and evidence must be settled before review starts.
- Distinguish immediate loss of audit applicability from mutation detection after
  provider execution; preserve brief heartbeat output and existing gate prerequisites.

## v3.5.1 - 2026-09-28

- Allow authorized audit reset from running or interrupted state without process
  discovery. Retain history, findings and unrelated gate allowances.
- Reject obsolete checkpoints and results using context generations, with short
  file-scoped locks protecting reset and record updates across processes.
- Preserve other entries during concurrent writes and resolve record aliases to
  the same lock. Old provider requests may finish without publishing a verdict.

## v3.5.0 - 2026-09-23

- Select audit contexts automatically from work item, gate and record; remove
  public `--session` and replace `--reset-session` with authorized `--reset`.
- Count only valid verdicts against separate ticket-and-gate allowances. Internal
  failures default to three consecutive unusable responses, configurable through
  `delivery.audit.max_failures`; cache hits consume neither allowance.
- Clarify malformed responses inside the auditor context. Authentication failures
  immediately try fallback; failure there requires operator intervention.
- Retain bounded private response diagnostics under `.sdlc/audit-diagnostics/`,
  without exposing provider identities or internal retry counts to calling agents.
- Reset both gate counters and retire provider context while preserving history
  and logs; pre-reset verdicts do not satisfy the fresh audit from cache.
- Refresh audit help, standards, product documentation and four workflow skills.

## v3.4.5 - 2026-09-21

- Replace global cooldown state with project-local `.sdlc/cooldowns/` metadata,
  ignored by Git and keyed by the effective primary audit route.
- Default `delivery.audit.fallback.cool_off_period` to `1h`, with positive
  duration overrides in global or project configuration.
- Apply cooldown after unusable primary attempts across supported harnesses,
  without parsing provider reset messages. Preserve verdicts, history and budgets.
- Stop reading the v3.4.4 global store and its environment override; leave
  historical global files untouched. State is created on demand after installation.

## v3.4.4 - 2026-09-20

- Share recognized Claude session-limit reset deadlines across projects, using
  private runtime state under `~/.agent/sdlc/cooldowns`.
- Skip the cooled primary in favour of the configured audit fallback, without
  spending a round on the skip; restore primary eligibility after expiry.
- Preserve cached verdicts, session history and attempt budgets. Add isolated
  local regression coverage for routing, expiry and concurrent state updates.

## v3.4.3 - 2026-09-16

- Sweep the README, quickstart, standards, embedded help, and design learnings
  for current v3.4.2 terminology and examples.
- Add YAML frontmatter to the updated Markdown documentation and document the
  incremental adoption rule, while exempting verbatim embedded help sources.
- Replace the stale validator and audit examples and update the configuration
  example to the v3.4.2 release.

## v3.4.2 - 2026-09-16

- Add a concise Markdown authoring standard with required YAML frontmatter,
  portable GitHub-compatible basics, and an explicit raw-HTML prohibition.
- Require Markdown documents to carry title, document version, and last-updated
  metadata, while allowing projects to adopt the requirement incrementally.
- Preserve Org-native metadata and syntax through the existing `ORGMODE.md`
  route.

## v3.4.1 - 2026-09-16

- Restore explicit product-focused documentation rules and examples: preserve
  technical decisions and outcomes, not conversation narration or personal attribution.
- Clarify Vision, Architecture, specification and validation boundaries; align
  approval and user-test wording, with spec template schema 8 and validation schema 2.
- Require definition and final delivery-code reviews to apply DOCUMENTATION.md,
  including document purpose, impersonal voice and presentation standards.

## v3.4.0 - 2026-09-16

- Make `definition`, `test-code` and `delivery-code` explicit audit gates. Each
  implementation gate selects its readiness preflight automatically; the audit
  command rejects the old `implementation` gate and `--readiness-check` flag.
  The standalone validator retains `--readiness-check`.
- Preserve the shared implementation session, round allowance and audit history;
  return gate-specific envelopes and keep cached verdicts distinct between gates.
- Permit minimal execution-enabling test scaffolding, not target behaviour, and
  skip test-code review for approved changes without RTs. Retain meaningful RED
  requirements and prohibit reclassifying RTs to evade review.
- Require affected product documentation at the final delivery-code verdict,
  while preserving implement-first emergency work and retrospective spec review.
  Align skills, prompts, help and workflows; advance the spec template to schema 7.

## v3.3.1 - 2026-09-16

- Refuse test-code audit readiness when any RT is AMBER: every RT must have
  recorded RED or GREEN execution evidence. Deferred OT/UT records remain eligible
  with reasons. Apply the same check in the validator and audit harness, before
  provider invocation or round consumption; align help and the audit prompt.

## v3.3.0 - 2026-09-16

- Add `sdlc-validate`: read-only Org schema and test-code/delivery-code readiness
  checks with YAML inventory and actionable diagnostics. Invalid or incomplete
  records return nonzero before the harness invokes a model or spends a round.
- Version the spec template at schema 6 and validation template at schema 1:
  explicit `:ac:`/`:testdef:` tags, unique IDs, and canonical AMBER/RED/GREEN
  execution headings. Older active sheets must adopt the structure without
  losing history or inventing results; no automatic project rewrite occurs.
- Split normal implementation review into written test-code review before build
  and delivery-code review afterwards, retaining one implementation session and
  allowance. Record the stage in audit history; a test-code PASS is not delivery
  approval. Require RT/OT GREEN before final audit; only UTs may remain outstanding.
- Deploy the validator with compact embedded help. Preserve paired/emergency
  implement-first sequencing and use the same final readiness checks.

## v3.2.33 - 2026-09-14

- Establish a per-ticket operator-approved budget for metered hands-off OTs,
  using conservative estimates rather than billing integrations. Preserve the
  allowance across resumed delivery and continue unblocked work when an OT
  cannot run within budget. Defer UTs to the operator after other delivery work;
  configured audits remain separately authorized and metered RTs prohibited.

## v3.2.32 - 2026-09-14

- Administrative tag only: published against the v3.2.31 commit after a local
  commit-hook failure. Contains no OT-budget changes; use v3.2.33 for those.

## v3.2.31 - 2026-09-13

- Require `useful-be` to read the project's Vision and Architecture in full,
  following configured authorities or locating current documents when paths
  are absent. Surface missing or ambiguous authorities rather than substituting
  the README or work-item specification.

## v3.2.30 - 2026-09-13

- Audit normal delivery as a finished solution and test package, not per code edit.
  Address every finding before rerun: batch valid remediations, challenge incorrect
  or out-of-scope findings with evidence, and escalate doubtful or unresolved disputes.
  Require the auditor to reassess challenges explicitly without expanding scope.

## v3.2.29 - 2026-09-13

- Make audit help a compact usage-and-switches reference. Retain the detailed
  examples and recovery guide in installed `HARNESS.md`; avoid printing the
  options twice for subcommand help. Audit behaviour is unchanged.

## v3.2.28 - 2026-09-13

- Expose `sdlc-audit` on PATH as a symlink to the deployed `sdlc-harness`;
  replace an old audit command recoverably and preserve absolute-path skill routing.
- Trash recognized historical SDLC command retirement markers, including numbered
  variants and dangling links. Leave unrelated files and existing `.bak` files alone.

## v3.2.27 - 2026-09-13

- Add operator-authorized `sdlc-harness resume --reset-session` to reset a
  work item/gate's audit allowance without deleting its native session, findings,
  cached verdicts or lifetime history. Reset exits without a provider call;
  subsequent audits and fallback share the fresh configured allowance.
- Record timestamped budget boundaries separately from lifetime attempt numbers.
  Reject resets of missing or running records and retain bounded retry behaviour.

## v3.2.26 - 2026-09-13

- Use the configured audit fallback once after a provider attempt ends without
  a usable verdict, including subscription limits, timeout and malformed output.
  Preserve valid verdicts, local safety checks, retained fallback sessions and
  the shared round budget. Non-audit fallback remains authentication-only.
- Clear the temporary response before every attempt so failed-primary output
  cannot become a fallback verdict.
- Require `trash` for installation and move replaced or retired managed
  artefacts there instead of creating adjacent `.bak` files. Preserve adjacent
  backups for merged configuration, existing backup files, and initializer
  migration archives. Fail replacement when trashing fails or leaves the path.
- Verify replacement, recovery, symlinks, configuration backups and repeat-run
  behaviour using disposable local fixtures, without invoking the host's Trash.

## v3.2.25 - 2026-09-12

- Scale architecture scrutiny to risk and reversibility; preserve rationale for
  non-obvious decisions and accepted compromises within existing records.
- Check testability during definition and require applicable transition/end-state
  plans without banning justified coexistence or credible one-off/user tests.
- Prefer fewer new concepts and managed moving parts among suitable designs.
  Update definition-audit prompts and advance the spec template to schema 5.

## v3.2.24 - 2026-09-12

- Make definition audits explicitly assess scope expansion, over-engineering and
  template-driven complexity. Keep implementation review within the approved design.
- Advance the specification template to schema 4: omit irrelevant design
  subsections rather than inventing machinery to fill them; retain security impact.

## v3.2.23 - 2026-09-12

- Add a routed architecture standard for proportionate design, component reuse,
  responsibilities and boundaries. Strengthen both audit prompts to verify
  significant design decisions without authorizing scope expansion.
- Advance the specification template to schema 3 with solution-design headings
  for decomposition, shared behaviour, mechanisms and design verification.
  Routine implementation choices do not authorize departures from approved design.
- Replace the misleading legacy AC status HOLD/HOLDING with VALID in canonical
  templates, migration and repair instructions, and importer output. Validity
  means applicable, not blocked, and does not assert that tests passed.
- Retain old generated labels as legacy-parser inputs and update the known old
  legacy Org type declaration during consolidation. Preserve test results,
  qualifications, normal work lifecycle and historical records.

## v3.2.22 - 2026-09-12

- Select the definition-configured harness/provider/model for legacy ticket
  migration as well as AC conversion and repair. Remove the migration skill's
  stale Luna preference; audit configuration and its defaults are unchanged.
- Resume interrupted initialization after the primary branch advances. From
  master/main, warn and ask y/n before returning to the sole migration branch;
  preserve native Git conflict checks and reject ambiguous or unrelated history.

## v3.2.21 - 2026-09-12

- Invoke ticket migration directly with the audit-configured agent as a writer,
  not an auditor. Support Codex, Hermes and Claude without disabling native
  command policies; other adapters retain manual handoff.
- Route AC conversion and repair through the definition-configured agent while
  preserving deterministic validation and canonical-ledger consolidation.
- Offer an unperformed ticket migration again after an interrupted initializer
  resumes. Verify routing, failures and resume using local regression doubles.

## v3.2.20 - 2026-09-12

- Define batch annotation review: preserve dispositions and revision trace in
  `feedback.yaml`, reconcile the specification and remove only resolved feedback.
- Reject any remaining semantic annotation records at the definition gate,
  including resolved or empty blocks; keep human feedback separate from audits.
- Advance the specification template to schema 2 for this authoring contract.
  Annotation encoding and the feedback YAML schema remain unfinalized; no parser
  or previewer code changes are included.

## v3.2.19 - 2026-09-12

- Refresh the HTML-Preview submodule to upstream revision `8231df3`, including
  document navigation, metadata presentation and Org folding refinements.
- Record the distinction between local orchestration checks, native one-off
  probes, independent audits and deployment verification.

## v3.2.18 - 2026-09-12

- Recover recorded Claude sessions explicitly reported missing, and replace
  contexts when the configured harness/model changes. Preserve findings,
  retired identities and the existing round budget.
- Add whole-tuple phase fallbacks for explicit authentication failures, with
  project override/disable semantics and retained fallback-session reuse.
- Cache validated PASS, FAIL and PROVISIONAL PASS responses by a versioned
  SHA-256 request key covering all supplied evidence, prompts and model settings.
  Identical requests consume no provider call or audit round; incidents are not cached.
- Use native Hermes chat/resume and stderr session identity. Supply verified
  UTF-8 evidence through stdin with tools disabled, without retained file copies.
- Keep client agents outside harness internals and model troubleshooting; use
  documented recovery and report unresolved diagnostics without speculative causes.
- Tell auditors explicitly that session identity, recovery and cache lookup
  belong to the harness; return findings without starting nested audits.
- Verify recovery and caching through explicitly invoked one-off checks and
  bounded native probes, not new regression-pack or metered CI entries.

## v3.2.17 - 2026-09-12

- Start spec-template versioning at `#+SCHEMA: 1`, independently of the SDLC
  release. New specifications copy it; existing specs are not silently upgraded.
- Make the Synopsis scannable with eight outlined categories and short bullets;
  demonstrate selective functional emphasis and compact, traceable test cases.
  Give detailed contracts one home, keep security impact mandatory, and place
  the folded hands-off log last without a live-looking dummy invocation.
- Remove copied definition-gate metadata and agent-created audit records. Align
  definition, delivery and README instructions around harness-owned `audits.yaml`,
  explicit operator approval, lifecycle state and delivery holds.

## v3.2.16 - 2026-09-12

- Name the specification's opening section Synopsis while retaining the
  change-specific document title, summary anchor and summary-to-detail contract.
  Align the canonical template, specification standards and definition skill.

## v3.2.15 - 2026-09-12

- Grant Claude exact invocation-local Read permissions for supplied audit evidence
  on start and resume, including external files and resolved aliases. Preserve
  existing read-only tools, plan mode and native denial rules.

## v3.2.14 - 2026-09-12

- Add quickstart guidance for separate driving and auditing agents, capability-led
  auditor selection, and provider authentication/billing constraints.
- Record W010 - Enforce harness filesystem write boundaries as a separate future
  change. No harness settings or enforcement code are changed in this release.

## v3.2.13 - 2026-09-12

- Make project scope and the cwd write boundary explicit in MAIN. Consulting an
  external authority does not authorize work on its owning project. No harness
  security settings are changed by this documentation rule.
- Preserve a bounded multiline provider-error tail; verify split native-session
  records checkpoint exactly once. Add revision and requirement traceability
  to the one-off output check. Retain the resumed audit evidence in its canonical
  record after operator-restored authentication.

## v3.2.12 - 2026-09-12

- Stream Claude audit events and relay bounded provider progress and error
  diagnostics to stderr across adapters, including unsuccessful exits and
  timeouts. Preserve final-response-only stdout and reject Claude error
  envelopes even after zero exit. Bound captured output to 16 MiB.
- Retain the previously requested Claude Read-only tool selection with plan-mode
  permissions for original-path evidence.
- Local harness/CLI race tests, vet and lint pass. One live invocation exposed an
  OAuth-expired error promptly; successful external qualification awaits restored
  provider authentication.

## v3.2.11 - 2026-09-12

- Clarify paired and emergency ticket timing and implementation-first auditing.
  Audit test code and production code together, then review the consolidated
  specification, design, and test definitions retrospectively in the separate
  definition session. Route behaviour/design changes to the operator; retain
  normal delivery and the documentation-only ticket exemption.

- Add W008 goal-backed delivery instructions and a read-only `goal-config`
  resolver. Schema defaults are 20 continuation turns and 100,000 Codex tokens;
  project/global overrides accept validated thousands grouping, rejecting raw
  decimal spellings before YAML coercion. Native activation remains
  capability-dependent, with explicit operator fallback and real-task tests pending.

- Begin W007, a paired, undeployed Claude safe-mode auditor prototype with no
  operational tools, structured YAML output and bounded start/resume invocations.
  Local response checks and the tiny live start/resume probe pass. A separate
  native Read-permission probe permits one original synthetic file and refuses
  an unlisted sibling and a symlink to it. Same-session resume reads changed
  fixture content and retains both denials; production file isolation remains
  unqualified. Claude's internal structured-output tool remains available.
  A first real change-scoped qualification timed out at five minutes without
  findings; all observed reads stayed in scope and original inputs were unchanged.

- Checkpoint native auditor session IDs and original-file evidence manifests
  before a verdict, retaining them through timeouts without inventing PASS or FAIL.
- Count interrupted invocations against `delivery.audit.max_rounds`; report
  whether the same session can be resumed or operator recovery is required.
- Add YAML-driven timeout diagnostics and continuation prompts: hands-off callers
  resume within bounds, and auditors reuse unchanged evidence still understood.
- Clarify the exception for unchanged evidence after timeout without relaxing
  remediation of genuine FAIL findings. Keep prior audit history intact.

## v3.2.10 - 2026-09-10

- Replaced temporary audit document bundles with original paths and bounded
  SHA-256 hashing. Recorded rounds retain evidence manifests in `audits.yaml`;
  resumed sessions receive added, changed, unchanged, and omitted input metadata.
- Retained before/after integrity checks and session mappings; older records
  without hashes receive a full evidence pass without replacing their session.
- Documented evidence reuse, read-only boundaries, and temporary result cleanup.
- Synchronized heartbeat and provider diagnostic writes after local race checks
  exposed concurrent access to the shared output stream.

## v3.2.9 - 2026-09-10

- Restored `HTML_PREVIEW_TOOL` as an optional executable override for document
  review. Unset or empty values use the bundled `htmlpreview` default; workflow
  skills follow the shared selection rule.

## v3.2.8 - 2026-09-10

- Added `make sync`: refresh the HTML-Preview submodule from upstream and run
  its own installer to update the installed previewer, then commit local
  changes and the updated pin, and pull and push the SDLC branch.
  Unchanged runs skip the commit; errors stop synchronization.

## v3.2.7 - 2026-09-10

- Adopted `tigger-developer/HTML-Preview` as a pinned submodule and the shared
  document previewer. `make install` initializes it and invokes its own installer
  only when `htmlpreview` is absent from PATH.
- Replaced the remaining active `sdlc-preview` instruction, retired old installed
  commands with recoverable backups, and documented automatic Markdown and Org
  preview setup without a preview-tool environment variable.

## v3.2.6 - 2026-09-09

- Aligned v3 templates and harness examples on `WNNN-descriptor` work-item
  paths, and documented preservation of established numbering in migrated
  projects.

## v3.2.5 - 2026-09-08

- Added explicit harness liveness output at start and every 30 seconds while an
  external context is running, without treating silence as a verdict.

## v3.2.4 - 2026-09-08

- Updated the README and learnings to document harness-only audit persistence,
  legacy `audits.org` conversion, and failure on duplicated audit state.

## v3.2.3 - 2026-09-08

- Clarified that the external audit prompt returns findings to the harness and
  never edits `audits.yaml` or any other project file directly.

## v3.2.2 - 2026-09-08

- Migrated legacy sibling `audits.org` records into preserved `audits.yaml`
  evidence and reject duplicated audit state in audited artefacts.

## v3.2.1 - 2026-09-08

- Refuse audit-session resumption once `delivery.audit.max_rounds` has been
  reached; the harness now returns control for an operator decision.

## v3.2.0 - 2026-09-08

- Replaced deployable individual audit skills with YAML-configured composite
  prompts owned by `sdlc-harness`.
- Added retained per-work-item audit sessions and bounded round accounting in
  `audits.yaml`.
- Made `audits.yaml` the sole audit-state authority, including findings and
  remediation; added schema-driven `SDLC_AUDIT_MAX_ROUNDS` configuration.
- Added explicit definition and implementation gate selection to the harness;
  implementation audits no longer reopen signed-off definitions.

## v3.1.22 - 2026-09-08

- Marked HANDS-OFF progress handbacks as explicit contract violations while executable work remains.

## v3.1.21 - 2026-09-08

- Standardized composite audit success as `PASS` or `PROVISIONAL PASS` and rejected standalone `PROVISIONAL`.

## v3.1.20 - 2026-09-08

- Rewrote `sdlc-harness` help for concise, explicit start/resume and session-ID usage.
- Clarified the composite audit skills' external-session invocation sequence.

## v3.1.19 - 2026-09-08

- Reject supplied session IDs on fresh harness starts; resume requires the captured external session ID.

## v3.1.18 - 2026-09-08

- Clarified that `start` must omit `--session` and that `resume` requires the exact external `SESSION_ID`.

## v3.1.17 - 2026-09-08

- Added embedded, detailed `sdlc-harness` help with explicit external-session resume examples.
- Required composite audit skills to read the harness help before their first external invocation.

## v3.1.16 - 2026-09-08

- Clarified per-session audit-round accounting and required complete remediation before reruns.

## v3.1.15 - 2026-09-08

- Allow explicitly invoked HANDS-OFF definition runs while retaining ATTENDED as the default.

## v3.1.14 - 2026-09-08

- Restored the stronger MODE DELIVER continuation contract for HANDS-OFF:
  control-transfer handbacks are prohibited while executable work remains, and
  progress or status reports are explicitly non-terminal.

## v3.1.13 - 2026-09-08

- Removed duplicated absolute-path instructions from individual audit skills;
  canonical executable invocation remains governed centrally by `MAIN.md`.

## v3.1.12 - 2026-09-08

- Required composite audit skills to resolve `sdlc-harness` to an absolute
  canonical path instead of relying on `PATH`.

## v3.1.11 - 2026-09-08

- Recorded the CI reproducibility lesson for the preferred Web linters in
  `LEARNINGS.md`.

## v3.1.10 - 2026-09-08

- Set preferred Web linters to `tidy-html5`/`tidy`, `oxlint`, and Biome, with
  CI provisioning guidance for Homebrew, Nix, and Debian/Ubuntu environments.

## v3.1.9 - 2026-09-08

- Foundation audits now use the configured specification harness, provider, and
  model rather than the ordinary audit configuration.

## v3.1.8 - 2026-09-08

- Added `audit-project-foundation`, a bounded two-context gate for greenfield
  Vision and Architecture before feature definition.

## v3.1.7 - 2026-09-08

- Added `define-project-foundation` for greenfield projects. It asks bounded,
  categorized discovery questions, loads technology standards as technologies
  are identified, drafts Vision and Architecture authorities, and records a
  foundation review before operator sign-off.

## v3.1.6 - 2026-09-08

- Strengthened Web and Node standards: Node.js/npm are last-choice architectural
  dependencies, require explicit human permission, and must be justified after
  safer alternatives are exhausted. Web guidance no longer recommends adding
  npm tooling solely for CSS linting.

## v3.1.5 - 2026-09-08

- Renamed the specification decision-log section to `Hands-off mode decision
  log` and defined timestamped, tagged Org subtrees for each hands-off
  invocation.

## v3.1.1 - 2026-09-08

- Added explicit attended and hands-off delivery modes. Definition remains
  attended; delivery asks one preflight question set and then continues in
  hands-off mode unless the operator selects attended. Progress, commits,
  warnings, and ordinary audit remediation are non-terminal in hands-off mode.
- Hands-off delivery now declares its active mode and warns that an interruption
  or resumed interaction returns it to attended mode until `HANDS-OFF` is
  invoked again.
- Hands-off delivery now treats questions and routine uncertainty as
  non-terminal: the agent must make and record a sensible reversible assumption
  within the signed-off boundaries whenever possible.
- Hands-off delivery explicitly assumes that no human is available during the
  delivery window and must not pause merely to await a response.
- Added a `Decision Log (Hands-off delivery only)` section to the canonical
  specification template for recording bounded, reversible runtime assumptions.

## v3.1.0 - 2026-09-07

- Added native SDLC v3 support for Codex, Claude Code, GitHub Copilot CLI, and
  Hermes through one canonical global skill source and provider-native links.
- Added fixed, capability-aware Go harness adapters with YAML configuration
  precedence, model and provider filtering, immutable evidence bundles, stable
  session identities, exact-context resume, bounded timeouts, and fail-closed
  result parsing. Installer verification now checks both native guard delivery
  and each detected harness adapter before reporting readiness; regression
  coverage exercises the full four-harness start, resume, timeout, exit, and
  empty-response matrix.
- Restored the canonical command guard across all four native hook mechanisms;
  corrected command-position parsing, option-bearing wrappers, false positives
  in ordinary argument data, exact `.env` reads, nested command chains, and
  malformed or unknown payload handling.
- Preserved cleanup and configuration-recovery failures instead of discarding
  them, and normalized phase names before enforcing composite audit verdicts.
- Routed archived Spec Kit classification through the selected audit harness and
  added an explicit interactive handoff where initializer mutation cannot be
  confined by the selected adapter.
- Deployed `sdlc-harness` as an internal framework helper without exposing it on
  the global command path, and made both composite audit skills use it for their
  single retained external context.
- Retired the bundled `sdlc-preview` utility and preview template; document
  rendering is now supplied by the project's chosen viewer or submodule.

## v3.0.10 - 2026-09-07

- Replaced the routine model-backed technology assessment in `sdlc-init` with
  deterministic YAML heuristics over the bounded Git inventory. Detected
  technologies remain preselected recommendations requiring operator
  confirmation. Every installed technology standard must have a valid detector
  rule before initialization may mutate a project.
- Added `--override-global-config`; populated user-level defaults are now
  inherited silently and remain absent from the project profile unless the
  operator requests and selects an override.
- Added `--no-agent-scan` for migrations that must preserve archived Spec Kit
  specifications as unresolved `REVIEW` work without semantic classification.
- Added Lua standards covering appropriate selection, language and host
  boundaries, strengths and weaknesses, common libraries, Hammerspoon, CLI
  contracts, security, verification, and anti-patterns. Lua source and
  LuaRocks files now participate in deterministic technology detection.

## v3.0.9 - 2026-09-07

- Kept `sdlc-install` repository-internal and expanded the help for every
  operator-facing command to explain its purpose, scope, and relationship to
  the other SDLC commands.
- Moved installed command binaries under `~/.agents/sdlc/bin` and made the
  global `~/.local/bin` entries point to those deployed copies instead of the
  mutable source checkout.
- Moved global-command creation and retirement into the same confirmed
  installation plan as standards and skills. Declining installation therefore
  makes no command-path changes, and an unchanged rerun remains a no-op.

## v3.0.8 - 2026-09-07

- Renamed the once-only project initialization command from
  `sdlc-project-init` to `sdlc-init` across the executable, help and error
  output, installer, current documentation, architecture, and migration skill.
- `make install` now installs `sdlc-init` and retires an existing
  `sdlc-project-init` command to an adjacent recoverable backup.

## v3.0.7 - 2026-09-07

- Made the canonical Org specification template enforce a concise,
  change-specific title instead of permitting generic titles such as "Spec
  sheet".
- Baked the ADHD-oriented ABC presentation contract into specification
  authoring and audit: native Org headline hierarchy, description lists for
  labelled facts, bullets for distinct claims, and sparse bold emphasis on the
  functional semantic spine.
- Converted the template's bold pseudo-labels to native Org description lists,
  reserving visual emphasis for the states, actions, qualifiers, boundaries,
  and outcomes needed for rapid scanning.

## v3.0.6 - 2026-09-07

- Corrected the Fish CLI requirements to state the complete SDLC switch
  contract: equivalent `-h` and `--help`, `--version`, and `--dry-run` where a
  command's effects can be previewed faithfully.

## v3.0.5 - 2026-09-07

- Added Fish as an automatically discoverable technology standard covering its
  non-POSIX language boundary, complexity limits, preferred builtins and
  ecosystem tools, startup configuration, functions, variables and lists,
  command failure, file and service safety, formatting, testing, and common
  anti-patterns.
- Split progressive routing and the default tooling table between Fish and
  Bash or POSIX-style shell work. Fish no longer requires agents to load the
  Bash-focused `SHELL.md` unless a project maintains both languages.

## v3.0.4 - 2026-09-06

- When the deterministic legacy-ledger importer cannot safely interpret
  `docs/ACs.org`, `sdlc-project-init` now invokes one bounded headless Codex
  repair using the configured audit model. The repair is restricted to the
  ledger, follows the canonical Org template, and must pass the same importer
  validation before initialization resumes.
- A failed, incomplete, or still-invalid repair stops initialization without
  merging or deleting the source ledger. Canonical ledgers continue without an
  agent call.

## v3.0.3 - 2026-09-06

- Prevent resumed initialization from adding a second legacy acceptance-criteria
  section when the imported canonical heading has different presentation
  spacing from the work-ledger template.

## v3.0.2 - 2026-09-06

- Resume an interrupted `sdlc-project-init` when its current migration branch,
  dated archive branch, source generation, and primary branch can be recovered
  unambiguously. Reuse already archived Spec Kit work instead of creating
  replacement branches.
- Accept the legacy Org status form `*HOLDING.*` and normalize it to `HOLD`.
  Unknown status values and ambiguous recovery state still stop migration.

## v3.0.1 - 2026-09-06

Legacy acceptance-criteria migration now removes the known obsolete Spec Kit
authority sentence whether it occupies its own paragraph or follows adjacent
legacy authority text. Other Spec Kit references remain preserved and continue
to require operator review because their meaning cannot be inferred safely.

## v3.0.0 - 2026-09-06

### SDLC v3 redesign

SDLC v3 follows a production failure of the combined v2 and Spec Kit workflow,
not a speculative framework change. Despite more than a dozen process
refinements, defining and delivering ordinary work repeatedly required five to
ten fresh-context audits. Each auditor reloaded the project and engineering
context, incurring real model cost, while the operator experienced roughly four
times the earlier definition and delivery time.

The cost impact was material for an independent developer. The operator rarely
exhausted the weekly allowance of a Codex subscription costing €90 ($105) per
month before adopting Spec Kit. The combined workflow consumed that allowance
in one afternoon, requiring an upgrade to €180 ($210) per month merely to
continue, while the resulting delivery experience remained unacceptable.

The final trigger was a small script change whose implementation was comparable
to a one-line operator edit. The workflow generated about 1,400 lines of
artefacts and ran nine audits, including five test-and-build delivery audits,
before the delivery gate failed without producing a delivered change.

Replaced the Spec Kit delivery dependency with a lean, standalone workflow:

- one context-independent Org specification containing context, acceptance
  criteria, traced test definitions, edge cases, and solution design;
- one combined definition gate and one combined implementation gate, each
  limited to the authoring context and one retained external Codex context;
- global workflow skills with no project-local copies;
- once-only initialization and migration for new, SDLC v1, and SDLC v2
  projects using `.sdlc/project.yaml`, `docs/work.org`, and preserved archive
  branches;
- YAML global and project configuration in place of SDLC settings in `.env`;
- an explicit format boundary: YAML for configuration, Org for work and
  specifications, and Markdown for explanatory documentation, with the work
  ledger's TODO keyword as the sole current lifecycle state;
- schema-driven configuration, deterministic multi-select discovery of README,
  vision, and architecture documents with in-place rescanning, and automatic
  `docs/work.org` plus legacy-ledger requirement authorities;
- temporary structured YAML handoff and interruption detection under the
  project-owned, Git-ignored `.sdlc/.init/` directory, without using private
  `.git` storage, external-audit timeout configuration, and one-time removal of
  migrated SDLC keys from `.env` without exposing or changing unrelated values;
- lossless v2 migration by preserving the exact source on the dated archive
  branch, moving active Spec Kit state out of the live workflow, preserving
  unrelated project integrations, classifying every archived
  specification through one bounded audit-model pass, rendering the canonical
  work ledger deterministically, and allocating v3 work IDs above historical
  work, requirement, test, and ticket numbers;
- removal of active Spec Kit artefacts and the standalone multi-harness audit
  runner; and
- a macOS and Linux Pandoc preview utility for Markdown and Org artefacts whose
  delayed cleanup accepts only owned generated previews.

Retained the provider-neutral engineering standards, SDLC v1 RT/UT/OT and TDD
definitions, focused audit criteria, paired development, `BYPASS-GATE-7`, and
the lossless legacy-ticket migration workflow. The first v3 release supports
Codex with OpenAI models while unsupported provider copies and hooks are
retired.

Declining the optional SDLC v1 ticket pre-migration now continues project
initialization. A canonical `.sdlc/.gitignore` prevents interrupted
initialization state under `.sdlc/.init/` from entering commits.

Standardized initializer prompts with blank-line separation and one shared
`[x]` and `[ ]` choice renderer. Questions and valid options remain defined by
the YAML schema; authority selection retains its separate toggle and rescan
behaviour.

The initializer now suppresses Git's per-file migration commit inventory by
default and prints one concise commit summary. `VERBOSE=1` retains the full Git
output, while commit failures always replay captured diagnostics.

The primary `define-change` and `deliver-change` skills now own their complete
local-remediation and retained-external-audit gates. A delivery starts from the
current lifecycle status recorded in `docs/work.org` plus the audited and
operator-approved definition recorded in `spec.org`; it does not rerun
definition audits.

Split the ambiguous `audit-tests` skill into `audit-test-definitions` for the
pre-implementation test strategy and `audit-test-code` for implemented tests and
execution evidence. Both remain independently invocable alongside the other
focused audits. Installation retires the obsolete global `audit-tests` skill.

The exact `BYPASS-GATE-7` operator token now explicitly invokes the
`emergency-change` workflow rather than merely enabling an unnamed route.

Consolidated legacy acceptance criteria into the project work ledger during
initialization. `docs/work.org` is now the sole requirement authority and may
pre-exist migration; initialization preserves its content, adds only missing
structure and records, folds the complete canonical `docs/ACs.org` hierarchy
beneath `Legacy Acceptance Criteria (SDLC v1)`, then removes the redundant
ledger. Added the idempotent standalone `sdlc-merge-legacy-acs` command for
projects initialized before this change.

Standardized `docs/work.org` around one `Work items` section. Its TODO keyword
is the sole lifecycle state, tags classify work, and properties retain stable
metadata. Legacy AC status is promoted to the AC headline under an inherited
`legacy` tag; the duplicate Status field is removed while qualifications remain
visible. V2 migration removes the obsolete top-level Status field from archived
Spec Kit specifications after preserving the exact pre-migration state on the
archive branch.

Added one bounded, read-only technology assessment before the schema-driven
technology question. It uses the configured audit model, recommends only
dynamically discovered technology standards, excludes archived, generated,
vendored, framework, and incidental files, and presents its evidence-backed
choices as operator-editable defaults. Blank projects and unavailable model
runs fall back to the required manual selection.

Every schema-driven response now prints its validated resolved value before the
next question. Multi-choice input toggles the named or numbered choices,
redraws their complete `[x]` state, and requires Enter to confirm. The final
concise confirmation makes the accepted interpretation visibly auditable.

Legacy acceptance-criteria import now removes the exact obsolete v2 statement
that assigns current requirement authority to Spec Kit Markdown artefacts. The
normalizer preserves the corresponding SDLC v3 Org authority statement and all
other legacy content. Any other case-insensitive `spec.*kit` match in the
imported subtree is preserved and reported with its line number for operator
review instead of being silently reinterpreted.

Added Rust as an automatically discoverable technology standard, covering Cargo
reproducibility, idiomatic API and ownership design, common architectures,
async and concurrency discipline, errors, unsafe and FFI boundaries, provider
SDK isolation, testing, security scanning, established ecosystem libraries, and
Rust-specific anti-patterns. Rust deployables now use `cargo audit` as their
preferred `make vulncheck` scanner, with a fail-closed canonical target that
requires the scanner and committed `Cargo.lock` instead of installing or
generating either during the gate.

Validated the migration model through the first end-to-end SDLC v2 project
migration: the pre-migration state remains recoverable, superseded Spec Kit
state is archived, unfinished work remains explicitly classified rather than
being forced through delivery, and the live project has one current work and
requirement authority.

Added repository-level agent instructions requiring each SDLC modification to
end in a semantic-version release, annotated Git tag, and branch-and-tag push.
Corrections made before a pending tag remain part of that release rather than
causing artificial version churn.

The installer now records the deployed release in `~/.agents/sdlc.yaml` from
the latest semantic-version tag reachable from the build commit, while
preserving every unrelated global setting. Configuration schema `version: 3`
remains distinct from the installed `release`. New project profiles no longer
duplicate an SDLC revision that would become stale as the global framework is
updated.

## v2.1.0 - 2026-09-05

Defined the intended replacement for the four separately approved Spec Kit
definition phases: one lean unified specification containing the scan-friendly
summary, requirements, traced test definitions, and concise solution design.
The proposed workflow uses an author preflight, one combined definition audit,
one operator checkpoint, TDD implementation, and one combined implementation
audit. The existing specialist audit contracts remain authoritative while the
composite audit mechanics are settled and implemented.

Paired development now treats each explicit iteration instruction as its
working specification and consolidates durable authority and user validation at
closure without imposing the normal pre-implementation definition gate
retrospectively. `BYPASS-GATE-7` now records its temporary specification and
reconciles the verified result into the same durable shape while retaining its
focused test and code-audit obligations.

Added `sdlc-project-update`, a forced no-launch project refresh command. It
reinstalls a changed SDLC preset, recomposes project-local Spec Kit skills, and
idempotently advances the constitution's single adopted SDLC revision to the
release embedded in the deployed executable. It refuses unversioned builds and
missing or ambiguous revision fields, and leaves the constitution change for
project review and commit.

Brownfield initialization now recognizes an SDLC v1 `docs/ACs.md` ledger,
performs a bounded `gh issue list` probe, and offers to invoke the legacy-ticket
migration skill through the configured audit harness, provider where supported,
and model before creating Spec Kit infrastructure. It verifies issue closure
and the canonical `docs/ACs.org` replacement before continuing.
`sdlc-project-update` never enters this migration path and refreshes every
project-local skill adapter so its instructions continue to resolve through the
canonical `~/.agents/sdlc` root.

## v2.0.11 - 2026-09-05

Spec Kit command contributions are now stable project-local adapters that read
the current full instructions from the canonical `~/.agents/sdlc` root. Once an
existing project refreshes its preset, ordinary command changes propagate with
`make install` without reinitialization, project inventories, or symlinks.

The specification command now reads the canonical SDLC specification template
directly. Removing that template from runtime preset composition avoids the
PyYAML resolver failure during `$speckit-specify`.

## v2.0.10 - 2026-09-05

Identifiers are now permanently reserved within their established namespace
from first assignment. Specification and test creation must allocate sequential
identifiers above the highest value found across active artefacts, archives, and
version history; deletion, abandonment, retirement, or supersession never makes
an identifier available again. Specification and test audits reject reuse shown
by their supplied evidence.

## v2.0.9 - 2026-09-05

Specification creation now treats command text as a brief rather than presumed
complete requirements. It asks one bounded batch of ordinary-prose questions
when outcome, scope, validation, or material risk remains unresolved, selects a
Compact or Full feature profile, and rejects requirements without operator or
approved-source authority. The specification audit now checks both omissions
and unsupported elaboration.

Testing standards now distinguish verified third-party contract doubles from
invented simulations, accept human validation where it is the only credible
evidence, and require live-service one-off tests to declare authorization,
effects, call and retry limits, timeout, cost, cleanup, and stop conditions.
The test audit enforces those boundaries without admitting metered checks into
persistent regression automation.

Added schema-driven `SDLC_BRANCH_STRATEGY` configuration with `current` and
`feature` choices. Global defaults remain in `~/.agents/.env` and apply wherever
a project has no override. Generated constitutions expose the resolved policy
without requiring agents to read protected `.env` files.

Staged Spec Kit phase commands now load the Git synchronization contract, pull
at entry, and pull then push committed phase artefacts after effective audit
PASS. Feature branches are published through an existing remote;
synchronization may be tracked asynchronously without turning transient network
failure into a false audit failure or idle handback.

Audit invocations now resolve `SDLC_AUDIT_TIMEOUT` from process, project, or
user configuration and accept a one-run `--timeout` override. The default hard
process timeout and Hermes run budget are reduced from fifteen to five minutes.

Moved the specification Change digest from an unreliable chat-only handback
into the opening `Specification Summary` of every `spec.md`. The fixed
ADHD-friendly structure records Outcome, Before, After, Changes, Unchanged, Edge
cases, Decisions, Evidence, and Next step, followed by an exact `***` section
break. Specification creation and clarification keep it synchronized; the
independent specification audit blocks additions, contradictions, and material
omissions against the detailed specification.

## v2.0.8 - 2026-09-04

Added an automatically discoverable JavaScript and TypeScript technology
standard covering strict typing, modules, asynchronous work, input safety,
plugin lifecycle, build tooling, testing, and vulnerability checking. Extracted
language-wide rules from the browser-focused Web standard, linked the Node and
Shell standards to the new authority, and documented the expected selections
for host-application plugins such as Obsidian.

Specification approval handbacks now include a chat-only, ADHD-friendly Change
digest covering current and required behaviour, precise changes, preserved
scope, edge cases, decisions, evidence, and the next action. The digest remains
a presentation of the audited `spec.md`, never a parallel authority; any gap it
exposes must be corrected and re-audited in the specification first.

## v2.0.7 - 2026-09-03

Reduced loaded instruction repetition without weakening entry-point safety.
Canonical-root bootstraps retain the literal path, no-search rule, and exact
failure response; Spec Kit commands now defer convergence detail to the
canonical audit standard they already load. Moved the complete
operator-only `BYPASS-GATE-7` procedure from universal `MAIN.md` into the routed
`EMERGENCY.md` standard while retaining its exact-token guard in `MAIN.md`.

Compressed the specification command's duplicate ABC guidance, the shell
`IFS` rationale, and repeated vulnerability-target wording while preserving a
concrete shell failure example, stack-specific scanners and inputs, and the
non-mutating fail-closed security contract.

Added a cross-cutting API technology standard for providers, consumers,
webhooks, compatibility, lifecycle, observability, contract testing, and common
antipatterns. Progressive loading now selects it for API and service-integration
work without conflating machine interfaces with browser-facing web standards.

Refined Spec Kit's repetitive stock specification layout with a concise SDLC
template governed by an Accurate, Brief, and Clear presentation contract. The
template retains the concepts consumed by later Spec Kit commands while keeping
user stories brief, putting concrete behaviour in acceptance scenarios, and
giving functional requirements and success criteria distinct jobs. Added a
fictional scheduled-report example, scan-friendly bullets, semantic-spine
bolding, and unbolded uppercase acceptance-scenario signposts. The specification
command and independent audit enforce the same contract.

## v2.0.6 - 2026-09-03

Moved project-initializer configuration metadata into a strictly validated YAML
schema. Fixed choices now use deterministic numbered prompts, while resolved
fields skip prompting. Added separate specification, build, and audit harnesses,
each falling back to the default harness, and made the specification harness
control Spec Kit integration and constitution generation. Configuration now
resolves in CLI, process-environment, project, user, then fallback order.

User and project `.env` files are now evaluated by one allowlisted Bash wrapper.
The Go initializer and audit runner consume only its normalized SDLC fields and
do not interpret shell expressions. The audit runner now honours process
environment overrides and falls back from `SDLC_AUDIT_HARNESS` to
`SDLC_AGENT_HARNESS`. It invokes the selected Hermes, Codex, or Claude harness.
Across all phases, provider fields apply only to harnesses that accept explicit
provider selection; other harnesses ignore them and use their native provider.

Added explicit `none`, `consumer`, and `provider` infrastructure relationships
to project initialization. Provider constitutions now state responsibility for
defining, implementing, evolving, and honouring their published integration
contract. Restored `AUDITS.md` to the generated universal standards profile and
generalized the security standard label beyond applications. Constitution
drafting now includes an explicit first-ratification cleanup checklist.

Legacy-ticket migration now reconciles stale authority statements in active
project instructions and documentation as well as the AC ledger. Both AC
migration skills cross-check the generated Org outline against the canonical
example and reject identifier-only level-three AC headings.

## v2.0.5 - 2026-09-03

Standardized completed legacy requirement ledgers as `docs/ACs.org`. The
pre-migration skill now losslessly converts a pre-existing `docs/ACs.md` through
a canonical nested Org template before reconciling new criteria, removes the
Markdown source, and makes archived tickets and comments provenance rather than
current AC authority. Added the explicit-only `convert-migrated-acs-to-org`
repair skill for projects migrated under earlier releases. Brownfield project
initialization now reports completed or partial migration artefacts without the
Org ledger and rejects coexisting Markdown and Org ledgers.

## v2.0.4 - 2026-09-03

Made completed brownfield migration authoritative and unambiguous in generated
constitutions. The scaffold now treats `docs/ACs.md` as the sole legacy-process
requirement authority after migration, with the migration index and ticket
archive retained only for disposition, provenance, and rationale. Incomplete
migration becomes a ratification blocker rather than granting live tickets
default authority. Constitution drafting must retain the shared independent
audit covenant unless the human explicitly removes it.

The legacy-ticket migration now refreshes the canonical managed introduction in
`docs/ACs.md` and rewrites contradictory preamble claims that migration remains
unfinished or historical tickets retain requirement authority. The ledger stays
in Markdown and all AC content and metadata are preserved.

Protected the generated Specification and Evidence covenant from autonomous
summarization or removal alongside the existing standards and audit governance.
After the constitution harness exits, `sdlc-project-init` now compares the
candidate with the exact rendered scaffold and fails when the Engineering
Standards, Specification and Evidence, or Mandatory Independent Audits covenant
was omitted, summarized, or weakened.

Accepted either `y` or `yes`, case-insensitively, for interactive SDLC
installation and explicit provider-configuration confirmations.

Added a canonical `ticket-migration.org` template with the required migration
structure, a compact native Org syntax guide, and staged Pandoc parse
validation. Its nested heading hierarchy makes report sections, tickets, detail
categories, and individual ACs independently foldable instead of representing
the outline as pseudo-Markdown bullets. The migration skill now initializes and
resumes its durable index through that deployed template instead of repeating
the format contract.

Accepted both `docs/implementation-plan.md` and `docs/implementation_plan.md`
when archiving a legacy implementation plan by matching
`docs/implementation?plan.md` and preserving the matched basename.

Made `docs/ticket-migration.org` the incremental durable state for legacy-ticket
migration. The skill creates it immediately after archive verification, records
each evidence phase and ticket disposition as work progresses, processes one
archived ticket at a time, and resumes from that record after automatic context
compaction. It does not initiate compaction merely because the migration is
batch-oriented or reload the entire ticket corpus after compaction.

## v2.0.3 - 2026-09-03

Redesigned `migrate-legacy-acs-to-sdlc-v1` as a fast, lossless retirement of the
legacy ticket system. It archives every issue and comment under
`docs/archive/migrated-tickets/`, including ticket status, comments, and timeline
commit references, then works only from that tracked snapshot. Ticket-linked
commits count as delivery evidence. The whole suite runs at most once before a
complete review of every maintained RT builds an RT-to-ticket-to-AC evidence
map. This occurs before ticket classification and is followed by the reverse
checksum against `docs/ACs.md`. Automatic heuristics classify near-complete
tickets and whole tickets with partial maintained RT coverage as delivered
while visibly marking inferred AC and test status. When no delivery evidence
remains, state determines only the disposition: closed scope is abandoned and
open scope is undelivered. Orphan RTs
receive one automatic baseline ticket. Documentation is reconciled in
product-area batches, with targeted code inspection only when necessary. The
skill minimizes operator questions, batches repository changes, closes every
legacy issue without comment, and commits the closure result.
A failed whole-suite run checkpoints only the verified archive and stops before
classification, reconciliation, or GitHub mutation.
The normally pre-existing `docs/ACs.md` is augmented in identifier sequence,
and presence of an AC in that ledger counts as delivery evidence even when its
ticket lacks recorded test results.

Standardized the Make interface across adopting projects. Added canonical
contracts for `test`, `vulncheck`, `install`, `sync`, and `deploy`; defined
`make sync` as add, concise commit, pull, and push; and standardized
`COMMIT_MESSAGE`, `SKIP_TESTS=1`, and `VERBOSE=1` behaviour. Deployment may skip
an already-established regression run explicitly but never uses that control to
skip vulnerability checking.

Added a universal application-security standard requiring a read-only,
fail-closed `make vulncheck` interface for deployable applications, kept
separate from behavioural regression tests. Added selectable Hugo and Node.js
standards, including an explicit justification requirement for new Node.js
runtimes; tightened Python for internet-facing services; and added
stack-specific `govulncheck`, `pip-audit`, package-manager audit, `cpan-audit`,
Trivy, and OSV-Scanner guidance. Project initialization now includes the
security standard in every constitution, while deployment systems may consume
the common target without transferring host-security ownership to applications.

Prohibited metered external models, APIs, hosted services, tests, and probes
from automated regression suites, build targets, CI, scheduled jobs, and other
repeated automation. Validly invoked skills and workflows may perform their
required metered operations and retry loops without per-call approval. Bounded
one-off and user tests selected within authorized work have the same authority.

Added an exact-basename `.env` read prohibition to the universal standards and
provider configuration layer. Claude receives its recursive native read rule;
Claude, Codex, Copilot, and Hermes register the shared pre-tool guard for native
read/search inputs and direct shell references. `.env.example` and `.env.local`
remain readable. Provider-specific configuration merges preserve unrelated
settings and hooks, and repeated installation remains idempotent. The guard is
documented as a harness boundary rather than an operating-system sandbox.

Allowed operators to authorize named consecutive delivery phases in one
instruction. After audited design sign-off, "move on to test and build" now
covers task and test-traceability generation, test-audit convergence, analysis,
TDD implementation, and code-audit convergence without a redundant intermediate
handback. Required audits, RED/GREEN evidence, human-controlled decisions,
external authority, and autonomous-loop stop conditions remain unchanged.

Kept `migrate-legacy-acs-to-sdlc-v1` explicit-only, preserved descriptor-bearing
operator adjudication for genuine ambiguities and closure batches, and retained
temporary long-report presentation through `HTML_PREVIEW_TOOL` with a text-editor
fallback. Undelivered scope remains open and untouched.

## v2.0.2 - 2026-08-31

Added `sdlc-audit`, an isolated audit controller installed with the other SDLC
helpers. Audit skills now delegate to one-shot Hermes processes in empty
temporary working directories. The controller embeds the canonical audit
prompt and only explicitly selected file contents, applies project audit
configuration over user defaults, and passes provider and model explicitly. A
non-Hermes harness value warns and falls back to Hermes. Inputs are constrained
to exact named files in approved directories, child environment and runtime are
bounded, and malformed or misidentified reports are rejected. Hermes reasoning
or display prefixes are
discarded so callers receive only the validated report. Audit prompts now have
a single deployed source under `src/prompts/audits/` while skills remain small
invocation adapters. Exact external authorities use `--external-context FILE`
without authorizing a directory tree. Regression coverage uses a fake harness;
live hosted-model verification is a one-off test and is excluded from CI and
persistent regression targets.

Brownfield specification and planning now begin with an evidenced context pass
across relevant requirement and design authorities, historical work records,
the maintained regression test pack and its traceability, and affected
implementation. Feature artefacts record what they preserve, change, supersede,
and leave unaffected. The constitution scaffold, project-initializer prompt,
Spec Kit command overlays, audit skills, standards, public guidance, and
acceptance criteria all carry the same source-coverage contract. Removed the
brittle unit assertions that searched the constitution prompt for prose
fragments; the retained launcher test covers harness, model, arguments, and
working-directory behaviour.

Made `validation.md` the mandatory Spec Kit record for selected one-off and user
tests. Test design now creates traceable `PENDING` entries, implementation
records evidence-backed results after code audit, and `audit-tests` verifies the
planned ledger and execution tasks. `audit-code` assesses implementation without
requiring final non-automated results; completion and convergence require a
current code-audit PASS and current passing validation. Later changes preserve
revision-specific history while refreshing only materially affected audits and
tests.

Defined `BYPASS-GATE-7` as an exact-keyword, operator-only emergency route whose
surrounding request must state the current behaviour, required observable
behaviour, precise scope, and material constraints. The route now explicitly
selects every applicable automated regression, one-off, and user test. Only
automated tests use TDD and require a pre-change failure; omitted automation
requires a specific justification. The route retains durable specification and
documentation reconciliation, change-scoped code audit, and remediation to
effective PASS. Normal Spec Kit implementation applies the same test
classification and ordering.

Added an explicitly selected paired-development track for live human-agent
iteration. Bounded operator instructions define each iteration, visual and
subjective approvals remain first-class user-test evidence, and one final
confirmation records the session's current validation ledger. Automation is
required only when it adds durable evidence. Paired closure uses a change-scoped
code audit for material implementation and invokes other audits only when the
corresponding durable artefacts exist.

Added a machine-checkable PROVISIONAL audit verdict for exact mandatory
corrections that require no further judgement. Each `[CONDITION]` includes a
deterministic `VERIFY` clause. A condition receipt records the audited and
corrected revisions, evidence, and effective PASS without another model audit;
any additional, unverifiable, or judgement-based change returns to the normal
fresh-audit loop.

Audits now distinguish `[BLOCKING]` findings from optional `[ADVISORY]`
improvements. A PASS may contain advisories, while a FAIL requires at least one
blocking finding. The fail-closed verdict parser enforces those classifications.

Added a shared `AUDITS.md` contract for independent review and autonomous phase
convergence. The main authoring context remediates current-phase blockers and
dispatches fresh audits without operator handback for at most five attempts.
It returns after PASS, the fifth FAIL, or an earlier human-controlled decision,
with the decisions, assumptions, advisories, attempt history, and blockers
needed for operator sign-off.

Constitution, specification, clarification, planning, checklist, and task
commands now present approval artefacts through the optional
`HTML_PREVIEW_TOOL`, falling back to an available text editor or the exact
artefact paths. Presentation occurs after the applicable audit or validation
and is explicitly non-blocking and non-approving.

The README now documents the complete Spec Kit feature lifecycle for new users
and projects migrating from the earlier SDLC. It distinguishes the reusable
main authoring context from mandatory fresh audit contexts and identifies when
context reset is otherwise appropriate.

Constitution scaffolds now include Spec Kit's Sync Impact Report as one compact
HTML-comment line at the top of the constitution. Ratification and amendments
replace that line instead of accumulating a separate constitution changelog.

Project-initializer prose now lives in deployed files under `src/prompts/` and
`src/templates/` rather than embedded Go strings. This includes the
constitution scaffold, constitution-generation prompt, and brownfield
acceptance-criteria prefix.

The brownfield acceptance-criteria ledger now leads with an explicit
`# LEGACY DOCUMENT` heading in a managed prefix ending at `***`. The initializer
treats the ledger body as opaque: it prepends an absent prefix, no-ops when the
prefix SHA-256 matches the deployed resource, and replaces only a stale prefix
through the delimiter. A marker outside the expected prefix fails without
changing the document.

Vision, architecture, and README documents remain active and outside the
mechanical legacy migration. The initializer never modifies them; their Spec Kit
adaptation remains project-specific semantic work.

## v2.0.1 - 2026-08-30

Constitution templates no longer embed the configured audit provider or model;
runtime selection remains in project configuration. The generated template is
now explicitly editable pre-ratification scaffolding rather than an immutable
authority. Constitution generation performs a final fitness review over the
assembled document and removes unsuitable scaffold or agent-authored material.
Ratified constitutions are amended directly without reapplying the initialization
template. Sync Impact Reports are append-only history in
`.specify/memory/constitution-changelog.md`, not embedded constitution content.

Brownfield templates now require an explicit authority boundary between
legacy-process requirement records and approved Spec Kit feature
specifications, including explicit supersession and lineage preservation. Before
constitution generation, `sdlc-project-init` recognizes the established SDLC v1
documentation shape, mechanically adds fixed authority introductions, moves
`docs/implementation_plan.md` unchanged under `docs/archive/`, updates its
README link, displays only the managed Git diff, and obtains operator approval
before an isolated commit. Declined migrations remain staged for review; current
or unrelated brownfield layouts are silent no-ops.

Added the explicit-only `migrate-legacy-acs-to-sdlc-v1` skill for brownfield
projects. It caches complete GitHub issue bodies, comments, and implementation
links; reconciles ticket-based SDLC v0.1 AC and test lineage into the centralized
SDLC v1 record required before SDLC v2 adoption; ignores bug-fix tickets without
AC tables; and reserves multiple tables or inconclusive test evidence for
operator adjudication. The skill recommends Luna without defining a fallback
model.

The project initializer now asks whether each adopting project is greenfield or
brownfield and renders a fixed `Specification Baseline` appropriate to that
classification. Brownfield constitutions name exact current and historical
requirement authorities, design authorities, regression lineage, and source
precedence without copying the underlying documents. Greenfield constitutions
record that approved feature specifications establish requirements
prospectively. Project classification cannot be defaulted from the user-level
`~/.agents/.env`.

The constitution-generation prompt now populates that fixed authority map, and
the specification, clarification, and specification-audit instructions consume
it. Brownfield work is defined as a bounded behavioural delta against cited
approved requirements; unchanged baseline behaviour is referenced rather than
duplicated, while code and tests remain evidence rather than requirement
authority.

The project initializer now commits the generated
`.specify/templates/overrides/constitution-template.md` in an isolated Git
checkpoint before launching the constitution agent. An already-current but
untracked or modified scaffold is checkpointed without relaunching the agent,
and unrelated staged or working-tree changes are excluded.

Moved initializer user defaults to the deterministic, user-owned
`~/.agents/.env` path. New projects now snapshot every resolved global default
into their ignored project `.env`, while CLI and existing project values retain
precedence.

Replaced the ambiguous delivery provider/model settings with separate
specification and build settings. Constitution generation uses the specification
runtime; independent audits retain their own runtime. Legacy delivery values are
accepted as specification defaults and rewritten under the new names when a
project is initialized again.

## v2.0.0 - 2026-08-29

Released the Spec Kit integrated edition of the SDLC. GitHub Spec Kit 1.0 or
later is now a prerequisite and owns specification and delivery orchestration.
The deployed SDLC retains universal, specification, testing, coding, Git,
documentation, language, and domain standards while removing SDLC-owned modes,
approval keywords, ticket lifecycle, and build or review orchestration.

Added `sdlc-project-init`, a cross-platform deterministic initializer for Spec
Kit projects. It discovers technology standards, resolves CLI, project, and
user configuration, renders a fixed constitution baseline, supports an optional
external infrastructure contract, no-ops without prompting when current, and
then invokes Codex, Claude, or Hermes for project-specific constitution text.
Project configuration includes separate delivery and audit provider/model
values.

The generated constitution scaffold now records an exact SDLC release tag when
the initializer is built at that tag, or the source commit for another clean
versioned build. Modified or unversioned builds leave an explicit ratification
TODO rather than inventing traceability. Initial
drafts use `Last Revised` rather than amendment terminology.

`make install` now also installs both SDLC CLI helpers previously available only
through `make install-cli`.

Added a standalone quickstart for greenfield and brownfield adoption. The
document covers Spec Kit initialization, constitution review and ratification,
tracked project artefacts, brownfield evidence and delta specifications,
non-interactive selection, and idempotent reruns.

Corrected the generated constitution location to Spec Kit's project override
path. The resolver now returns the generated baseline before parsing preset
manifests, avoiding an otherwise unnecessary ambient PyYAML dependency during
constitution creation.

Tightened the project initializer's constitution invocation after a clean
brownfield trial still promoted feature requirements and detailed design into
project governance. The delivery prompt now applies explicit inclusion and
exclusion tests, limits project-specific principles, and requires one concise
authority hierarchy. A second trial clarified that authoritative project
documentation may support a constitutional invariant without its detailed
requirements being copied into the constitution. A third trial added
concern-specific source authority, explicit human governance, versioning,
deviation, compliance-review, and exhaustive-blocker requirements.

Moved technology standards under `src/technologies/` for automatic discovery.
The installer now backs up and retires the former root-level copies and obsolete
constitution addendum while preserving unrelated destination-only material.

Renamed `audit-acs` to `audit-spec`, added a scenario- and trade-off-based
`audit-design`, and standardized all four audits on fresh-context,
findings-only, machine-checkable PASS or FAIL verdicts that identify the auditor
provider and model. Added a fail-closed Go verdict parser. Spec Kit command
fragments now require a current independent PASS before the next delivery stage.

Added the deployable `sdlc-standards` Spec Kit preset. It composes progressive
standards loading into Spec Kit's constitution, specification, clarification,
planning, task, analysis, checklist, implementation, convergence, and
task-to-issue commands without duplicating the standards or replacing Spec
Kit's core workflow. The generated constitution references a project-specific
standards selection.

Reframed `ISSUES.md` as provider-neutral specification standards, simplified
testing and Git terminology, retained findings-only audit and advisory skills,
and removed the legacy command and drafting paths. Rewrote the README,
architecture guide, learnings, and provider example so the public project stands
alone without private agent configuration.

Retained `BYPASS-GATE-7` as an operator-only emergency exception for small,
clearly scoped work before Spec Kit or equivalent project artefacts exist. The
same-message request becomes a temporary specification without restoring SDLC
modes, approval gates, ticketing, or audit orchestration.

Added bounded, recoverable installer cleanup for the seven retired SDLC command
files and retired drafting, design, and audit skills. Active legacy paths in the
canonical tree, common skill directory, and supported provider adapters are
renamed to adjacent `<path>.<epoch>.bak` backups. All other destination-only
files remain untouched, and repeated installation returns to the no-prompt
current state.

Added a self-contained public architecture guide covering the framework
boundary, repository and installed layouts, progressive loading, delivery
lifecycle, commands and skills, installer ownership, and extension points.
Updated the README and design learnings so users need no knowledge of the
author's private agent configuration to understand or adopt the SDLC.

Separated agent-runtime instructions from repository content under `src/` and
made installation discover deployable files recursively from convention-based
runtime directories. Deployment decisions and default output are now per file;
changes to README, changelog, installer code, tests, build metadata, templates,
or project records cannot become file-deployment variances. Installer templates
remain available to the provider-configuration analysers that intentionally use
them.

Made direct `python` and `python3` interpreter commands operator-only while
retaining Python development through project-owned entry points.

Included supported provider-configuration variances in the interactive
installer's single preflight and confirmation batch. A detected Hermes home
without its first-run `config.yaml` now stops before any write with a visible,
actionable diagnostic. The Hermes command guard now also blocks `rm`, `sed`,
and `awk` to match the shared command policy. Hermes registration now targets
the provider-neutral `~/.agents/sdlc` hook and removes recognized obsolete
provider-local registrations during migration.

Made Hermes configuration analysis compare only the managed command-guard
semantics. Compliant Hermes-generated YAML is now retained byte-for-byte, while
required hook migrations preserve comments, key order, and unrelated values.

Required every human-facing ID to include a short adjacent descriptor.

Made operating modes explicitly code-only and self-contained within the SDLC.
Provider bootstrap instructions now decide only whether to load the SDLC and
no longer duplicate mode defaults, transitions, skill authority, or canaries.

Prohibited final handbacks while MODE DELIVER remains active. Agent-initiated
delivery exit now requires an auditable declaration that accounts for all
completed and incomplete scope, justifies every unfinished item, and records
either `DELIVERY READY` or `DELIVERY BLOCKED` before atomically returning to
MODE PAIR.

Made review-report presentation explicitly mode-dependent. MODE PAIR uses the
optional `HTML_PREVIEW_TOOL` and falls back to an available text editor, while
MODE DELIVER ignores preview tooling, records the Markdown evidence, and
continues without opening the report or treating it as a checkpoint.

Made MODE DELIVER a durable continuation contract. Delivery masters now carry
a completion matrix, decision records, and quality-check evidence; progress
reports are explicitly non-terminal while in-scope work remains executable.

Added ambiguity classification, consolidated blocker handbacks, and the
human-only `RESUME DELIVER n` directive for reconstructing an open delivery
after context loss or in a new session.

Established `~/.agents/sdlc` as the only canonical live SDLC tree and removed
provider-local SDLC copies from installer plans. Installation creates the
common root for a fresh home, deploys provider-native skill and command
adapters, preflights one complete batch, asks once, and uses rsync without
`--delete` so unrelated and agent-created content survives.

Replaced every SDLC-root placeholder with the literal canonical path and added
strict no-discovery wording to independently invoked skills, commands, and the
provider template. Clarified that documentation and prompt wording contracts
require human UT sign-off rather than source-inspection RTs.

Added adjacent `<path>.<epoch>.bak` backups before any drifted deployment or
configuration artefact is replaced.

Restricted SDLC ownership of Hermes configuration to the command-guard hook.
Private operations instructions and their bootstrap now remain entirely
outside this public project.

## v1.0.2 - 2026-08-20

Changed `make install` to run an interactive multi-agent deployment. It detects
installed provider homes, asks once for the shared live tree, and asks
separately for each provider adapter that differs. The reusable CLI link moved
to `make install-cli`, and provider configuration remains an explicit workflow.

Simplified deployment comparison by using rsync dry-run itemization for the
same repository-owned tree that rsync applies.

Changed `sdlc-install` to synchronize the complete staging tree into the common
live deployment at `~/.agents/sdlc`, exclude Git metadata, deploy every skill,
and point provider adapters only to live common paths.

Added cross-provider prohibitions for agent-submitted `python` and `python3` interpreter commands, including idempotent Claude and Codex configuration migration and a Hermes-compatible command guard.

Added Hermes as a first-class `sdlc-install` target. The SDLC installer now owns the Hermes operations bootstrap, terminal command-guard registration, configuration backup, and idempotent YAML merge alongside the Claude and Codex provider adapters.

## v1.0.1 - 2026-08-17

Restored the public repository URL in the README clone instructions.

## v1.0.0 - 2026-08-16

The repository was flattened for scrubbing for personal identifying information. This public release brings forward a pair-programming SDLC evolved over the last year or so and adds an Apache License 2.0 licence.
