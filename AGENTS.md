# AGENTS.md - Developer & AI Agent Guidelines for `yacht-license-guide`

Welcome to the `yacht-license-guide` repository. This document is the operational guide for AI coding assistants and developers working on this project: a Korean yacht (power boat / sailing) license acquisition guide and family charter planning portal.

This file is the **Single Source of Truth (SSOT)** for this project, used by both **antigravity-cli** (reads this file directly as its context) and **Claude Code** (loaded via [`CLAUDE.md`](./CLAUDE.md)'s `@import`). It inherits the workspace-wide common rules (PII protection, external link validation, dark-theme default, git commit/push policy) defined in the root [`../AGENTS.md`](../AGENTS.md) — read that first. Project-specific rules below take precedence when they conflict.

---

## 1. Project Overview & Objectives

* **Project Name**: `yacht-license-guide` (요트 조종면허 & 가족 세일링 마스터 포털)
* **Live URL**: `https://insford.github.io/yacht-license-guide/`
* **Core Purpose**:
  * A single-file interactive web portal guiding a 수원 광교 resident through acquiring a Korean power/sail yacht license (동력수상레저기구 조종면허) via the fastest, lowest-risk path (40-hour exemption course over the exam route), then executing a safe, comfortable family charter (grandparents + twin 5-year-olds + friends).
  * Combines authoritative research (institutions, costs, procedures) with two interactive tools: a budget simulator and a weather Go/No-Go safety evaluator.

---

## 2. System Architecture & Tech Stack

```mermaid
flowchart TD
    subgraph Content["Markdown Source Docs (4 Epics)"]
        E1["Epic_01_Research/\n취득 경로·기관·예산 리서치"]
        E2["Epic_02_License/\n행정절차·면허발급·KCA 무선통신사"]
        E3["Epic_03_Practice/\n대여·안전·가족체험 기획·후기"]
        E4["Epic_04_Advanced/\nASA 국제자격·해외차터링·동호회"]
    end

    subgraph Web["index.html (Single-File Vanilla JS SPA)"]
        TABS["8개 GNB 탭\n(overview/license/admin/charter/safety/reviews/advanced/tools)"]
        SIM["예산 시뮬레이터\n(면허+장비+차터 비용 실시간 계산)"]
        WEATHER["기상 Go/No-Go 판정기\n(풍속/파고/특보 기준)"]
        CHECK["LocalStorage 체크리스트"]
    end

    Content -. "내용 반영 (수동 동기화)" .-> Web
    Backlog["00_작업_백로그.md\n에픽/태스크 진척도"] -.-> Content
```

### Technology Stack
* **Frontend**: Pure HTML5 + CSS3 (light-token `:root` with `[data-theme="dark"]` override, per root [dark-theme default policy](../AGENTS.md#4-uiux-디자인-및-테마-기본-표준-지침-다크-테마-기본값)) + Vanilla JavaScript (ES6+). No framework, no build step.
* **Content**: Markdown research documents under `Epic_0X_*/` directories — the authoritative source; `index.html` is a hand-curated presentation layer over them.
* **Deployment**: Static hosting via GitHub Pages, no CI/CD workflow (unlike `my-stock`).

---

## 3. Directory & File Structure

```text
yacht-license-guide/
├── AGENTS.md                          # AI Agent & Developer Guidelines (this file)
├── CLAUDE.md                          # Claude Code entry point (AGENTS.md @import)
├── index.html                         # Single-page interactive portal (tabs, simulator, weather tool)
├── 00_작업_백로그.md                   # Epic/task progress tracker ([x]/[>]/[ ]/[-] status)
├── Epic_01_Research/                  # Route comparison (exam vs 40h exemption course), cost/schedule plan
│   ├── T1.1_요트_조종면허_취득_가이드.md
│   ├── T1.2_지역별_교육기관_및_시험장.md
│   └── T1.3_최종_취득_계획서.md
├── Epic_02_License/                   # License issuance, safety education, KCA radio operator cert
│   └── T2.1_행정절차_및_자격발급_가이드.md
├── Epic_03_Practice/                  # Charter rental, skipper conditions, family safety, trip plan, reviews
│   ├── T3.1_요트_대여_및_코스_가이드.md
│   ├── T3.2_요트_대여_및_스키퍼_조건_분석.md
│   ├── T3.3_가족_요트_안전_가이드.md
│   ├── T3.4_첫_가족_요트_체험_기획서.md
│   └── T3.5_실제_취득_및_체험_후기_사례집.md
├── Epic_04_Advanced/                  # ASA international certification, overseas bareboat charter, clubs
│   └── T4.1_요트_라이프_확장_가이드.md
├── README.md                          # Public repository documentation
└── .gitignore
```

---

## 4. `index.html` Development Guidelines

* **Zero Build Step**: The app runs directly by opening `index.html` in a browser or serving via GitHub Pages. Do not introduce npm/webpack/vite pipelines unless explicitly requested.
* **8-Tab GNB Structure**: `tab-overview`, `tab-license`, `tab-admin`, `tab-charter`, `tab-safety`, `tab-reviews`, `tab-advanced`, `tab-tools` (`data-tab` attribute on `.gnb-btn`, matching `.tab-pane` section `id`). New content sections should slot into the existing tab that matches their Epic, rather than adding new top-level tabs unless the user explicitly asks for a new content category.
* **Theme Tokens**: `:root` defines the light palette (`--bg-main`, `--text-main`, `--primary`, etc.); `[data-theme="dark"]` overrides them. `<html data-theme="dark">` is the FOUC-safe default per workspace policy — do not hardcode colors outside these CSS variables.
* **Interactive Tools** (`tab-tools`): Two independent calculators live in inline `<script>`:
  * **Budget Simulator** (`calculateBudget()`): sums license cost (academy + add-ons + gear) and tour cost (charter + options), splits per-person cost. Keep input IDs (`simAcademy`, `simAddons`, `simCharter`, `simPersons`, `simOptions`, `simGear`) and output IDs (`resultTotal`, `resultLicenseCost`, `resultCharterCost`, `resultPerPerson`) stable — the wiring is ID-based, not data-attribute-based.
  * **Weather Go/No-Go Evaluator** (`evaluateWeather()`): thresholds are ≥20kt wind or ≥1.5m wave or active marine warning → NO-GO; ≥15kt or ≥1.0m → CAUTION; else GO. These thresholds come from Coast Guard operational safety guidance in `Epic_03_Practice/T3.3_가족_요트_안전_가이드.md` — if that source document's numbers change, update both places together.
  * **Checklist** (`.chk` checkboxes): persisted via `localStorage`, keyed by `data-id`. Do not remove `data-id` attributes when editing checklist items.

---

## 5. Content Authoring Guidelines

* **Source of truth for facts**: `Epic_0X_*/*.md` files are the researched, fact-checked source. When updating `index.html` prose (costs, institution names, procedures), cross-check against the matching Epic doc first and update both together — do not let the two drift.
* **New content flow**: New research → add/update the relevant `Epic_0X_*/T*.md` file → mark progress in `00_작업_백로그.md` → reflect the summary into the matching `index.html` tab.
* **External links**: Follow root [AGENTS.md §2](../AGENTS.md#2-외부-링크url-첨부-시-사전-유효성-검증-지침-모든-문서-공통) — verify every official link (해양경찰청, KCA, 교육기관, 차터 업체 등) is live and current before adding it, in both the Epic docs and `index.html`.
* **PII**: Follow root [AGENTS.md §6](../AGENTS.md#6-개인정보pii-및-보안-민감정보-보호-지침-public-repository-보안-표준) — this is a Public repo. Family members stay generalized ("본인(IT 개발자)", "만 5세 쌍둥이 자녀", "양가 부모님"), location stays at 시/군/구 level ("경기도 수원시 광교"), no real names/phone numbers/account numbers.

---

## 6. Git & Deployment

* **Independent repository**: own remote `git@github.com:insford/yacht-license-guide.git`, registered in the root workspace `.gitignore`.
* **Commit/push policy**: Follow root [AGENTS.md §5](../AGENTS.md#5-서브-프로젝트-작업-및-git-동기화-운영-원칙) — never auto-commit/push; only on explicit user request.
* **Relative paths**: All static assets and internal links use relative paths (`./`) for GitHub Pages subpath hosting.
