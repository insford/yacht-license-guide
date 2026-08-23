@../AGENTS.md
@AGENTS.md

---

## 🔀 Claude Code ↔ antigravity-cli 동시 작업 브리지

이 프로젝트(`yacht-license-guide`)는 **antigravity-cli**(Gemini 기반, `GEMINI.md`/`AGENTS.md`/`invoke_subagent` 체계)와 **Claude Code** 두 CLI로 병행 작업됩니다. 위 두 줄의 `@import`가 두 도구가 공유하는 단일 원본(Single Source of Truth)을 이 파일에 그대로 불러옵니다.

> ⚠️ **내용을 이 파일에 복사/재작성하지 마세요.** 4대 에픽 콘텐츠 구조, `index.html` 개발 지침(탭 구조, 예산 시뮬레이터, 기상 Go/No-Go 판정기), 콘텐츠 작성 원칙 등 모든 실질 규칙은 [AGENTS.md](./AGENTS.md)에만 존재합니다. 수정이 필요하면 원본 문서를 고치세요 — 그래야 antigravity-cli 세션도 동일한 내용을 즉시 참조합니다.

### ⚠️ 동시 작업 시 상태 충돌 방지
* `00_작업_백로그.md`는 두 도구가 공유하는 진척도 상태 파일입니다. 작업 시작 전 `git status` / `git log -3`으로 다른 세션(특히 antigravity-cli)의 미완료·미커밋 변경사항이 있는지 먼저 확인합니다.
* `Epic_0X_*/*.md`(리서치 원본)와 `index.html`(프레젠테이션)은 수동 동기화 관계입니다 — 한쪽만 고치고 다른 쪽을 잊지 않도록 [AGENTS.md §5](./AGENTS.md#5-content-authoring-guidelines)의 흐름을 따릅니다.
* Git 커밋/푸시는 [루트 AGENTS.md §5](../AGENTS.md#5-서브-프로젝트-작업-및-git-동기화-운영-원칙)와 동일하게 **사용자가 명시적으로 요청할 때만** 수행합니다.

### 🧩 서브에이전트(Sub-Agent) 매핑
이 프로젝트는 별도의 페르소나 팀이나 전용 `.claude/agents/*.md`를 두지 않는 단순 구조입니다. 다수의 Epic 문서를 동시에 리서치/갱신해야 하는 대량 작업이 필요하면 `Agent` 도구의 `general-purpose` 타입을 병렬 호출하십시오.
