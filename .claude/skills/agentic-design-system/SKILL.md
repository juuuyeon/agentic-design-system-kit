---
name: agentic-design-system
description: 멀티 디스플레이(web·app·반응형 모바일·watch) 디자인 시스템을 AI가 읽는 단일 기준(CLAUDE.md 하네스 + tokens.json + 컴포넌트 라이브러리)으로 운영해 아이디어→MVP를 자동화하는 스킬. 아이디어→PRD→Figma→Claude Code→API 연결→D3·Three.js→MVP 배포 7단계를 10-역할 에이전트 파이프라인(PRD·Audit·System·Harness·Build·API·Viz·Handoff·QA·Deploy)으로 실행하며, 판단은 사람·실행은 AI, 모든 변경 전 승인. Triggers — 디자인 시스템, 신규 화면/컴포넌트 생성, 토큰 변경 영향 범위, Figma MCP→코드, API 연결·데이터 시각화·배포, 디자인 핸드오프·QA·정합성 검증, DS 마이그레이션, 멀티 디스플레이 UI, CLAUDE.md 디자인 하네스, 아이디어→MVP 빌드.
---

# 에이전틱 디자인 시스템 워크플로우

프로젝트의 멀티 디스플레이 디자인 시스템을 **AI가 읽고 생성하는 단일 기준**으로 운영해 핸드오프·관리 자동화를 수행하는 스킬. 에이전틱 디자인 시스템 방법론을 프로젝트 맥락으로 옮겨 **에이전트 파이프라인**으로 정리했다.

> **자매 스킬**: `component-improve` = *기존* 컴포넌트를 코드→Figma **정합·유지**(운영). 이 스킬 = 아이디어→MVP **신규 빌드**. 겹치는 Handoff·QA·정합 감시는 같은 에이전트를 공유한다.

## 언제 쓰나
- 디자인 시스템 기준으로 **새 화면/컴포넌트를 생성·수정**할 때
- 토큰을 바꾸고 **영향 범위**를 파악하거나 멀티 디스플레이 화면을 일괄 갱신할 때
- Figma 시안을 코드로 **핸드오프**하거나 스펙 문서를 자동 생성할 때
- 디자인 **정합성/접근성 QA**를 돌릴 때
- Storybook/Figma 라이브러리를 **단일 토큰 소스**로 정리할 때

## 🔒 절대 규칙 (안전장치)
1. **승인 게이트** — 모든 mutating 단계·에이전트 스폰 전 계획을 보여주고 승인받는다.
2. **System First** — 툴이 아니라 설계 구조를 먼저 세운다. 아래 세 파일이 항상 살아있어야 한다:
   - `tokens.json` — 단일 토큰 소스(디스플레이별 계층 포함)
   - `CLAUDE.md` — 디자인 하네스(판단 규칙). `references/CLAUDE.md` 템플릿 참조.
   - 컴포넌트 라이브러리 — Storybook + Figma 라이브러리(Figma MCP 상호 참조)
3. **판단=사람·실행=AI** — 무엇을 만들지/채택할지는 사람. AI는 명세·구현·검증.
4. **자가검증 통과 후 완료** — 토큰 하드코딩 0건 · 컴포넌트 Variant 매핑 100%.
5. **작업 전 `CLAUDE.md`를 먼저 읽는다.**

## 워크플로우 (아이디어 → MVP)
```
아이디어 → PRD → Figma(시안·시스템) → Claude Code(컴포넌트·프론트)
        → API 연결 → 데이터 시각화 → MVP 배포(Next.js/Vercel)
```

## 에이전트 팀 실행 절차 (아이디어→MVP 10-역할 파이프라인)

"아이디어에서 MVP까지 하나의 연속 워크플로우로 완성"(아이디어→PRD→Figma→Claude Code→API 연결→D3·Three.js→MVP 배포) 7단계를 팀원에 매핑. 각 역할은 순차 호출로 시작하고, 반복성 높은 것부터 자동화로 승격한다. **★=전용 에이전트 파일(`.claude/agents/`) 보유** → Task/에이전트로 호출.

| # | 역할 | 7단계 | 할 일 | 전용 에이전트 |
|---|---|---|---|---|
| **1** | **PRD/기획** | 2 PRD | 아이디어를 AI가 오해 않는 PRD로(상태·엣지케이스·수용기준·비범위·디스플레이별). 판단은 사람 | ★ `prd-writer` |
| **2** | **현황 파악 / Audit** | (3 이전) | web·desktop·mobile 현행 스펙 추출 → 통합 매트릭스 + **불일치 자동검출** | ★ `platform-spec-auditor` |
| **3** | **System** | 3 Figma | 색상/간격/radius/타이포를 `tokens.json` 하나로 통합. 디스플레이별 토큰 계층. 컴포넌트 Variant 코드화 | — (오케스트레이터) |
| **4** | **Harness** | 3 Figma | 허용 컴포넌트·금지 패턴·토큰·디스플레이별 규칙을 `CLAUDE.md`에 반영·강화(반복 평가 루프) | — |
| **5** | **Build** | 4 Claude Code | `CLAUDE.md` 읽고 **기존 컴포넌트 재사용 우선** Next.js 코드 생성. 토큰만 사용. 토큰 1개 변경 시 멀티 디스플레이 일괄 갱신 | — |
| **6** | **API 연결** | 5 API | 빌드된 UI를 실제 프로젝트 API에 배선(fetch/mutation·로딩/에러/빈). 계약 없으면 목업+질문 리포트 | ★ `api-integrator` |
| **7** | **데이터 시각화** | 6 D3·Three.js | D3/Three.js 시각화·인터랙션 생성(DS 토큰·색 규약·a11y·모션 준수) | ★ `dataviz-builder` |
| **8** | **Handoff** | 7 배포 前 | Props 테이블·사용 가이드·Storybook 스토리 자동 생성 + Figma 대조 + **GitHub 티켓·지정 패널 공지**(승인 후) | ★ `handoff-agent` |
| **9** | **QA / 정합** | 7 배포 前 | 토큰 하드코딩·컴포넌트 누락·접근성 자동 탐지 + 코드 변경 시 **Figma 갱신 필요분 상시 감시** | ★ `figma-parity-guardian` |
| **10** | **Deploy** | 7 MVP 배포 | QA 통과·승인 후 Next.js MVP를 프리뷰 배포(Vercel 등)·URL 반환 | ★ `deploy-agent` |

### 상시(cross-cutting) 에이전트 — 파이프라인 밖에서 필요 시 호출
- ★ **`ds-benchmark-researcher`** — 외부 DS(당근·원티드·Apple 등) 벤치마킹 → 개선점·인사이트(채택은 사람).
- ★ **`migration-agent`** — 레거시 스캔 → 하드코딩→토큰·비-DS 마크업→DS 컴포넌트 전환(안전분 자동·모호분 리포트). **DS 마이그레이션 케이스** 담당.
- ★ **`decision-logger`** — 설계 결정을 "무엇을·왜·대안·영향·결정자·날짜"로 자산화.

### 커버하는 3대 케이스
- **CASE 01 신규 페이지 퍼블리싱**(CLAUDE.md 규칙 코드생성) → 역할 1·3·4·5
- **CASE 02 DS 마이그레이션·레거시 자동전환** → `migration-agent` + `platform-spec-auditor`
- **CASE 03 컴포넌트 문서 자동생성**(Props·사용가이드) → `handoff-agent`(+ `component-improve` Phase 8)

## 목표 상태 (한 문장 실행)
> "우리 디자인 시스템 기준으로 에러 화면 만들어줘" → `CLAUDE.md` 로드 → 필요한 컴포넌트(Textarea/Button 등) 사용 → 레이아웃 토큰 적용 → 정합성 자동 유지 → 검증(하드코딩 0, Variant 매핑 100%) → 핸드오프 문서·티켓 동반.

## 참고 파일
- `references/CLAUDE.md` — 프로젝트 루트에 둘 수 있는 디자인 하네스 템플릿. 컴포넌트명·Variant·토큰명을 프로젝트 실제 라이브러리에 맞게 채운다.
- `references/workflow.md` — 커리큘럼·워크플로우 팀 온보딩 문서.

## 준비물
Figma(Dev Mode + MCP) · Claude/Claude Code · Storybook(보유) · Next.js · (선택) Vercel. 피그마 기초 사용 경험 필요, 코딩 지식 불필요(Git = "디자인 버전 관리").
