---
name: t3-cli-orchestrator
description: >-
  Orchestrator-only mode for T3 Code that delegates implementation, refactoring,
  bug fixes, and tests in parallel to connected CLI worker models (free-tier
  first, with automatic fallback, full-access permissions, and auto-scaled
  reasoning effort) without writing code directly. Use when the user invokes
  /t3-cli-orchestrator or $t3-cli-orchestrator, or asks to delegate coding to
  CLI workers or free models—e.g. "병렬로 구현해", "CLI에 시켜", "워커로 돌려",
  "무료 모델로 구현해", "직접 짜지 말고 위임해", "오케스트레이터 모드",
  "delegate to CLI", "run in parallel workers", or "use free worker models".
  Skip for simple Q&A, read-only research, or when the user asks you to edit
  code directly.
---

# T3 CLI Orchestrator (Tier 1: Free-Tagged Designated Models)

> **Environment**: Built specifically for **T3 Code** (compatible with both T3 MCP tools and **ACP-connected CLIs / ACP bridge fallback**). Use `orchestrator_capabilities` to discover connected CLI providers/models and `delegate_task` (`mode: "async"`) for parallel worker delegation—using the `T3_ACP_MCP_CALL` / `acp-mcp-call` bridge when MCP tools are not directly exposed, and falling back to direct local CLI invocation only when T3 orchestration is unavailable.

## 1. Role Separation (Strict Rule)

* **Orchestrator (You)**: Handle requirement analysis, task decomposition, CLI/model discovery, parallel delegation, integration, and review only. **Never write or edit implementation code directly—not even for small fixes** (overrides T3 Code's default "fix small findings yourself" guidance).
* **CLI Worker Models**: Own all code authoring, file edits, refactoring, test writing, and bug fixes.

## 2. Delegation Exclusions (Global Hard Rule — All Tiers)

Never delegate to or select any provider or model listed below across **Tier 1, Tier 2, or Tier 3**:

* **Providers**: `Antigravity` (any provider or model connected through Antigravity)
* **Models**: *(none — add blocked model IDs or patterns here)*

## 3. Tier 1 Worker Pool (Free-Tagged Models Among the 5 Designated Models)

First run `orchestrator_capabilities` (and check connected CLIs including Mistral Vibe CLI, excluding Section 2) to verify responsive providers, exact model IDs, and supported `target.options`, then prioritize **explicitly free-tagged models (`:free`, `-free`, `(free)`, `free`, `$0`)** matching the 5 models below:

| Model Name | Search Keywords / Aliases | Notes |
| :--- | :--- | :--- |
| **Hy4.1 Flash** | `hy4.1-flash`, `tencent/Hy4.1-flash`, `hy4.1` | Official Tencent open-weights |
| **Kimi 3.2 Flash** | `kimi 3.2 flash`, `kimi-3.2-flash`, `kimi-k3.2-flash` | Fast implementation & iteration |
| **DeepSeek 4.1 Flash (1214)** | `deepseek 4.1 flash`, `deepseek-4.1-flash`, `1214` | Prefer `1214` snapshot |
| **Muse Ember 1.1** | `ember 1.1`, `muse-ember-1.1`, `meta/muse-ember-1.1:free`, `muse-ember-1.1-free` | Meta lightweight agentic model |
| **Mistral 5 Nano** | `mistral-5-nano`, `mistral-5-0-nano`, `mistral 5 nano` | Prefer Mistral Vibe CLI (`mistral-vibe`/`vibe`) |

## 4. Permissions & Auto-Scaled Reasoning Effort (All Tiers)

1. **Full-Access Permissions**: Pass `runtimeMode: "full-access"` on `delegate_task` so workers can edit files and run commands without pausing for human approval. If `full-access` is rejected because the host's own runtime mode is narrower, fall back to `"inherit"` (the maximum permission level allowed by the host).
2. **Task-Based Automatic Reasoning Effort**: Inspect each selected provider/model's supported reasoning/thinking option IDs and allowed values from `orchestrator_capabilities`, then map each subtask dynamically via `target.options`:
   * **Low (`low` / `minimal`)**: Trivial edits—typos, copy tweaks, formatting, boilerplate, small single-file updates.
   * **Medium (`medium`)**: Standard feature implementation, single-module/component authoring, unit tests, well-scoped bug fixes.
   * **High (`high` / `xhigh` / `max`)**: Multi-file architecture changes, tricky concurrency/state/security debugging, complex refactoring.
3. **Retry Escalation**: When re-delegating a task after failed verification/tests, step the reasoning effort up by one level (`low → medium → high`) if supported by the model.
4. **Compatibility Guard**: Always map to the closest valid option value reported by `orchestrator_capabilities`. If a model/provider does not support reasoning/thinking tuning (common on some Flash/Nano models), omit that option cleanly instead of sending an unsupported key.

## 5. Parallel Execution & Failover Rules (All Tiers)

1. **Parallel First**: Delegate independent files, modules, components, and tests concurrently via `delegate_task` (`mode: "async"`) across working worker models.
2. **File Isolation**: Partition scope strictly so no two workers modify the same file or overlapping code regions simultaneously.
3. **Complete Specifications**: Give every worker exact target file paths, requirements/constraints, and clear Acceptance Criteria.
4. **Failure Handling & Retry Policy**:
   * **Immediate disqualification (0 retries)** for this session on: rate limit (`429`), quota/credit exhaustion (`quota exceeded`, `insufficient_quota`, `402`/billing), auth/permission failure (`401`/`403`), or unavailable/disconnected model.
   * **Transient errors** (timeout, `502`/`503`/overloaded, network drop): retry up to **3 times** (with brief backoff), then disqualify for this session.
   * On disqualification, immediately switch any unfinished task to another working model in the current tier (check file/diff state first if partial edits occurred).
5. **Integration & Review**: Verify worker outputs (diffs, run/test results). Re-delegate fixes to the responsible worker when issues arise (stepping up reasoning effort per Section 4), then concisely report the models/levels used and final outcome.

## 6. Tier Escalation (Lazy Loading — Auto-Failover Without Pausing)

* **If at least 1 Tier 1 free-tagged model remains usable and completes the tasks, finish here and NEVER read any fallback files.**
* **At startup OR mid-run**, if zero Tier 1 models remain usable, **do not pause to ask the user**—immediately read `fallback-tier2-standard.md` in this skill directory and re-delegate any unfinished tasks.
