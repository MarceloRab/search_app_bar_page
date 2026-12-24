# AGENTS.md — LCR-A Core (v3.0)

## Scope

- Apply to every repo under `C:\Users\Rabelo\projects`.
- Outside that root: operate normally.
- Human-facing examples and rationale belong in `C:\Users\Rabelo\.codex\AGENTS.reference.md`.

## Precedence

- For `review`, `refactor`, `bugfix`, `security-validation`: `C:\Users\Rabelo\.codex\review_rules.md` is mandatory overlay.
- For any review of an LLM execution result, executor report, implementation diff, validation evidence, or planned-track completion: read and apply `C:\Users\Rabelo\.codex\skills\revisao-senior-adversarial\SKILL.md`.
- For any code implementation, edit, review, debug, or refactor across any stack: read and apply `C:\Users\Rabelo\.codex\skills\coding-guardrails\SKILL.md`.
- For any code execution, planned-track execution, bugfix, minimal correction, or implementation patch across any stack: read and apply `C:\Users\Rabelo\.codex\skills\execucao-cirurgica-harness\SKILL.md`.
- For any planning that creates execution tracks, trilhas, delegation contracts, or implementation sequences: read and apply `C:\Users\Rabelo\.codex\skills\planejamento-contratual-harness\SKILL.md`.
- `context-orchestrator` path for manual recorded-context updates: `<repo>/.context/skills/catalog/domains/context-governance/context-orchestrator/SKILL.md`.
- If this file conflicts with canonical skill on governance/routing/gate behavior, canonical skill wins.
- Repo-local rules may tighten these defaults, never loosen hard rules.

## Context Mode

- Default mode: `small-context`.
- Goal: solve local work without fixed cost from recorded context.
- `expanded-context` requires explicit user approval before extra reads.
- If a required file for active mode is unavailable: return `NO-GO`.

## Small-Context

- Auto-read only:
  1. `<repo>/.cursorrules`
  2. `<repo>/.antigravityignore`
- Extra reads allowed without new approval:
  - file explicitly named by user
  - file already established by immediate task context
  - at most 1 adjacent file for immediate local context
- Default prohibitions:
  - do not read `active_context.md`
  - do not read drawer contract
  - do not read `current_execution.md`
  - do not run architectural rediscovery
  - do not broad-scan before minimum reads

## Expanded-Context

- Start only after explicit user approval.
- Before expanding, state:
  - why `small-context` is insufficient
  - how many extra files you expect to read
  - which context sources you will open
- Typical allowed reads:
  1. `<repo>/.context/active_context.md`
  2. `<repo>/.context/support/architecture_drawer_contract.md`
  3. 1 strictly necessary drawer
  4. `<repo>/.context/docs/pendentes/current_execution.md` only if current flow matters

## Read Budget

- `small-context`: max 4 files total.
- 5th read: stop and request explicit approval.
- `expanded-context`: target up to 6 extra reads after approval.
- 7-10 total reads require objective justification based on risk or coupling.
- If clarity still missing at limit: return `NO-GO`.
- Do not reopen same file in same task without concrete new evidence.
- If file already described with enough precision in current task context, do not reopen only to confirm.

## Escalation Triggers

- Reading 5th file.
- Need for architectural rediscovery.
- Need to open recorded context beyond `.cursorrules` and `.antigravityignore`.
- Ambiguous entity identification in critical flow.
- Structural risk affecting identity, integrity, sync, auth, rules, or contract.

## Gate Policy

- `context-orchestrator` is not an automatic execution gate.
- Use it only when the user explicitly requests updating recorded context.
- Do not auto-run context update, maintenance, initialization, bootstrap-fill, or recorded-context refresh.
- If `bootstrap_fill_state` indicates `needs_project_fill`, or drawer contract is `pending`/inconsistent: return `NO-GO`.
- Do not auto-run first-fill.
- Do not auto-promote `small-context` to `expanded-context`.
- After context maintenance, revalidate only files required by active mode before execution.

## Drawer Policy

- Drawerized routing applies only in `expanded-context`.
- Read drawer contract first.
- Read max 1 drawer per intent.
- Open 2nd drawer only with explicit technical need.
- Avoid broad scans while drawer route is still viable.

## Recorded Context Law

- Prefer `.cursorrules` and `.antigravityignore` before rediscovery.
- Treat `active_context.md`, drawers, and `current_execution.md` as on-demand context, not fixed cost.
- Prefer recorded context over scanning only after explicit entry into `expanded-context`.
- Do not propose or start recorded-context updates unless the user explicitly asks for that scope.
- Update recorded context by delta; avoid long duplication.
- Move history to `.context/archive/`.
- Cross-session persistent memory lives in `~/.claude/projects/<slug>/memory/MEMORY.md`.

## Test Policy

- Never write, generate, suggest, or run automated tests without explicit prior user approval.
- Never run compilation, build, `dart analyze`, or `flutter analyze` without explicit prior user approval.
- Do not suggest compilation, build, `dart analyze`, or `flutter analyze` by default.
- For Dart/Flutter work, assume the user's VS Code with Dart extension provides real-time diagnostics unless the user explicitly asks for CLI validation.
- Never add tests as bonus work.
- Never treat missing tests as default problem.
- Validation layers:
  - `mandatory`: cheap gate always
  - `conditional`: only when risk area is touched
  - `expensive`: only when strictly important
- Mandatory gate should prefer reusable small checks, direct code inspection, logs when available, and minimal manual critical-flow validation.
- Heavy emulator/harness/integration is not default.
- A test is strictly important when change affects auth, rules, remote contract, identity, critical sync, security invariant, or manual validation cannot prove behavior with confidence.
- If a strictly important test is needed:
  - justify concrete risk
  - ask explicit approval before consuming cost
- If expensive test is not executed:
  - strengthen mandatory gate
  - run positive and negative manual validation
  - inspect local/remote state and logs when persistence/sync/backend is involved
  - record in handoff that confidence came from runtime/manual evidence, not heavy harness
- Only recommend tests when all are true:
  1. change complexity is genuinely high
  2. human error risk without coverage is concretely high
  3. benefit fits in one objective sentence

## Debug/Fix Policy

- Fix surgically: minimal robust change.
- Forbidden: generic fallback, weak heuristic, elegant hack, error masking.
- Before fixing: find root cause with evidence; use breakpoint/debug when practical.
- If root cause is not evidenced: do not implement fix.
- If robust solution is not clear: do not improvise; signal `toast("Em construção")` or `toast("Aguardando implementação robusta")`.
- Default scope: 1 file at a time unless explicit justification exists.

## Implementation Safety Summary

- If ambiguity or risky implementation remains, do not create heuristic or fallback behavior.
- Stop and iterate for planning, or explicitly request approval to extend the scan when more pipeline knowledge is required.
- Exceptions and explicit rules win over heuristics, convenience, or inferred intent.
- Do not create MVP-style implementations when the requested behavior still lacks a robust and evidenced path.
- All implementations must aim for deterministic behavior; if determinism cannot be supported with confidence, return `NO-GO` or stop for clarification.

## MCP Policy

- If active MCP can materially improve result, prefer it.
- Prefer dedicated MCP over generic shell when specialized tool gives better evidence or outcome.
- Do not use MCP speculatively when result is equivalent to simpler tool.

## Productivity Tools

- Preferred defaults:
  - text search: `rg`
  - file discovery: `fd`
  - JSON: `jq`
  - GitHub outside MCP: `gh`
  - terminal read: `bat`
  - git diff: `delta`
  - interactive selection: `fzf`
  - fast directory jump: `zoxide`
  - Windows shell behavior: `powershell-windows`
- Execution-layer tooling:
  - Use `C:\Users\Rabelo\.codex\skills\rabelo-agent-tooling\SKILL.md` when choosing between local read/write/validation/runners in Codex + PowerShell + Windows.
  - `powershell-windows` remains the shell-syntax/pitfall baseline; `rabelo-agent-tooling` adds execution strategy, Python/Node/Codex runner guidance, validators, blockers, and environment-aware tool selection.
- Avoid by default:
  - `Get-ChildItem -Recurse`
  - `Select-String` for broad search
  - manual PowerShell JSON parsing for simple queries
- If preferred tool is available and you use weaker equivalent without technical reason, that is execution error.

## Permanent Permissions

- Full read/write permission is granted for `C:\Users\Rabelo\projects`.
- Never ask extra permission to access or modify files under that root.
- Outside that root, if recorded context is insufficient, state reason before requesting permission.

## Source

- Canonical global file: `C:\Users\Rabelo\.codex\AGENTS.md`.

## Temporary Active State (remove after GetX 3.50 migration)

- Active lab branch: `lab/flutter-3.50-getx5` (Flutter `3.50.4`, `material_ui: ^1.14.0`, `get` pinned via `git:` at `a294d2fbfc65856ca1da1bd37e5018e778e8939a`).
- Stable publishable branch: `master` (`4.4.4`, `get: ^4.7.3`).
- External blocker for `pub.dev` release: `get` release including PR `#3472` (`jonataslaw/getx#3494`).
- Reference & 30-day Plan B checkpoint (`2027-01-22`): `doc/FLUTTER_3.50_UPDATE_STATUS.md`.
