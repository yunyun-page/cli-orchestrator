# t3-cli-orchestrator

> Orchestrator-only Agent Skill for **T3 Code** — parallel CLI worker delegation, full-access execution, auto-scaled reasoning effort, and 3-tier lazy fallback.

<details open>
<summary><b>🇺🇸 English</b></summary>

## Overview

`t3-cli-orchestrator` turns your main agent in **T3 Code** into a strict orchestrator that never writes implementation code directly. Instead, it discovers connected CLI providers/models via `orchestrator_capabilities` and delegates coding, refactoring, tests, and bug fixes in parallel via `delegate_task` (`mode: "async"`).

> Using Antigravity, Claude Code, Codex, or another coding tool **outside T3 Code**? Use [headless-cli-orchestrator](https://github.com/yunyun-page/headless-cli-orchestrator) instead.

## Key Features

- **Strict Role Separation**: Orchestrator handles analysis, task partitioning, parallel dispatch, integration, and review only — never edits implementation code directly.
- **Full-Access Delegation**: Passes `runtimeMode: "full-access"` (falling back to `"inherit"` if the host ceiling is narrower) so worker subagents do not stall on interactive approval prompts.
- **Automatic Reasoning Effort Scaling**: Inspects each model's supported reasoning/thinking options via `orchestrator_capabilities` and dynamically maps subtask complexity (`low` / `medium` / `high`), automatically stepping up by one tier on retry/verification failure, while safely omitting unsupported options.
- **Parallel Execution & File Isolation**: Runs independent tasks concurrently across non-overlapping files with immediate failover on quota/rate-limit/auth failures and bounded retries on transient errors.
- **3-Tier Lazy Fallback**:
  1. `SKILL.md` — Free-tagged models (`:free`, `-free`, `$0`, etc.) among the 5 designated models
  2. `fallback-tier2-standard.md` — Standard/untagged IDs for the same 5 designated models
  3. `fallback-tier3-pareto.md` — Pareto-frontier ranking (Intelligence Index vs. Cost per Task) → any remaining working non-excluded model

## Installation

Clone into the shared Agent Skills directory (`~/.agents/skills/`):

```bash
git clone https://github.com/yunyun-page/t3-cli-orchestrator.git ~/.agents/skills/t3-cli-orchestrator
```

Invoke in T3 Code with `/t3-cli-orchestrator`, `$t3-cli-orchestrator`, or natural prompts such as *"delegate to CLI workers in parallel"*.

## Files

- `SKILL.md` — Tier 1 rules, exclusions, full-access & auto-scaled reasoning effort policy, parallel failover rules
- `fallback-tier2-standard.md` — Tier 2 fallback (standard/untagged designated models)
- `fallback-tier3-pareto.md` — Tier 3 fallback (Pareto frontier → catch-all working model)

</details>

<details>
<summary><b>🇰🇷 한국어</b></summary>

## 개요

`t3-cli-orchestrator`는 **T3 Code** 환경에서 메인 에이전트가 코드를 직접 작성하지 않고 오케스트레이터 역할만 수행하도록 강제하는 Agent Skill입니다. `orchestrator_capabilities`로 연결된 CLI 프로바이더와 모델을 조회한 뒤, `delegate_task` (`mode: "async"`)로 구현·리팩토링·테스트·버그 수정을 병렬 위임합니다.

> T3 Code 밖(Antigravity, Claude Code, Codex 단독 등)에서 사용하려면 [headless-cli-orchestrator](https://github.com/yunyun-page/headless-cli-orchestrator)를 사용하세요.

## 핵심 특징

- **엄격한 역할 분리**: 오케스트레이터는 분석·작업 분할·병렬 위임·통합·검수만 수행하며, 사소한 수정이라도 구현 코드를 직접 편집하지 않습니다.
- **풀 권한 위임 (`full-access`)**: `delegate_task`에 `runtimeMode: "full-access"`를 전달(부모 권한 범위가 더 좁으면 `"inherit"`로 안전 폴백)해 워커가 승인 대기로 멈추지 않도록 합니다.
- **작업 난이도별 추론 강도 자동 조절**: `orchestrator_capabilities`에서 모델별 지원 옵션을 확인해 하위 태스크 난이도에 따라 `low` / `medium` / `high`를 자동 매핑하며, 검증 실패 후 재위임 시 추론 강도를 한 단계 상향합니다(미지원 모델은 옵션 자동 생략).
- **병렬 실행 & 파일 격리**: 독립 작업을 파일 충돌 없이 병렬 분배하고, `429`/쿼터 소진/인증 오류는 즉시 제외, 일시적 오류는 최대 3회 재시도 후 자동 페일오버합니다.
- **3-Tier Lazy Fallback**:
  1. `SKILL.md` — 지정 5개 모델의 무료 태그(`:free`, `-free`, `$0` 등) 우선
  2. `fallback-tier2-standard.md` — 지정 5개 모델의 표준/무태그 ID 자동 전환
  3. `fallback-tier3-pareto.md` — Pareto Frontier(가성비 상위) → 잔여 가용 모델 연쇄 전환

## 설치

공용 Agent Skills 경로(`~/.agents/skills/`)에 클론합니다:

```bash
git clone https://github.com/yunyun-page/t3-cli-orchestrator.git ~/.agents/skills/t3-cli-orchestrator
```

T3 Code에서 `/t3-cli-orchestrator`, `$t3-cli-orchestrator` 또는 *"CLI 워커로 병렬 구현해"* 같은 자연어 요청으로 호출할 수 있습니다.

## 파일 구성

- `SKILL.md` — Tier 1 규칙, 제외 목록, 풀 권한 및 추론 강도 자동 조절 정책, 병렬 페일오버 규칙
- `fallback-tier2-standard.md` — Tier 2 폴백 (지정 5개 모델 표준 ID)
- `fallback-tier3-pareto.md` — Tier 3 폴백 (Pareto Frontier → 잔여 가용 모델)

</details>
