---
title: Coding Standards
version: 2
last-updated: 2026-12-18
---

# Coding Standards

## Readability and fit

Apply `/opt/sdlc/docs/ARCHITECTURE.md` for proportionality, responsibilities,
reuse and conformance to an approved solution design when one governs the work.
In a standalone standards audit, use the project's existing architecture and
conventions; absence of SDLC approval is not itself a code defect.

- Optimize for the next maintainer. Prefer explicit names and straightforward
  control flow over compressed cleverness.
- Match surrounding code and established project conventions unless the plan
  records a deliberate change.
- Use the existing language and framework by default. For new work, choose the
  simplest maintainable technology that fits deployment, performance,
  portability, security, and team constraints.
- Keep functions focused, dependencies visible, and configuration separate from
  logic.
- Prefer pure functions and immutable data where they improve clarity.
- Do not name code `new`, `improved`, `enhanced`, or after the change that
  introduced it. Names and comments must remain accurate over time.

## Style and tooling

Use the project's formatter, linter, type checker, and static-analysis tools.
Where the project has no baseline, adopt the language community's current
standard and record it in project configuration.

| Language | Default baseline |
|---|---|
| Bash or POSIX-style shell | Google Shell Style Guide, ShellCheck, shfmt |
| Fish shell | Fish language documentation, `fish --no-execute`, `fish_indent --check` |
| Lua | Lua reference manual, StyLua, Luacheck |
| Python | PEP 8, Ruff |
| Perl | `perlstyle`, Perl::Critic, perltidy |
| Swift | Swift API Design Guidelines, SwiftLint, swift-format |
| Go | Effective Go, `gofmt`, `go vet`, golangci-lint |
| Rust | Rust API Guidelines, Clippy, rustfmt |
| Java or Kotlin | Established Google or Kotlin conventions and project tooling |
| JavaScript or TypeScript | Project standard or Airbnb, ESLint, Prettier |
| HTML and CSS | Semantic HTML, WCAG AA, htmltest, stylelint |
| Other | Dominant community standard and maintained project tooling |

Warnings are work to diagnose, not output to hide. A narrow suppression is
acceptable only when the underlying condition is understood, the specific rule
is named, and an adjacent comment explains why the code is safe. Broad or
file-wide suppression is prohibited.

Read applicable standards under `/opt/sdlc/docs/technologies/` for the
project profile and technologies proposed or used in the change. Include
test runners, build scripts and CI. Before adding tooling, check project
exclusions and required permissions. Default tooling suggestions above
cannot authorize a new dependency or override a technology standard.

## Comments and documentation

- Explain purpose, invariants, constraints, and surprising decisions; do not
  narrate obvious syntax.
- Preserve accurate existing comments. Remove commented-out dead code rather
  than treating it as documentation.
- Correct or replace a false comment when behaviour changes; do not leave it to
  mislead the next reader.
- Follow an established file-header convention. If the project has none, each
  source file begins with a concise two-line `ABOUTME` header describing its
  purpose where the language permits it. Record any project-wide deviation in
  `.sdlc/project.yaml` when the SDLC is active, or the project's named
  architecture authority.
- Public APIs, exported symbols, configuration keys, and operational interfaces
  require durable documentation.

## Errors and failure

- Handle errors at the level that can add context or recover meaningfully.
- Preserve the original cause when wrapping an error.
- Fail explicitly on invalid or unsafe state. Do not convert failure to success,
  discard stderr, catch every exception and continue, or temporarily disable
  error handling.
- Anticipated failure may be handled only with a specific branch, useful context,
  and a defined fallback or result.
- Never use `|| true`, empty catch blocks, unchecked return values, or equivalent
  suppression to make checks appear successful.
- Error messages must say what failed, identify the relevant input or operation
  safely, and suggest recovery when the caller can act.
- For CLI programs, use exit status 0 for success, 1 for an operational failure,
  and 2 for invalid invocation unless an established interface says otherwise.
- Never use a fixed sleep as synchronization. Poll an observable readiness
  condition with a timeout.

## Dry run and preflight

Dry run and apply must share identity resolution, discovery, applicable
read-only validation and action selection. Switch modes at the mutation
boundary, not around entire steps containing required inspection. From the
same observations, both modes must select the same targets and intended actions.
Dry run must not make persistent operational changes to obtain evidence.

The following pseudocode illustrates the contract; it does not prescribe an
architecture or require a planning framework:

```text
observed = inspectAndResolveIdentity(request)
validateApplicableReadOnlyChecks(observed)
plan = selectActions(observed)
reportFindingsAndPlan(observed, plan)

if dryRun:
    reportDeferredChecks(plan)
    return preflightResult(plan)

recheckRelevantPreconditions(plan)
result = execute(plan)
verified = verifyRequiredPostconditions(plan, result)
reportActualOutcome(result, verified)
return operationStatus(result, verified)
```

- Unknown blocks dependent actions. Failed discovery or unresolved identity
  must not become an empty successful plan or confirmed absence. Report the
  blocking reason and propagate failure.
- Deferred is not passed. Validate an isolated temporary candidate where that
  provides meaningful evidence; otherwise identify checks requiring an earlier
  mutation, their dependencies and the resulting limitation. Run those checks
  when their prerequisites exist, before dependent actions.
- Recheck relevant volatile identity, ownership and target preconditions before
  mutation. Material changes must stop the affected action or obtain renewed
  authorization under the applicable workflow, not silently expand its scope.
- Report only outcomes supported by execution and required postconditions.
  Preparation, skipped work, partial execution and verification failure must
  not become activation or completion claims merely because a call returned no
  error. Preserve partial outcomes and propagate errors and verification failures.
- Ordinary functions suffice. Multi-step workflows may repeat inspection,
  validation and verification at each mutation boundary. The normative rules
  govern; copying the example's shape without its semantics is insufficient.

## Structure and embedded languages

- Keep modules cohesive and interfaces small.
- Avoid hidden global state and action at import or initialization time.
- Treat 50 lines per function and three levels of nesting as review tripwires;
  justify or decompose code that exceeds them.
- Inject clocks, randomness, filesystem roots, networks, and other volatile
  dependencies when deterministic behaviour matters.
- Never assemble one language as an unparseable string inside another when a
  format-aware API or file template exists. Use parameterized queries,
  structured serializers, and appropriate template engines.
- Avoid speculative abstraction. Extract shared code when the shared contract is
  understood, not merely because two blocks look similar.

## Data handling

- Parse structured data with a format-aware parser, not regular expressions or
  line splitting.
- Validate external input at trust boundaries. Prefer allowlists, explicit
  schemas, maximum sizes, and known encodings.
- Preserve unknown fields when the format promises forward compatibility.
- Write durable state atomically where partial output would be harmful.
- Make migrations restartable, observable, and reversible where feasible.
- Define ownership, retention, and deletion behaviour for personal or sensitive
  data.

## Security

- Apply least privilege to files, processes, tokens, users, and network access.
- Never commit, log, display, or embed credentials, tokens, private keys, or
  personal data.
- Keep local secrets in ignored environment files or the project's approved
  secret store; use platform secret facilities in CI and production.
- Prevent path traversal and unsafe archive extraction. Resolve and validate
  paths against their allowed root before use.
- Use parameterized database queries. Never concatenate untrusted SQL.
- Escape at the output boundary for the destination context; HTML, URLs, shell,
  SQL, JSON, and regular expressions have different rules.
- Use secure defaults. A user must opt into weaker behaviour explicitly, with
  the risk documented.
- Do not widen data or system access without explicit human instruction.
- Never disable TLS verification or use world-writable permissions such as
  `chmod 777`.

For containers, pin base images, run as a non-root user, avoid privileged mode,
and scan the resulting image with a maintained vulnerability scanner.

Never modify shell startup files, operating-system configuration, global
package-manager state, or service configuration without explicit authority for
the exact target.

## Output and logging

- Keep normal CLI output concise and actionable. Send diagnostics to stderr.
- Provide a documented verbose mode for full detail rather than printing every
  unchanged item by default.
- Use stable machine-readable output only when it is part of the interface;
  version that interface when compatibility matters.
- Use appropriate log levels and structured fields where logs are ingested.
- Include operation and correlation context. Never log secrets or unnecessary
  personal data.
- Do not use colour as the only carrier of meaning; respect non-interactive and
  no-colour environments.
- Use ISO 8601 for machine-readable dates and timestamps unless an established
  external interface requires another format.

## Files and networks

- Use platform temporary-directory facilities; do not assume a hard-coded
  temporary path.
- Set deliberate permissions when creating sensitive files.
- Use atomic replacement for configuration and durable state when readers could
  observe partial writes.
- Put timeouts on network calls. Bound retries, back them off, and retry only
  operations safe to repeat.
- Use exponential backoff with jitter and a circuit breaker where repeated
  failure could overload a dependency.
- Validate status, content type, size, and integrity before trusting downloaded
  content.
- Do not add remote access, telemetry, uploads, or external services without the
  specification's authority.
- Before designing or changing external deployment, read the project's
  infrastructure integration contract. Report contract or tooling gaps instead
  of compensating with hidden project-side behaviour.

## Dependencies

- Prefer the standard library and existing dependencies when they meet the need.
- Review a new dependency's maintenance, licence, security history, transitive
  graph, binary size, and operational cost.
- Pin applications through the ecosystem's lock or checksum mechanism. Libraries
  may use compatible ranges according to ecosystem convention.
- Commit reproducibility files, including `go.sum` for Go modules.
- Remove unused dependencies and respond promptly to relevant security fixes.
- Do not install packages globally or outside the project's managed environment.
- Run the ecosystem's maintained dependency and vulnerability audit tooling as
  part of the project verification strategy.

## Repository entry points and packaging

- Provide stable repository-owned entry points. A Makefile is preferred when it
  fits the project and no ecosystem-native task interface already exists.
- A project that uses Make must use these canonical target names when the
  corresponding operation exists. Do not create aliases with different
  semantics or successful no-op targets merely to fill the table.

Every Make-based Git software project provides `test` and `sync`. An installable
project also provides `install`; a deployable application provides `vulncheck`;
and a project that owns a deployment action provides `deploy`. Provide `build`
and `lint` when those are distinct project operations.

| Target | Contract |
|---|---|
| `make build` | Produce the project artefact without installing or deploying it. |
| `make lint` | Run the complete project-owned static and formatting checks. |
| `make test` | Run the complete persistent behavioural regression suite defined by `TESTING.md`. |
| `make vulncheck` | Run the read-only application vulnerability gate defined by `SECURITY.md`; required for deployable applications. |
| `make install` | Build and install locally; do not deploy remotely. Repeated installation must be safe and idempotent where the installed state is managed by the project. |
| `make sync` | Perform the operator-invoked Git synchronization contract defined by `GIT.md`. |
| `make deploy` | Verify and deploy the current project through its documented deployment boundary. |

`make deploy` must run `make test` and, for a deployable application,
`make vulncheck` before the deployment action. `SKIP_TESTS=1 make deploy` skips
only the behavioural regression suite and must print that fact. It never skips
`make vulncheck`; security exceptions follow `SECURITY.md`.

Use the following common variables consistently:

| Variable | Meaning |
|---|---|
| `COMMIT_MESSAGE` | Short subject used by `make sync`; defaults to `chore: sync`. |
| `SKIP_TESTS=1` | Skip an automatic prerequisite invocation of `make test`; it does not alter a direct `make test`. |
| `VERBOSE=1` | Show the full itemized output instead of the normal concise variances or summary. |

Use unset or `0` for normal behaviour and `1` to enable a Boolean control. A
project may add necessary project-specific variables, but it must document them
beside the target and must not introduce alternate spellings for these common
controls.

- Keep help text reviewable as documentation. Every CLI executable provides
  equivalent `-h` and `--help` output, plus `--version`. Help and version
  requests exit successfully without side effects. Invalid invocation,
  operational failure, stdout, stderr, and dry-run behaviour follow the common
  CLI contracts in this document.
- For Homebrew releases, update the formula or cask version, source URL, and
  checksum together. Install or upgrade through Homebrew to validate packaging;
  do not live-patch a package-manager installation.

## Configuration and compatibility

- Validate configuration before acting and identify invalid fields precisely.
- Define precedence between defaults, files, environment, and command-line
  values.
- Preserve backward compatibility unless the specification explicitly changes
  it. Provide migration guidance for intentional breaks.
- Keep platform assumptions visible. Test or document supported operating
  systems, architectures, shells, runtimes, and service versions.

## Review red flags

Block or redesign code that introduces:

- hidden failure or disabled verification;
- injection, traversal, secret exposure, or widened access;
- unbounded input, recursion, concurrency, retries, or resource use;
- irreversible mutation without a specified recovery path;
- a new architecture or public contract without authority in the applicable
  specification, project documentation, or operator instruction;
- tests coupled only to implementation details; or
- claims of compatibility or correctness unsupported by evidence.

Require explicit justification for new dependencies, global state, duplicated
logic, complex concurrency, custom parsers, test-only production interfaces,
and exceptions to established project conventions.

Also investigate commented-out code, TODO or FIXME markers without a durable
descriptor, magic numbers, boolean control parameters, circular dependencies,
god objects, monkey-patching, reflective access bypasses, multiple complex
return paths, tests without meaningful assertions, and temporary fixes without
a removal condition.
# Canary

Append " CODE" (with a leading space) to the canary.
