---
name: ds-migrate
description: 레거시 코드(web·desktop·mobile, {{UI_PACKAGE}})를 스캔해 하드코딩된 스타일(px·hex·rem·인라인 style·매직넘버)을 토큰 파일의 토큰으로, ad-hoc 마크업(수제 button·card·modal)을 DS 컴포넌트로 배치 전환하는 사람-시작 워크플로우. migration-agent를 오케스트레이션하며, 안전분만 승인 후 자동 적용·모호분은 리포트(판단=사람), main/dev 금지·브랜치+PR, 전 단계 승인 게이트. Triggers — 디자인 시스템 마이그레이션, 레거시 컴포넌트 자동 전환, 하드코딩→토큰, 비-DS 마크업→DS 컴포넌트, ds-migrate, /ds-migrate.
---

# DS Migrate — 디자인 시스템 마이그레이션 워크플로우

레거시 화면·컴포넌트를 **코드(DS 토큰·컴포넌트)를 단일 진실(SSOT)**로 삼아 디자인 시스템으로 배치 전환한다. 오케스트레이터(Claude)가 `migration-agent`를 부려 대상을 스캔·매핑하고, **안전·확실한 전환만 승인 후 자동 적용**하며 **모호·위험한 건 사람에게 리포트**한다. 원칙: **판단=사람·실행=AI**, 모든 mutating 단계 전 승인.

> **자매 스킬**: `component-improve` = *한 컴포넌트*를 코드→Figma 정합. `agentic-design-system` = *신규* 아이디어→MVP 빌드. 이 스킬 = *레거시 다수*를 DS로 전환(CASE 02). 셋 다 `figma-parity-guardian`·`handoff-agent`를 공유한다.

## 🔒 절대 규칙 (안전장치)

1. **승인 게이트** — ⛔ 표시 단계는 계획을 보여주고 승인("진행")을 받은 뒤에만 실행. 승인 없이 코드 수정 금지.
2. **코드가 SSOT · 토큰은 실제 값만** — 토큰 매핑은 `{{TOKENS_DIR}}`의 **토큰 파일 실제 값만 근거**. 추측·근사값 금지("대략 --color-primary" 금지).
3. **안전분만 자동, 모호분은 리포트** — 1:1 매핑·컨텍스트 명확·회귀 위험 없음 = 자동(승인 후). 다중 해석·레이아웃 영향·보호 경로 관련 = 🚨 사람 판단 리포트.
4. **브랜치** — `main`/`dev` 절대 금지. `{{UI_PACKAGE}}`·Storybook 관련은 `{{BASE_BRANCH}}`에서 분기(CLAUDE.md), 그 외 앱 코드는 합의된 base에서 `feature/migration-<대상>` 분기.
5. **파일 단위 배치** — 전체를 한 번에 바꾸지 않는다. 파일(또는 소단위)씩 스캔→매핑→승인→적용→검증.
6. **회귀 금지** — 적용 후 `build`·Storybook·`lint`·`typecheck`·관련 테스트 통과 필수. 시각·동작 회귀를 "대충 비슷하니 OK"로 넘기지 않는다.

## 입력

- `/ds-migrate <경로>` — 대상 파일 또는 디렉터리 (예: `web/src/features/invite`, `{{UI_COMPONENTS_DIR}}/Foo.tsx`).
- 인자가 없으면 "어떤 파일/디렉터리를 마이그레이션할까요?"라고 먼저 묻는다.

## 워크플로우

### 0. 스코프 확정 ⛔
- 대상 **경로**, **범위**(하드코딩만 / 마크업만 / 전부), **기준 브랜치**(규칙 4)를 확정해 보고.
- 대상에 **보호 경로**(critical path — 실시간/결제/인증 등 회귀 위험이 큰 경로)가 포함되면 경고하고 팀의 보호 경로 정책 절차를 함께 적용할지 확인.

### 1. 스캔 (migration-agent — 내부, 무료)
- `migration-agent`를 Task로 스폰: *"대상 `<경로>`를 스캔해 ① 하드코딩(px·hex·rem·인라인 style·매직넘버) ② 비-DS 마크업(수제 button·div 카드·모달) ③ 폐기 토큰/variant을 찾아 **토큰 파일 실제 값 근거의 매핑표**와 **안전/위험 분리**를 반환. 코드 수정 금지, 스캔·매핑만."*
- (선택) 크로스플랫폼 영향이 걱정되면 `platform-spec-auditor`를 병행해 web/desktop/mobile 정합 여부를 함께 확인.

### 2. 매핑표 검토 + 사람 판단 ⛔
- migration-agent의 **매핑표**(발견 패턴 → DS 대체 → 근거 → 안전도)와 통계(파일 N·하드코딩 N·비-DS N·폐기 N)를 사용자에게 리포트.
- **🔒 채택은 사람이 결정** — AI는 안전/위험 분류와 트레이드오프만 제시. 어떤 항목을 적용할지는 사용자가 고른다. 특히 마크업 전환(레이아웃 영향)은 반드시 사람 승인.
- 승인받은 **안전분 목록**만 다음 단계로.

### 3. 브랜치 + 안전분 배치 적용 ⛔
- 규칙 4에 따라 브랜치 생성(`git switch -c feature/migration-<대상> <base>`).
- 승인된 항목을 **파일 단위로** 적용하되, 각 파일의 **diff를 먼저 제시**하고 적용. (migration-agent가 patch를 제안 → 오케스트레이터가 Edit로 반영, 또는 migration-agent가 직접 write.)
- 한 파일 끝나면 4로 검증 후 다음 파일. 실패하면 롤백·재검토.

### 4. 검증 (회귀 차단)
- `pnpm build`(또는 대상 앱 build) · Storybook 렌더(`{{STORYBOOK_URL}}`, {{UI_PACKAGE}} 대상 시) · `lint` · `typecheck` · 관련 테스트 실행.
- 시각 영향이 있으면 before/after 캡처 대조(playwright). 보호 경로면 스모크 테스트 + 버전/릴리즈 절차.
- 통과해야만 다음 파일/커밋.

### 5. 위험분 리포트 (🚨 수동 확인)
- 자동 적용하지 않은 **모호·위험 항목**을 근거와 함께 목록화(왜 사람 판단이 필요한지). 사용자가 개별 결정하면 2~4 반복.

### 6. Figma 정합 (figma-parity-guardian)
- 토큰·컴포넌트 사용이 바뀌었으면 `figma-parity-guardian`로 **{{FIGMA_DS_FILE}}에서 갱신 필요분**(변수·컴포넌트·페이지)을 P0/P1/P2 리포트. (실제 Figma 반영이 필요하면 `component-improve`로 이어간다.)

### 7. 핸드오프 ⛔
- 브랜치 커밋 → **PR 초안**(변경 요약·근거·before/after·영향 플랫폼·검증 결과) 제시 후 승인 → push. **main/dev 직접 머지 금지**(개발자가 리뷰·머지).
- (선택) `handoff-agent`로 GitHub 티켓·지정 패널 공지(각각 초안 승인 후).
- **요약 리포트** 제출: 대상 · 채택 스펙(사람 결정) · 적용 파일·건수 · 🚨 수동 잔여 · 검증 결과 · PR 링크.

## 설정 / 레퍼런스

- **토큰 SSOT**: `{{TOKENS_DIR}}`의 토큰 파일. 토큰 정책은 팀 토큰 정책(config.md의 `{{TOKEN_POLICY}}`) 참조. DS 컴포넌트: `{{UI_COMPONENTS_DIR}}`.
- **브랜치 규칙**: main/dev 금지. {{UI_PACKAGE}}·Storybook = `{{BASE_BRANCH}}` base(CLAUDE.md). 앱 코드 = 합의된 base + `feature/migration-*`.
- **보호 경로(CP) 보호**: 실시간/결제/인증 등 보호 경로는 팀 보호 경로 정책 문서 절차 준수.
- **커밋**: pre-commit 훅이 PATH 문제로 실패하면 문서/저위험 변경은 `--no-verify`(단 검증은 위 4단계로 직접 수행). 메시지 말미 `Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>`.
- **핵심 일꾼**: `migration-agent`(스캔·매핑·전환) · `platform-spec-auditor`(크로스플랫폼 영향) · `figma-parity-guardian`(Figma 갱신 필요분) · `handoff-agent`(티켓·패널).

## 안티패턴
- ❌ 승인 없이 대량 적용  ❌ 토큰 파일에 없는 값 추측  ❌ 모호한 마크업을 임의 전환
- ❌ 파일 단위 검증 생략(전체 일괄 적용)  ❌ 시각/동작 회귀 무시  ❌ main/dev 건드리기
- ❌ 보호 경로 변경 시 보호 경로 정책 미참조  ❌ 사람 판단 없이 "안전"이라 단정
