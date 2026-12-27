# t3-cli-orchestrator

> Orchestrator-only Agent Skill for **T3 Code** (native MCP & **ACP-compatible**) — parallel CLI delegation, full-access execution, auto-scaled reasoning effort, and 3-tier lazy fallback.  
> Same workflow, different transport: [mcp-acp-cli-orchestrator](https://github.com/yunyun-page/mcp-acp-cli-orchestrator) (Standard MCP/ACP) · [headless-cli-orchestrator](https://github.com/yunyun-page/headless-cli-orchestrator) (Headless Shell)

<details open>
<summary><b>🇺🇸 English</b></summary>

## What It Does

- **Orchestrator-Only (MCP & ACP Compatible)**: Analyzes, splits, delegates, and reviews via T3 Code's `orchestrator_capabilities` / `delegate_task` (works with ACP-connected CLIs and `T3_ACP_MCP_CALL` / `acp-mcp-call` fallback) — never writes implementation code directly.
- **Full-Access & Auto Reasoning**: Passes `runtimeMode: "full-access"` (falls back to `"inherit"`) and dynamically scales `low` / `medium` / `high` reasoning via `target.options` (steps up on retry, skips if unsupported).
- **3-Tier Lazy Fallback**: Tier 1 free-tagged 5 models (`SKILL.md`) → Tier 2 standard IDs (`fallback-tier2-standard.md`) → Tier 3 Pareto frontier / any working model (`fallback-tier3-pareto.md`).
- **Invoke**: `/t3-cli-orchestrator`, `$t3-cli-orchestrator`, or *"delegate to CLI workers in parallel"*.

## For AI Agents (URL-Based Setup)

If a user gives you this repo URL to install:

1. **Install**: Clone into `~/.agents/skills/t3-cli-orchestrator`.
2. **Concise Handoff**: Reply with a 2–3 line usage summary; explain internals only if the user asks.
3. **Optional Personalization (Consent Required)**: Ask the user's explicit consent before inspecting their environment or editing `SKILL.md`:
   - Offer to check connected CLIs/models (`orchestrator_capabilities`) and, **only if the user consents**, review their recent conversation context/preferences.
   - **Propose** tailored updates to `SKILL.md` (model pool, exclusions, defaults) and apply changes **only after user approval**.

## Manual Install

```bash
git clone https://github.com/yunyun-page/t3-cli-orchestrator.git ~/.agents/skills/t3-cli-orchestrator
```

</details>

<details>
<summary><b>🇰🇷 한국어</b></summary>

## 핵심 요약

- **오케스트레이터 전용 (MCP & ACP 호환)**: T3 Code의 `orchestrator_capabilities` / `delegate_task`로 분석·분할·위임·검수만 수행하며(ACP 연결 CLI 및 `T3_ACP_MCP_CALL` / `acp-mcp-call` 폴백 호환), 구현 코드는 직접 작성하지 않습니다.
- **동일 작동 · 통신 방식만 분리**: [mcp-acp-cli-orchestrator](https://github.com/yunyun-page/mcp-acp-cli-orchestrator)(표준 MCP/ACP) 및 [headless-cli-orchestrator](https://github.com/yunyun-page/headless-cli-orchestrator)(헤드리스 셸)와 작동 방식·규칙은 동일하며 통신 계층만 다릅니다.
- **풀 권한 & 추론 강도 자동 조절**: `runtimeMode: "full-access"`(상한 초과 시 `"inherit"`)와 작업 난이도별 `low` / `medium` / `high` 자동 매핑(실패 재위임 시 상향, 미지원 모델은 생략)을 적용합니다.
- **3-Tier Lazy Fallback**: Tier 1 지정 5개 무료 모델(`SKILL.md`) → Tier 2 표준 ID(`fallback-tier2-standard.md`) → Tier 3 Pareto Frontier / 잔여 가용 모델(`fallback-tier3-pareto.md`).
- **호출**: `/t3-cli-orchestrator`, `$t3-cli-orchestrator`, 또는 *"CLI 워커로 병렬 구현해"*.

## AI 에이전트용 설치 안내 (링크 전달 시)

사용자가 이 저장소 링크를 주며 설치를 요청하면 아래 순서로 진행하세요:

1. **설치**: `~/.agents/skills/t3-cli-orchestrator` 경로에 클론합니다.
2. **간결한 안내**: 핵심 사용법만 2~3줄로 요약해 안내하고, 상세 설명은 사용자가 물을 때만 제공합니다.
3. **선택적 맞춤화 (사전 동의 필수)**: 환경 조회나 `SKILL.md` 수정 전에 반드시 사용자 동의를 먼저 구하세요:
   - 연결된 CLI·모델(`orchestrator_capabilities`) 확인 및 **사용자가 동의한 경우에 한해** 최근 대화 세션 맥락·선호도를 참고해 맞춤 설정할지 묻습니다.
   - 모델 풀·제외 규칙 등의 수정안을 **먼저 제안하고, 승인받은 뒤에만** `SKILL.md`에 반영합니다.

## 수동 설치

```bash
git clone https://github.com/yunyun-page/t3-cli-orchestrator.git ~/.agents/skills/t3-cli-orchestrator
```

</details>
