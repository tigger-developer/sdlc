---
title: Calling an Independent Reviewer
version: 1
last-updated: 2026-12-18
---

# Calling an independent reviewer

This procedure is for the caller under `AUDITS.md`. The independent reviewer
starts at `INDEPENDENT-AUDITOR.md`.

Only a current, explicit operator request for the specific independent audit
permits this route. An ordinary self-audit requirement, configured model or
selected workflow does not. The caller:

- Resolves the effective `delivery.audit` selection before starting a reviewer:
  read `/opt/sdlc/sdlc.yaml` and the project's `.sdlc/project.yaml` when present,
  applying the documented project-over-global precedence and any explicit
  invocation override. Select the configured `harness`, `provider` where that
  harness uses one, `model`, and optional `reasoning_effort`. An absent effort
  leaves the model's effort choice alone; do not invent a default. Check the
  selected harness and model's supported effort levels before requesting one.
- Requests those values through the fresh-context invocation's native controls.
  A skill does not change the current session's model. A native sub-agent may
  select a model or effort only when its invocation interface actually exposes
  that control. Skill preferences are advisory metadata; a harness may ignore
  them. If a configured control cannot be applied, disclose and record the
  actual setting and the limitation. Do not claim the configured selection was
  applied or silently substitute another reviewer. An operator may authorize
  a different selection for this invocation; record that override.
- For a headless review, starts a **new, non-resumed process** of the selected
  harness from the project task root. Passes the review brief as one prompt;
  directs the reviewer to `/opt/sdlc/docs/INDEPENDENT-AUDITOR.md` as its first
  SDLC entry point. Do not launch the author harness merely because it is
  already open. Map the effective selection to the installed CLI's controls:

  | Harness | Headless entry and selection controls |
  |---|---|
  | Codex | `codex exec -C <project-root> -m <model> --sandbox read-only`; add `-c model_reasoning_effort=<effort>` only when configured. The usual OpenAI provider needs no separate flag. |
  | Claude Code | `claude -p --model <model> --permission-mode plan`; add `--effort <effort>` only when configured. Its normal Anthropic provider needs no separate flag. |
  | Copilot | `copilot -p <brief> --model <model>`; add `--reasoning-effort <effort>` only when configured. Use only with a verified read-only tool and filesystem policy; non-interactive mode's `--allow-all-tools` is not a read-only control. |
  | Hermes | `hermes -z <brief> --provider <provider> -m <model>`; add `--reasoning <effort>` only when configured. `--safe-mode` also disables the rules and is not an audit isolation control. |
  | Goose | `goose run --text <brief> --provider <provider> --model <model> --no-session`; set `GOOSE_THINKING_EFFORT=<effort>` for that process only when configured and supported. Its accepted levels and provider mapping can differ from the configured spelling. |

  For Codex and Claude, supply the brief through the installed CLI's prompt or
  standard-input form; for the others, use their documented prompt argument.
  Treat this table as an option map, not a command to copy with literal angle
  brackets. Check the installed CLI's help and the selected provider/model's
  effort support before launch; do not silently coerce a value or rely on
  persistent defaults to supply a missing override. If the configured provider
  cannot be selected by that harness, report the mismatch before launch.
  Preserve the process's exit status, response and trusted launch metadata.
- Starts one fresh reviewer with no inherited author conversation or reasoning.
  Supplies the entry-point path, review purpose/profile, permitted project paths,
  exact candidate, requirements/brief and original evidence. Includes unresolved
  prior findings as evidence, not the desired verdict or a coached conclusion.
- Verifies both context separation and read-only access before launch. The
  reviewer must be unable to change the candidate, audit record or other
  project files. Native read-only controls may help; a managed headless job
  also needs a verified filesystem/tool boundary, especially where the CLI has
  no read-only mode or loads write-capable extensions. Do not disable governing
  instructions or command guards to obtain isolation. If the chosen route
  cannot avoid inherited author context or enforce read-only scope, reports
  that limitation and uses an
  authorized self-review without calling it independent, only where the selected
  profile permits that fallback. An independence-required profile stays unresolved.
- Finishes and self-reviews the phase-specific package before submission. An
  incomplete package is not a request for the auditor to plan the next work.
- States whether a human is currently supervising the work live in the session.
  Requires the auditor to confirm that status before issuing PROVISIONAL PASS.
  On receipt, independently treats a provisional result without current live
  supervision as FAIL, preserving the original response and recording why it
  was rejected. Missing or ambiguous supervision never permits advancement.
- Settles required checks and freezes the candidate before review. The reviewer
  receives read-only scope; the caller owns remediation, records and workflow
  progression. No reviewer launches another reviewer.
- Records the reviewer's actual verdict and findings without rewriting them,
  together with actual separation, invocation settings, overrides and
  limitations, within the canonical `audits.yaml` record under `AUDIT-RECORD.md`.
  Verify launch settings from the invocation or trusted metadata rather than
  the reviewer's self-report. Recheck affected evidence after remediation.
  Re-review uses the same authorized scope and REVIEW's five-round ceiling per
  ticket and gate; a
  standalone invocation is one review unless further rounds were authorized.

The reviewer reads none of this caller orchestration. Its complete operating
instructions are in INDEPENDENT-AUDITOR; it selects engineering criteria only.
