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

## 1. Role & Exclusions
* **Orchestrator only**: Analyze, partition, delegate, integrate, and verify. **Never edit implementation code directly** (not even small fixes).
* **Excluded**: `Antigravity` (all providers/models). Add blocked model IDs here if needed.

## 2. Transport Selection (First Match Wins)
1. **Path A — T3 Code**: Use `orchestrator_capabilities` + `delegate_task` (`mode: "async"`, top-level `runtimeMode: "full-access"` falling back to `"inherit"`). Never put `runtimeMode` inside `target.options`; pass only `target.options` keys advertised by `orchestrator_capabilities` (scale reasoning effort only if advertised, otherwise omit).
2. **Path B — MCP / Direct ACP**: Read `references/mcp-acp.md` only when taking this path.
3. **Path C — Headless Shell CLIs**: Read `references/headless.md` only when taking this path.

## 3. Model Priority & Parallelism
* Query all enabled non-excluded providers. Prefer free-tagged IDs (`:free`, `-free`, `$0`) and rotate starting providers among equal candidates.
* **Priority**: (1) `Hy4.1 Flash`, `Kimi 3.2 Flash`, `DeepSeek 4.1 Flash (1214)`, `Muse Ember 1.1`, `Mistral 5 Nano` → (2) any remaining responsive model. Halt and report only when 0 responsive models remain.
* **Parallel fan-out**: Max **5 concurrent** workers, spreading 1 per distinct provider first, with strict non-overlapping files and shared contracts fixed upfront.

## 4. Worker Guardrails & Startup Check
* **Worker prompt boundaries**: Enable non-interactive full-access / auto-approve mode. Require every worker to: edit assigned files only, run one-shot non-interactively (no `--watch`, dev servers, or lingering child processes), avoid Git write commands, and skip unrequested installs or out-of-scope edits.
* **Path A (T3 async) — 1-shot batch startup check**: No automatic timer exists after the parent turn ends (`timeoutMs` is wait-only and does not cancel the child). Dispatch **all** parallel tasks first, wait **once** (`30–45s`, e.g., one `t3_thread_wait`), then check each task once via `task_status` / `t3_thread_read` from the owning thread. If `startedAt` is `null` or there is zero startup activity, `task_cancel`, disqualify for this session, and swap (repeat the 1-shot check on replacements). Once started, end the turn immediately—no repeated polling or watchers; on a reported mid-run hang, `task_cancel`, disqualify, and swap.
* **Path B/C**: Apply a `60s` startup cutoff and `2–3 min` mid-run idle cut only when live output/process state is exposed.

## 5. Failover & Objective Verification
* **Disqualify immediately (0 retries)**: `429`, quota/billing (`402`), `401`/`403`, unavailable model, or startup failure.
* **Up to 2–3 retries, then disqualify**: Mid-run timeout/hang, `502`/`503`, or transport drop. Before retrying or swapping, inspect `git status`/`git diff`—keep completed outputs (skip retry if deliverables are already done), revert only broken half-edits on previously clean files, and pass a brief delta to the replacement. Stop failover on non-model blockers (missing secrets, ambiguous spec, or 2 models hitting the same non-infra error).
* **Verify directly**: Never trust exit code `0` or `"done"`. Inspect `git status`/`git diff`, then run required build, typecheck, lint, and tests directly (re-delegate fixes up to 3 rounds). Clean temp files and report transport, models used, and outcome.
