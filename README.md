---
title: Lean SDLC for Coding Agents
version: 13
last-updated: 2026-10-29
---

# Lean SDLC for Coding Agents

## Review without the retired audit harness

**The old automatic audit harness is retired.** Workflow audit steps use `definition-audit`, `test-code-audit` and
`code-audit` internally in the current session, without attempting an external
call first. Readiness checks, review criteria and human approval remain.

The three audit skills perform **self-audit only**. For an explicitly requested
independent review, start a fresh session or an authorized isolated native
sub-agent at [INDEPENDENT-AUDITOR.md](src/INDEPENDENT-AUDITOR.md), with a bounded
brief and original candidate evidence. Do not pass the author's conversation
or use a self-audit skill. [AUDITS.md](src/AUDITS.md) defines the caller's
isolation and evidence responsibilities. The reviewer loads engineering
criteria, without MAIN or delivery orchestration. Both methods use the same
[review criteria](src/REVIEW.md); self-review is labelled non-independent.
Both routes record results in `audits.yaml` under [the canonical audit record
contract](src/AUDIT-RECORD.md). Do not maintain parallel review documents.

## What it is

The Lean SDLC helps a person and a coding agent take a software change from an
idea to reviewed delivery. It supplies shared engineering standards, workflow
skills, and evidence the person can inspect before approving important
decisions. It supports Codex, Claude Code, GitHub Copilot CLI, Hermes, and Goose.

## Why it exists

A coding agent can write code quickly while missing a requirement, inventing a
design choice, or mistaking its own checks for independent review. This
framework keeps project decisions with the person, gives the agent the
standards relevant to its task, and checks a change where review matters. Its
balance is one definition document, focused reviews, and a choice
of delivery modes, proportionate to the change.

## How it got here

- **v1** established the engineering discipline. Its instruction set grew and
  consumed an increasing share of the agent's context window.
- **v2** integrated those standards with Spec Kit. The experiment taught useful
  lessons but did not remain the delivery model. Read [why the Spec Kit
  integration ended](LEARNINGS.md#why-the-spec-kit-integration-ended).
- **v3** uses those lessons to route relevant standards, retain review at
  meaningful boundaries, and balance assurance with the pace of routine work.

The [design journey and detailed learnings](LEARNINGS.md#the-journey-from-v1-to-v3)
explain those choices. [HTML-Preview](https://github.com/tigger-developer/HTML-Preview)
began here as a quick Markdown preview script. As the SDLC adopted Org, it
became a Markdown and Org viewer with browser annotations: an operator could
review a specification for approval and place feedback beside the passage an
agent needed to revise. Its usefulness beyond this framework and growing
complexity led to a separate project.

## Quickstart

Building and installing the SDLC commands requires Go 1.23 or later[^go],
Git and a `trash` command on `PATH`[^trash]. Installation also requires at
least one supported coding-agent harness unless using `--bare`. GitHub CLI is needed only for migrating an SDLC v1
project's GitHub tickets. Hermes auditing also requires `uv` and a supported
installed Hermes runtime; see the [harness guide](src/HARNESS.md).

### Installing under /opt/sdlc

Install as your normal user. The shared SDLC goes in `/opt/sdlc`; if creating
that directory requires sudo, the installer asks before running two directory
setup commands. **Never run `make install` with sudo.** Read [why the fixed
path and limited sudo are needed](docs/INSTALLATION-PATH.md) before installing.

```sh
make install
```

For a declarative host where Nix manages links and harness configuration:

```sh
make install INSTALL_FLAGS="--bare"
```

Bare mode also supplies the Goose plugin directory at
`/opt/sdlc/plugins/sdlc-command-guard-goose`, containing `plugin.json` and
`hooks/hooks.json`. Nix can expose that directory through the user's
`~/.agents/plugins/sdlc-command-guard-goose` discovery link. The hook calls
`/opt/sdlc/hooks/agent-command-guard.sh` and blocks on failure. Providing the
plugin files alone does not activate the hook; the host manages discovery and
verifies native execution. Previous canonical plugin files are retained in rollback backups.

The canonical root is installer-owned. Updates stage and validate a complete
candidate, retain the old contents under `/opt/sdlc/.installer/`, replace the
active contents and verify the result. Stale docs, commands, hooks, plugins and
skill contents leave the active tree together. `sdlc.yaml` is operator-owned:
its values and comments are carried forward through the existing release
migration. Other unexpected canonical files are retained in the backup only.

No canonical document inventory is needed. Nix can enumerate the clean
`/opt/sdlc/skills/` directory. Separate home-directory skill-link inventories
remain for targeted retirement without touching unrelated skills. Bare mode
leaves all home adapters alone.

The root itself is never renamed, so upgrades need no further sudo. A lock
prevents concurrent installers. The replacement window is short and non-atomic;
failed validation or adapter application restores the previous tree and
snapshotted adapters. An interrupted install is recovered before the next
applying operation. Dry-run reports pending recovery without modifying it.
Rollback backups are retained without automatic pruning; housekeeping paths
never appear in instructions or harness links.

Bare mode installs only `/opt/sdlc`, without prompts, agent discovery, user-home
links, or provider configuration. No installed harness is required. Pre-create
a writable `/opt/sdlc` if ordinary directory creation is unavailable. After
building, `bin/sdlc-install --bare` applies the same operation; add `--dry-run`
to preview. Existing canonical configuration is preserved apart from its release
metadata; legacy home configuration is not imported in this mode.

The installer asks which of the existing `~/.codex`, `~/.claude`,
`~/.copilot`, `~/.hermes`, and `~/.config/goose` homes should receive native adapters. A top-level
`active-harness` list in `/opt/sdlc/sdlc.yaml` supplies that selection without
asking. On first installation, the installer also reads that list from the
legacy `~/.agents/sdlc.yaml` before migrating the file. It does not create a
missing provider home.

From a clean, named branch in the project you want to use, run:

```sh
sdlc-init
```

The initializer sets up a new project or guides an existing SDLC v1 or v2
project through migration. It preserves the starting state on a dated archive
branch and asks before merging the migration branch. See the
[step-by-step Quickstart](QUICKSTART.md#3-initialize-one-project) for its choices
and recovery path.

For the first change, invoke `$define-change` in a supported agent. Review and
sign off its definition before invoking `$deliver-change`. The agent then
writes tests, implements the approved change, records validation, and requests
final review. The [full walkthrough](QUICKSTART.md#4-define-a-change) covers
the commands and human decisions.

## The main steps

### Initialize a project

`sdlc-init` creates the project profile and work ledger. For SDLC v1, it can
migrate legacy tickets and acceptance criteria. For SDLC v2, it preserves Spec
Kit material in a project archive and indexes unfinished work.
The process does not silently turn unfinished work into approved v3 changes.

### Choose the delivery mode

- **Standard:** define a change, obtain human sign-off, then deliver and verify
  it. This is the normal route for work that can be specified before coding.
- **Paired:** `$pair-change` supports live human review and short iterations,
  such as visual or editorial changes.
- **Hands-off spike:** `$hands-off-spike` answers a signed-off exploratory
  question unattended on a never-merged branch. Its code always receives an
  internal test-code and implementation reviews, and adoption returns to the standard route.
- **Emergency:** the exact `BYPASS-GATE-7` token selects the bounded emergency
  patch process. It records the decision and verification afterwards without
  suspending safety or evidence requirements.

The [standard workflow](src/MAIN.md#normal-workflow),
[paired route](src/PAIRING.md), [hands-off spike](skills/hands-off-spike/SKILL.md),
and [emergency route](src/EMERGENCY.md) set out their authority and validation
rules.

### Define the change

`$define-change` prepares one `spec.org` containing the outcome, boundaries,
acceptance criteria, test definitions, and enough solution design for another
agent to implement it. The definition-audit skill reviews that package.
The person signs off before standard delivery begins.

For an explicit, read-only review of an established project's Vision and
Architecture, invoke the [project-architecture-audit
skill](skills/project-architecture-audit/SKILL.md). It reports findings outside
the ticket audit gates and does not change the project.

### Deliver and verify

`$deliver-change` takes a signed-off definition through written tests,
implementation, recorded results, and review of the finished change. Automated
regression tests establish RED and GREEN where applicable; operator and one-off
tests remain separately identified.

### Historical audit harness

The implementation described below is **retired historical material**. Its
commands, defaults and ownership rules do not govern current reviews. Use
AUDITS.md and AUDIT-RECORD.md; a future CI implementation must follow those
contracts rather than revive this interface. `sdlc-harness` is no longer built
or installed, and the installer retires its owned `sdlc-audit` link. Current
independent reviews use the selected agent harness in a fresh headless process
under [AUDITS.md](src/AUDITS.md#calling-an-independent-reviewer).

The retired audit harness sent a defined evidence package to an independent reviewer,
recorded its verdict against that revision, and managed bounded retries and
recovery. It also performed local readiness checks before spending a review
round. An audit verdict is evidence for human judgement, not human approval.
The [audit harness guide](src/HARNESS.md) covers commands and diagnostics,
including per-turn, overall, response-start and response-idle deadlines.
Audit defaults are `10m`, `15m`, `3m` and `2m` respectively; duration strings
such as `90s` support personal overrides.
The harness supplied mandatory standards as verified text to every provider:
each profile received its review criteria and applicable technologies, selected
from project declarations and evidence. Optional references contained only review
standards; MAIN and delivery/transport instructions were excluded. Spike review
added no workflow, gate or product-documentation requirements. Native file tools were
disabled; unchanged standards were supplied once per retained context.
For a project without SDLC initialization, `sdlc-audit --input FILE` instead
reviewed the supplied original project files against the installed coding and
documentation standards. It warned that the review was standalone and did not
create SDLC process records. Every audit was anchored to the project from which
the command was invoked and received a bounded file inventory so omitted
project paths were visible, though their contents still required review.

## Find the detail

| Need | Read |
|---|---|
| Set up an agent and walk through a project | [Quickstart](QUICKSTART.md) |
| Understand the design history and v2 experiment | [Design learnings](LEARNINGS.md) |
| Configure global defaults or project overrides | [Configuration reference](docs/CONFIGURATION.md#configuration) and [Quickstart setup](QUICKSTART.md#2-set-optional-global-defaults) |
| Inspect installation behaviour and recovery | [Installation reference](docs/CONFIGURATION.md#install) |
| Understand audit evidence and readiness | [Audit record](src/AUDIT-RECORD.md) and [Org schema](src/ORG-SCHEMA.md) |
| Understand project authority and standards routing | [Core SDLC rules](src/MAIN.md) |
| Locate templates, skills, and implementation | [Repository layout](docs/CONFIGURATION.md#repository-layout) |
| Review legacy migration evidence | [Migration reference](docs/archive/README-v3.5.2.md#migration-evidence) |

The [previous detailed README](docs/archive/README-v3.5.2.md) is preserved as
historical reference. Current commands and rules are defined by the linked
standards, skills, and command help.

## Document history

This revision separates independent review, author self-audit and delivery-only
responsibilities. Earlier rules remain in their canonical owners and Git history.

- Version 11 (2026-10-24): Separate independent and self-audit routes, with shared
  criteria and retained-context reuse.

Version 10 records the suspended automatic auditor, internal workflow reviews
and optional manually invoked fresh-session audits through the review skills.

- Version 9 (2026-10-11): Document audit execution deadlines and Hermes runtime
  requirements.

- Version 7 (2026-10-10): Listed the hands-off spike route.
- Version 6 (2026-10-06): Document invocation-project anchoring and audit
  file inventory.
- Version 5 (2026-10-06): Introduced standalone code and documentation
  standards review through `sdlc-audit`.
- Version 4 (2026-10-05): Linked the current configuration, installation, and
  repository-layout reference instead of the archived README.
- Version 3 (2026-10-04): Documented interactive provider-home selection and
  the shared `active-harness` default.
- Version 2 (2026-10-01): Reorganized the front page around purpose, history,
  quickstart, and the main steps; preserved the previous detailed reference.

[^go]: The optional `make install-preview` builds the pinned HTML-Preview source when
    `htmlpreview` is absent from `PATH`; that source currently requires Go
    1.26.8. The installed commands are compiled binaries and do not need Go
    just to run.

[^trash]: The installer needs a `trash` executable on `PATH` when it changes harness-home adapters. Bare installation does not need it. This is a command requirement, not a requirement for one package
    manager. On macOS, check for `trash` first; [Homebrew's `trash`
    formula](https://formulae.brew.sh/formula/trash) is one way to obtain it if
    absent. On Linux,
    [trash-cli](https://github.com/andreafrancia/trash-cli) provides the
    command; other compatible implementations can be used. Homebrew itself
    is optional.

### Goose deployment

Goose receives SDLC skills under `~/.config/goose/skills`; shared rules remain
at `/opt/sdlc/docs`. Its command guard is a native `PreToolUse` plugin under
`~/.agents/plugins/sdlc-command-guard-goose`. The installer preserves Goose
configuration and other plugins. See [Goose integration](docs/goose-support.md)
for requirements and the validation boundary.

### Branch defaults

Full-SDLC definition and ticket allocation stay on primary, whose `docs/work.org`
is the canonical register. Publish a ticket reservation before using its number.
Create a feature branch only for admitted code delivery, before writing tests or
production code; see [branch and allocation hygiene](src/DELIVERY.md).
This is not a personal or standalone coding-standard
rule, and this maintainer repository follows its own local branch policy.
Explicit implementation branch instructions and `delivery.branch_strategy: current` settings
remain overrides, including existing global or project settings. An omitted
strategy now resolves to `feature`; existing explicit settings are not migrated.
Emergency `BYPASS-GATE-7` work defaults to the recorded primary branch unless
the operator specifies another branch. See [Git standards](src/GIT.md).

### Ticket layout and v3 migration

All new tickets live directly under `tickets/`. Use W for work, D for defects
and S for spikes, sharing one number sequence: W123, D124, S125, W126. Keep
`spec.org`, `defect.org` and `spike.org` as appropriate within each directory.
Existing identities are preserved. `docs/work.org` remains the shared register.

If an initialized v3 project still has `specs/`, run `sdlc-init` before normal
agent work. It uses `git mv -- specs tickets` and replaces every literal `specs/` in
tracked `.org`, `.md` and `.yaml` files, including files inside `tickets/`,
hyperlinks and audit references.
It rejects non-text selected documents, conflicting roots or a dirty tree,
and commits the migration without model calls or redoing configuration.
Selected symlinks pointing at `specs/` require operator resolution
before migration. No source directory means no migration is needed.
Existing v1/v2 initialization remains available through the same command.
