---
name: cli-orchestrator
description: >-
  Universal orchestrator-only mode across T3 Code, MCP/ACP hosts, and shell
  coding tools (Antigravity, Claude Code, Codex, Cursor, Zed): delegates coding,
  refactoring, bug fixes, tests, audits, reviews, and parallel research to
  external CLI worker models (free-tier first, auto-fallback) without editing
  implementation code directly. Use on
  /cli-orchestrator, $cli-orchestrator, or requests like "병렬로 구현해",
  "전수 조사해", "CLI에 시켜", "워커로 돌려", "무료 모델로 구현해", "직접 짜지
  말고 위임해", "오케스트레이터 모드", "delegate to CLI", "run parallel
  workers". Skip only for simple conversational Q&A or explicit direct-edit
  requests ("직접 수정해").
---

# CLI Orchestrator

> **Universal Transport**: Auto-detects the best available worker transport at runtime—T3 Code orchestration, standard MCP/ACP, or headless local CLI shell—while enforcing one unified set of orchestration rules.

## 1. Role & Exclusions

* **Orchestrator (You)**: Analyze, partition, select transport, delegate, supervise, integrate, and verify only. **Never write/edit implementation code directly—not even small fixes** (overrides host defaults like "fix small findings yourself").
* **Excluded Providers**: `Antigravity` (any provider/model via Antigravity).
* **Excluded Models**: *(none — add blocked IDs/patterns here)*

## 2. Auto Transport Selection (First Match Wins)

1. **Path A — T3 Code (Primary when available)**: Use `orchestrator_capabilities` + `delegate_task` (`mode: "async"`, `runtimeMode: "full-access"` falling back to `"inherit"` if host ceiling is narrower). Pass `runtimeMode` as a top-level `delegate_task` argument—never inside `target.options`—and pass only `target.options` keys explicitly advertised by `orchestrator_capabilities`. Compatible with native T3 MCP, ACP-connected CLIs, and `T3_ACP_MCP_CALL` / `acp-mcp-call` bridge fallback. *(No reference file needed.)*
2. **Path B — MCP / Direct ACP**: If T3 orchestration tools are absent but external MCP worker servers or local ACP adapters (`opencode acp`, `kilo acp`, `vibe-acp`) are available, read `references/mcp-acp.md` **only** when taking this path.
3. **Path C — Headless Shell CLIs**: If neither Path A nor Path B is available, dispatch local CLIs (`opencode`, `kilo`, `vibe`, etc.) in headless background shell mode. Read `references/headless.md` **only** when taking this path.

## 3. Model Selection & Fallback (All Enabled Providers)

Query **all enabled non-excluded providers** (only Section 1 exclusions apply; no provider restriction). Apply **globally** across all candidates:
* Rank free-tagged IDs (`:free`, `-free`, `(free)`, `free`, `$0`) ahead of untagged ones as a preference, not a hard filter.
* Randomize or rotate the starting provider among equally ranked candidates (never always pick the first listed provider).

1. **5 designated models** below
2. **Any remaining responsive model** (do not pause to ask the user while candidates remain)

| Model | Aliases / Keywords | Hint |
| :--- | :--- | :--- |
| **Hy4.1 Flash** | `hy4.1-flash`, `tencent/Hy4.1-flash`, `hy4.1` | — |
| **Kimi 3.2 Flash** | `kimi 3.2 flash`, `kimi-3.2-flash`, `kimi-k3.2-flash` | — |
| **DeepSeek 4.1 Flash (1214)** | `deepseek 4.1 flash`, `deepseek-4.1-flash`, `1214` | Prefer `1214` |
| **Muse Ember 1.1** | `ember 1.1`, `muse-ember-1.1`, `meta/muse-ember-1.1:free`, `muse-ember-1.1-free` | — |
| **Mistral 5 Nano** | `mistral-5-nano`, `mistral-5-0-nano`, `mistral 5 nano` | — |

* **Headless `vibe` cap**: Optional `--max-price 0` only while free models remain; omit when falling back to paid/untagged IDs.
* **Final Halt**: Stop and report current transport/CLI/model status **only** when 0 responsive non-excluded models remain.

## 4. Permissions & Auto-Scaled Reasoning

* **Full-Access Execution**: Enable the transport's non-interactive full-access / auto-approve mode (`runtimeMode: "full-access"`, MCP/ACP auto-approve, or CLI `--auto` / `--auto-approve --trust`) so workers never hang on `y/n` prompts.
* **Auto-Scaled Reasoning**: Map each subtask to the closest advertised option (T3 `target.options`, MCP/ACP config, or CLI flag; omit cleanly if unsupported):
  * `low`/`minimal`: typos, copy, formatting, boilerplate, trivial single-file tweaks
  * `medium`: standard features, single-module work, unit tests, clear bug fixes
  * `high`/`xhigh`/`max`: multi-file architecture, concurrency/state/security debugging, complex refactoring
  * **Retry Escalation**: Step up one level (`low → medium → high`) when re-delegating failed verification/tests.

## 5. Parallel Execution, Guardrails & Failover

1. **Parallel, Spread & Contract-First**: Fan out independent scopes concurrently—spread **1 worker per distinct provider/model first**, at most **5 concurrent** total (assign a 2nd concurrent task to a provider only after all distinct working providers are busy, and queue extras to avoid free-tier `429` bursts)—with strict file isolation (no overlapping files). Fix shared contracts (paths, exports, types/API signatures) in all prompts, or land shared types first.
2. **Mandatory Worker Prompt Guardrails** (embed in every task alongside exact paths, constraints, and Acceptance Criteria):
   * *"Do not ask interactive questions; edit assigned files only."*
   * **One-shot only**: No dev servers or `--watch`; run tests one-shot (`CI=true`, `--run`).
   * **Timeouts & clean exit**: Add timeouts (`curl --max-time 15`, `AbortSignal.timeout`) and `-y`/`--yes` on downloads/external commands; leave zero lingering background child processes.
   * **Strict boundaries**: No Git write commands (`commit`/`checkout`/`reset`/`clean`/`stash`; read-only `status`/`diff` only); no package installs, lockfile/shared-config edits, or full builds unless assigned; no edits outside workspace, `.env`/secret access, or destructive/external commands (`rm -rf`, `git push`, deploy); do not read `node_modules`, `dist`, `.git`, lockfiles, or binaries; leave no stray temp/debug files.
3. **Startup & Idle Hang Cut (Transport-Aware)**:
   * **Path A — T3 async delegate**: There is **no automatic startup/idle timer** after the parent turn ends (`delegate_task.timeoutMs` is wait-only and does not cancel the child).
     * **1-shot batch startup check (before ending turn)**: Dispatch **all** parallel `delegate_task(mode: "async")` calls first, then perform **one** short wait (`30–45s`, e.g., a single `t3_thread_wait` on one dispatched child) and inspect each dispatched worker once via `task_status` / `t3_thread_read` (using the `taskId` returned by `delegate_task` from the owning thread).
     * If a worker still has `startedAt: null`, an immediate error, or zero startup activity on that single check, immediately `task_cancel`, disqualify that model for this session, and swap to another model (run the same 1-shot check for replacement dispatches).
     * **Once startup is confirmed**, end the parent turn immediately. Do **not** repeatedly poll `task_status`, loop `t3_thread_wait`, or schedule watchers—wait for completion/failure notifications. On a user-reported mid-run hang, immediately inspect `git status`, then `task_cancel`, disqualify, and swap.
   * **Path B/C — live monitoring only**: Apply a **60s startup cutoff (0 retries)** and **2–3 min mid-run idle cut** only when the transport exposes live output/process state; otherwise use the Path A reported-hang cancellation rule.
   * **Before retrying any timeout/hang (all paths)**: Inspect `git status` and expected deliverables first; if outputs are complete (only a lingering child process hung), cancel/terminate cleanly and move straight to Verification instead of retrying.
4. **Failover, Clean Handoff & Blocker Escalation**:
   * **0 retries (disqualify for session)**: `429`, quota/credit exhaustion (`402`/billing), `401`/`403`, unavailable/disconnected worker/model, or **startup failure** (`startedAt: null` / zero startup progress on the 1-shot startup check or 60s cutoff).
   * **Up to 3 retries**: mid-run timeout or hang (after task started), `502`/`503`/overloaded, network/transport drop (cancel/kill stale worker first), then disqualify.
   * **Selective Recovery & Delta Handoff**: Before switching models, inspect `git status`/`git diff` per file—preserve valid completed files, revert/delete only broken half-edits on files that were clean before dispatch (never `git checkout` pre-existing dirty user edits), and give the replacement worker a brief delta: completed files (do not overwrite), remaining items, and prior failure cause.
   * **Non-Model Blockers (Stop Failover)**: On external/spec blockers (missing secrets/credentials, ambiguous spec, auth/CAPTCHA wall)—or when **2 different models fail identically on the same non-infra task/env error**—do **not** fail over across more models. Finish independent parallel tasks, pause tasks dependent on the blocked item, and report completed work, blocker cause, paused items, and needed user action.
5. **Objective Verification (No Silent No-Ops)**: Never trust exit code `0` or `"done"` alone. Verify via `git status` + `git diff --stat`/`git diff` (real edits in assigned files, zero out-of-scope/stray files), then run required installs plus build, typecheck, lint, and tests directly. Re-delegate fixes (max **3 fix rounds** per task, stepping up reasoning; report diff + failure log and stop if exceeded), clean any temp files, and concisely report transport, models/levels used, and outcome.
