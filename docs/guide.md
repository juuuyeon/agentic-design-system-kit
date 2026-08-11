# 에이전틱 디자인 시스템 팀 — 사용 가이드

> **사람이 판단하고 AI 에이전트가 실행하는 디자인 시스템 자동화 팀.**
> 아이디어→MVP, 코드↔Figma 정합, 플랫폼 불일치 점검, 핸드오프까지를 에이전트로 자동화한다. (에이전틱 디자인 시스템 방법론을 프로젝트 맥락에 맞게 정리)

> 👀 **왜 이 팀이 필요한지 먼저 보기** — 레포를 클론하면 함께 오는 [`landing.html`](./landing.html)을 **브라우저로 열어보세요** (설득용 랜딩 페이지). 그다음 이 가이드로 "어떻게 쓰는지"가 이어집니다.

## 0. 30초 요약

- **판단은 사람, 실행은 AI.** 무엇을 만들지·채택할지는 사람이 정하고, 에이전트는 명세·구현·검증·정리를 한다.
- **코드(Storybook)가 단일 진실(SSOT).** Figma·다른 플랫폼은 코드를 따라간다.
- **모든 변경 전 승인.** main/기본 브랜치 직접 금지, 브랜치+PR.
- 팀원 = `.claude/` 안의 **파일**. 레포를 클론하면 팀 전체가 같은 에이전트를 공유한다.

## 1. 팀 구성 (한눈에)

### 스킬 3종 — 사람이 직접 부르는 "명령어" (3케이스 = 3버튼)
| 스킬 | 명령어 | 언제 |
|---|---|---|
| **agentic-design-system** | `/agentic-design-system` (또는 자연어 트리거) | 아이디어→MVP *신규* 화면·컴포넌트 빌드 (CASE 01) |
| **ds-migrate** | `/ds-migrate <경로>` | *레거시* 코드를 하드코딩→토큰·비-DS→DS 컴포넌트로 배치 전환 (CASE 02) |
| **component-improve** | `/component-improve <컴포넌트명>` | *기존* 컴포넌트를 코드→Figma로 정합·개선·유지 (문서 자동생성 CASE 03 포함) |

> **스킬 = 사람이 누르는 버튼(플레이북), 에이전트 = 그 버튼이 부리는 일꾼.** 버튼은 "사람이 독립적으로 시작하는 진입점"만 있으면 되므로 적다(3개). 역량은 아래 에이전트(10)에 있다.

### 에이전트 10종 — Claude가 상황에 맞춰 자동 호출 (또는 자연어로 지목)
| 에이전트 | 역할(한 줄) | 입력 → 출력 |
|---|---|---|
| **prd-writer** | 아이디어를 AI가 오해 않는 PRD로 명세 | 아이디어 → PRD(상태·엣지케이스·수용기준·비범위·미해결질문) |
| **platform-spec-auditor** | web·desktop·mobile 현행 스펙 추출 + 불일치 자동검출 | 컴포넌트명 → 통합 매트릭스 + 불일치 리포트 |
| **ds-benchmark-researcher** | 외부 DS(당근·원티드·Apple 등) 대조 → 개선점 | 컴포넌트/토큰 → 갭 매트릭스 + 채택 추천(사람 판단) |
| **migration-agent** | 레거시 스캔 → 하드코딩·비-DS 마크업을 토큰·DS 컴포넌트로 전환 | 파일/디렉터리 → 매핑표 + 안전 자동전환(diff) + 🚨수동확인 목록 |
| **api-integrator** | 빌드된 UI를 실제 프로젝트 API에 배선 | 화면 → fetch/mutation·로딩/에러/빈 상태 + 미확정 계약 질문 |
| **dataviz-builder** | D3/Three.js 데이터 시각화·인터랙션 생성 | 데이터 → 시각화 컴포넌트+스토리(토큰·a11y·모션 준수) |
| **deploy-agent** | QA 통과·승인 후 Next.js MVP 프리뷰 배포 | 브랜치 → 프리뷰 URL(또는 배포 명령·체크리스트) |
| **figma-parity-guardian** | 코드 변경 시 Figma 갱신 필요분 감시 | 코드 diff → P0/P1/P2 Figma 반영 리포트 |
| **handoff-agent** | 개선 완료를 GitHub 티켓 + 팀 채널로 공지 | 확정 변경 → 티켓·공지 메시지(승인 후) + 요약 |
| **decision-logger** | 설계 결정을 정형 로그로 자산화 | 결정 → "무엇을·왜·대안·영향·결정자·날짜" 로그 |

## 2. 파이프라인 — 누가 언제 (아이디어 → MVP, 7단계 한 흐름)

아이디어에서 MVP까지 하나의 연속 워크플로우로 완성하는 7단계를 팀원에 매핑:

```
[1 아이디어]   사람                입력·트리거
[2 PRD]       prd-writer          아이디어 → PRD
[3 Figma]     component-improve   시안·시스템 정합(figma-parity-guardian 감시)
[4 Claude Code] 오케스트레이터(Build) 기존 컴포넌트 재사용 코드 생성
[5 API 연결]  api-integrator      실제 프로젝트 API 배선(로딩/에러/빈)
[6 D3·Three.js] dataviz-builder   데이터 시각화·인터랙션
[7 MVP 배포]  deploy-agent        프리뷰 URL(승인 후)
  ├ 현황파악   platform-spec-auditor  3플랫폼 현행·불일치(4 이전)
  ├ 리서치     ds-benchmark-researcher 외부 DS 벤치마킹(선택)
  ├ 마이그레이션 migration-agent    레거시→DS 전환(마이그레이션 케이스)
  ├ 핸드오프   handoff-agent        문서·티켓·공지
  └ 상시       decision-logger      결정 자산화
```
각 단계 사이, 특히 **개선안 종합 · Build · API 배선 · 배포 · 티켓/공유 앞엔 사람 승인 게이트**가 있다.

### 커버하는 3대 케이스
- **CASE 01 신규 페이지 퍼블리싱** (CLAUDE.md 규칙 기반 코드생성) → 2·3·4단계 + `agentic-design-system`
- **CASE 02 DS 마이그레이션·레거시 자동전환** → `migration-agent` + `component-improve` + `platform-spec-auditor`
- **CASE 03 컴포넌트 문서 자동생성**(Props·사용가이드) → `handoff-agent` + `component-improve` Phase 8

## 3. 어떻게 호출하나

### 스킬 (사람이 직접)
```
/component-improve Button        # 기존 Button 컴포넌트 정합·개선
/agentic-design-system           # 신규 빌드 파이프라인 시작
```
인자가 없으면 대상을 물어본다.

### 에이전트 (자동 또는 자연어 지목)
대부분 `MUST BE USED` 트리거로 **Claude가 상황을 보고 자동 스폰**한다. 명시적으로 부르려면 자연어로:
```
"platform-spec-auditor로 Card 3플랫폼 감사해줘"
"figma-parity-guardian로 최근 토큰 변경이 Figma에 뭘 필요로 하는지 봐줘"
"prd-writer로 '알림 설정 화면' PRD 만들어줘"
```

## 4. 실전 예시

**멤버 초대 화면**을 아이디어에서 실제 화면까지:
1. `prd-writer` → PRD 작성. **DS 토큰에 없는 상태색이 필요**하다는 걸 스스로 발견, 임의 신설 없이 팀 토큰 정책(config.md `{{TOKEN_POLICY}}`)에 따라 사람 결정으로 남김(Q-16).
2. 사람이 4개 결정: 전용 페이지 · 테이블 · 역할 없음 · 상태 배지 회색.
3. Build → `{{UI_COMPONENTS_DIR}}/InviteMembers.stories.tsx` 생성(기존 DS 컴포넌트·토큰만).
4. Storybook `{{STORYBOOK_URL}}`에서 실제 렌더 확인.

→ **아이디어 → PRD → 사람 결정 → 화면**이 한 흐름으로 작동. (검증에서 `platform-spec-auditor`는 사람이 찾은 불일치를 재현하고 그 이상까지 잡음.)

## 5. 원칙 · 안 되는 것

- **판단=사람·실행=AI** — 에이전트는 "이걸 반영합시다" 결정 금지. 옵션·트레이드오프만 제시.
- **코드=SSOT** — Figma·다른 플랫폼은 코드를 따라간다.
- **소스 근거만** — 스펙 추측·스크린샷 눈대중 금지. `file:line` 근거로.
- **브랜치 기반** — main/기본 브랜치 직접 금지. 코드 변경은 `{{BASE_BRANCH}}` 분기.
- **⚠️ 커스텀 폰트 한계** — `use_figma` MCP는 서버 환경(Google Fonts 전용)이라 커스텀 웹폰트 적용 불가. 진짜 커스텀 폰트는 데스크탑 Figma에서 폰트 교체.
- **시각·복잡 레이어 최종 검수는 사람** — AI 시각 검수는 약하다.

## 6. 전제조건 (각자 환경)

프로젝트 레포 · Storybook 실행(`{{STORYBOOK_URL}}`) · Figma MCP(`{{FIGMA_DS_FILE}}` 접근) · playwright·github MCP · Claude Code. (자세한 값은 [`setup.md`](./setup.md) 참조.)

## 7. 팀 공유 / 위치

| 무엇 | 위치 |
|---|---|
| 스킬 | `.claude/skills/agentic-design-system/` · `.claude/skills/ds-migrate/` · `.claude/skills/component-improve/` |
| 에이전트 | `.claude/agents/*.md` |
| 이 가이드 | `docs/guide.md` |
| 참고 문서 | `.claude/skills/agentic-design-system/references/` (design-harness.md 하네스 · workflow.md 워크플로우) |

레포 `.claude/`에 있어 **클론하면 팀 전체가 자동으로** 스킬·에이전트를 쓸 수 있다. 배포는 브랜치 커밋 → PR → 개발자 머지.
