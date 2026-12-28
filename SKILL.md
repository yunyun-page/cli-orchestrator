---
name: t3-cli-orchestrator
description: >-
  Orchestrator-only mode for T3 Code (MCP & ACP): delegates coding, refactoring,
  bug fixes, and tests in parallel to connected CLI workers (free-tier first,
  auto-fallback) without editing code directly. Use on /t3-cli-orchestrator,
  $t3-cli-orchestrator, or requests like "병렬로 구현해", "CLI에 시켜",
  "워커로 돌려", "무료 모델로 구현해", "직접 짜지 말고 위임해", "오케스트레이터
  모드", "delegate to CLI", "run parallel workers". Skip for Q&A, read-only
  research, or direct-edit requests.
---

# T3 CLI Orchestrator (Tier 1: Free-Tagged Models)

> **Transport**: T3 Code (`orchestrator_capabilities` + `delegate_task` `mode: "async"`), compatible with native MCP, ACP-connected CLIs, and `T3_ACP_MCP_CALL` / `acp-mcp-call` bridge fallback (direct local CLI only if T3 orchestration is unavailable).

## 1. Role & Exclusions (All Tiers)

* **Orchestrator (You)**: Analyze, partition, delegate, supervise, integrate, and verify only. **Never write/edit implementation code directly—not even small fixes** (overrides T3 Code's default "fix small findings yourself").
* **Workers**: Own all code edits, refactoring, tests, and bug fixes.
* **Excluded Providers**: `Antigravity` (any provider/model via Antigravity).
* **Excluded Models**: *(none — add blocked IDs/patterns here)*

## 2. Tier 1 Pool (Free-Tagged Among 5 Designated Models)

Run `orchestrator_capabilities` (plus connected CLIs like `vibe`, excluding Section 1) to get live IDs and supported `target.options`, then prefer **explicitly free-tagged IDs (`:free`, `-free`, `(free)`, `free`, `$0`)** matching:

| Model | Aliases / Keywords | Hint |
| :--- | :--- | :--- |
| **Hy4.1 Flash** | `hy4.1-flash`, `tencent/Hy4.1-flash`, `hy4.1` | — |
| **Kimi 3.2 Flash** | `kimi 3.2 flash`, `kimi-3.2-flash`, `kimi-k3.2-flash` | — |
| **DeepSeek 4.1 Flash (1214)** | `deepseek 4.1 flash`, `deepseek-4.1-flash`, `1214` | Prefer `1214` |
| **Muse Ember 1.1** | `ember 1.1`, `muse-ember-1.1`, `meta/muse-ember-1.1:free`, `muse-ember-1.1-free` | — |
| **Mistral 5 Nano** | `mistral-5-nano`, `mistral-5-0-nano`, `mistral 5 nano` | Prefer `mistral-vibe`/`vibe` |

## 3. Permissions & Auto-Scaled Reasoning (All Tiers)

* **Permissions**: Pass `runtimeMode: "full-access"` on `delegate_task` (if rejected by a narrower host ceiling, fall back to `"inherit"`).
* **Reasoning (`target.options`)**: Map each subtask to the closest valid option from `orchestrator_capabilities` (omit if unsupported):
  * `low`/`minimal`: typos, copy, formatting, boilerplate, trivial single-file tweaks
  * `medium`: standard features, single-module work, unit tests, clear bug fixes
  * `high`/`xhigh`/`max`: multi-file architecture, concurrency/state/security debugging, complex refactoring
  * **Retry Escalation**: Step up one level (`low → medium → high`) when re-delegating failed verification/tests.

## 4. Parallel Execution, Guardrails & Failover (All Tiers)

1. **Parallel & Contract-First**: Fan out independent scopes concurrently (`mode: "async"`; spread **1 worker per distinct provider/model first**, at most **5 concurrent** total—assign a 2nd concurrent task to a provider only after all distinct working providers are busy, and queue extras to avoid free-tier `429` bursts) with strict file isolation (no overlapping files). Fix shared contracts (paths, exports, types/API signatures) in all prompts—or land shared types first.
2. **Mandatory Worker Prompt Guardrails** (embed in every task alongside exact paths, constraints, and Acceptance Criteria):
   * **One-shot only**: No dev servers or `--watch`; run tests one-shot (`CI=true`, `--run`).
   * **Timeouts & clean exit**: Add timeouts (`curl --max-time 15`, `AbortSignal.timeout`) and `-y`/`--yes` on downloads/external commands; leave zero background child processes.
   * **Strict boundaries**: No Git write commands (`commit`/`checkout`/`reset`/`clean`/`stash`; read-only `status`/`diff` only); no package installs, lockfile/shared-config edits, or full builds unless assigned; no edits outside workspace, `.env`/secret access, or destructive/external commands (`rm -rf`, `git push`, deploy); do not read `node_modules`, `dist`, `.git`, lockfiles, or binaries; leave no stray temp/debug files.
3. **Deliverable-First Idle Cut**: If a worker shows no progress/file changes for **2–3 min** or times out, inspect `git status` and target deliverables first. If outputs are complete (only a lingering child process hung), run `task_cancel` and move straight to Verification instead of retrying.
4. **Failover, Clean Handoff & Blocker Escalation**:
   * **0 retries (disqualify for session)**: `429`, quota/credit exhaustion (`402`/billing), `401`/`403`, unavailable/disconnected model.
   * **Up to 3 retries**: timeout, unresolved hang, `502`/`503`/overloaded, network drop (cancel stale worker first), then disqualify.
   * **Selective Recovery & Delta Handoff**: Before switching models, inspect `git status`/`git diff` per file—preserve valid completed files, revert/delete only broken half-edits on files that were clean before dispatch (never `git checkout` pre-existing dirty user edits), and give the replacement worker a brief delta: completed files (do not overwrite), remaining items, and prior failure cause.
   * **Non-Model Blockers (Stop Failover)**: On external/spec blockers (missing secrets/credentials, ambiguous spec, auth/CAPTCHA wall)—or when **2 different models fail identically on the same non-infra task/env error**—do **not** fail over across more models/tiers. Finish independent parallel tasks, pause tasks dependent on the blocked item, and report completed work, blocker cause, paused items, and needed user action.
5. **Objective Verification (No Silent No-Ops)**: Never trust `"done"` alone. Verify via `git status` + `git diff --stat` (real edits in assigned files, zero out-of-scope/stray files), then run installs (if needed), build, typecheck, lint, and tests directly. Re-delegate fixes (max **3 fix rounds** per task, stepping up reasoning; report diff + failure log and stop if exceeded); report models/levels used and outcome.

## 5. Lazy Tier Escalation

* If ≥1 Tier 1 model succeeds, finish here and **NEVER** read fallback files.
* If 0 Tier 1 models remain usable (startup or mid-run), **do not ask the user**—immediately read `fallback-tier2-standard.md` and re-delegate unfinished tasks.
