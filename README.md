# cli-orchestrator

> Universal orchestrator-only Agent Skill for **T3 Code**, **MCP/ACP hosts**, and **headless shell coding tools** (Antigravity, Claude Code, Codex, Cursor, Zed) — parallel CLI worker delegation, full-access execution, auto-scaled reasoning effort, and automatic model fallback.

<details open>
<summary><b>🇺🇸 English</b></summary>

## What It Does

- **One Skill, Auto Transport**: Automatically selects the best transport available in your host—**T3 Code** (`orchestrator_capabilities` / `delegate_task`, MCP & ACP compatible) → **MCP / Direct ACP** (`references/mcp-acp.md`) → **Headless Local Shell CLIs** (`references/headless.md`)—loading only the transport reference you actually need.
- **Orchestrator-Only**: Analyzes, partitions, delegates, supervises, and verifies — never edits implementation code directly.
- **Full-Access, Auto Reasoning & Provider Spread**: Enables non-interactive full-access modes, scales `low` / `medium` / `high` reasoning per task (steps up on retry, skips if unsupported), spreads 1 worker per distinct provider first (at most 5 concurrent), and applies dirty-safe recovery and max 3 fix rounds.
- **Unresponsive Worker Handling**: **Path A (T3 async)** — before ending the turn, dispatch all parallel async delegates, then perform one 30–45s batch startup check (`startedAt`/initial activity); if `startedAt` is null or there is no initial activity, immediately `task_cancel` and switch models. After startup is confirmed, wait for completion notifications without repeated polling; on a reported mid-run hang, manually `task_cancel`. **Path B/C (live monitoring)** — apply a 60s startup cutoff and 2–3 min mid-run idle cutoff only when live output/process state is available.
- **Unified Model Selection & Fallback**: Single `SKILL.md` across all enabled non-excluded providers — globally ranks free-tagged IDs first (preference, not a filter) and randomizes/rotates equally ranked providers: 5 designated models → any remaining responsive model.

## For AI Agents (URL-Based Setup)

If a user gives you this repo URL to install:

1. **Install**: Clone into `~/.agents/skills/cli-orchestrator`.
2. **Auto-Link Existing Tools**: Check which local skill dirs exist (`~/.claude/skills`, `~/.gemini/config/skills`, `~/.vibe/skills`) and create symlinks (or PowerShell Junctions on Windows) only for tools installed on the machine.
3. **Concise Handoff**: Reply with a 2–3 line usage summary; explain internals only if the user asks.
4. **Optional Personalization (Consent Required)**: Ask the user's explicit consent before inspecting their environment or editing `SKILL.md`:
   - Offer to check available transports/CLIs/models (`orchestrator_capabilities`, MCP/ACP adapters, or `opencode`/`kilo`/`vibe`) and, **only if the user consents**, review their recent conversation context/preferences.
   - **Propose** tailored updates to `SKILL.md` (model pool, exclusions, defaults) and apply changes **only after user approval**.

## Manual Install

```bash
git clone https://github.com/yunyun-page/cli-orchestrator.git ~/.agents/skills/cli-orchestrator
```

`~/.agents/skills/` is auto-detected by Antigravity App/CLI and Codex. For Antigravity IDE (`~/.gemini/config/skills`), Claude Code (`~/.claude/skills`), or Vibe (`~/.vibe/skills`), symlink/junction this folder into those paths.

</details>

<details>
<summary><b>🇰🇷 한국어</b></summary>

## 핵심 요약

- **단일 스킬 · 전송 계층 자동 감지**: 실행 환경에 따라 **T3 Code**(`orchestrator_capabilities`/`delegate_task`, MCP·ACP 호환) → **MCP / 직접 ACP**(`references/mcp-acp.md`) → **헤드리스 로컬 셸 CLI**(`references/headless.md`) 순으로 자동 선택하며, 필요한 경로 레퍼런스만 조건부 로드합니다.
- **오케스트레이터 전용**: 분석·분할·위임·감시·검수만 수행하며, 구현 코드를 직접 편집하지 않습니다.
- **풀 권한 · 추론 자동 조절 · 프로바이더 분산**: 비대화형 풀 권한 실행, 난이도별 `low`/`medium`/`high` 추론 강도 자동 매핑(재위임 시 상향, 미지원 시 생략), 서로 다른 프로바이더 1:1 우선 분산(최대 5개 동시), 기존 미커밋 보호·수정 루프 최대 3회 가드레일을 적용합니다.
- **무응답 처리**: **Path A (T3 async)** — 턴 종료 전 모든 병렬 async 위임을 먼저 디스패치한 후 30–45초 1회 배치 시작 확인(`startedAt`/초기 활동); `startedAt=null`이거나 초기 활동이 없으면 즉시 `task_cancel` 및 모델 교체. 시작 확인 후에는 반복 폴링 없이 완료 알림을 기다리고, 실행 중 멈춤 보고 시 수동 `task_cancel`. **Path B/C (live monitoring)** — 라이브 출력·프로세스 상태가 있을 때만 60초 시작 컷 및 2–3분 실행 중 idle 컷 적용.
- **통합 모델 선택 & 자동 폴백**: 단일 `SKILL.md`에서 모든 비제외 활성 프로바이더 대상 — 무료 태그 우선 정렬(필터 아님) 및 동급 프로바이더 랜덤/순환 배정을 전역 적용해 **지정 5개 모델 → 잔여 가용 모델** 순으로 자동 전환합니다.

## AI 에이전트용 설치 안내 (링크 전달 시)

사용자가 이 저장소 링크를 주며 설치를 요청하면 아래 순서로 진행하세요:

1. **설치**: `~/.agents/skills/cli-orchestrator` 경로에 클론합니다.
2. **설치된 툴 자동 링크**: 로컬에 존재하는 툴 스킬 디렉토리(`~/.claude/skills`, `~/.gemini/config/skills`, `~/.vibe/skills`)만 감지해 심볼릭 링크(Windows는 PowerShell Junction)를 연결합니다.
3. **간결한 안내**: 핵심 사용법만 2~3줄로 요약해 안내하고, 상세 설명은 사용자가 물을 때만 제공합니다.
4. **선택적 맞춤화 (사전 동의 필수)**: 환경 조회나 `SKILL.md` 수정 전에 반드시 사용자 동의를 먼저 구하세요:
   - 가용 전송 계층·CLI·모델 확인 및 **사용자가 동의한 경우에 한해** 최근 대화 세션 맥락·선호도를 참고해 맞춤 설정할지 묻습니다.
   - 모델 풀·제외 규칙 등의 수정안을 **먼저 제안하고, 승인받은 뒤에만** `SKILL.md`에 반영합니다.

## 수동 설치

```bash
git clone https://github.com/yunyun-page/cli-orchestrator.git ~/.agents/skills/cli-orchestrator
```

`~/.agents/skills/`는 Antigravity App/CLI와 Codex에서 바로 인식됩니다. Antigravity IDE(`~/.gemini/config/skills`), Claude Code(`~/.claude/skills`), Vibe(`~/.vibe/skills`)는 해당 경로에 심볼릭 링크(또는 Junction)로 연결하세요.

</details>
