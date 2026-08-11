---
name: component-improve
description: 프로젝트 디자인 시스템 컴포넌트를 개선하는 위임 워크플로우. `/component-improve <컴포넌트명>`으로 시작. 코드(Storybook=SSOT)·Figma {{FIGMA_DS_FILE}}·web/desktop/mobile 3플랫폼 레포에 접근해 ① 3플랫폼 현행 파악+불일치 자동검출 ② 외부 DS 라이브러리(당근·원티드·Apple 등) 병렬 벤치마킹→인사이트 ③ 실제 렌더 대조 ④ 개선안 종합→사람이 채택 판단 ⑤ Figma 반영·검증 순으로 진행한다. Figma 반영 후엔 ⑥ 문서 갱신 ⑦ 티켓 자동 발급(GitHub 이슈) ⑧ 지정 패널 공유 ⑨ 요약 리포트까지 핸드오프를 자동화한다. 모든 변경·에이전트 스폰·티켓·공유 전 승인 필수, 반영 스펙 판단은 사람이 한다. 컴포넌트 정합·개선·플랫폼 불일치 점검·벤치마킹·Figma 동기화·핸드오프 시 사용.
---

# Component Improve — 컴포넌트 개선 워크플로우

코드(Storybook)를 **단일 진실(SSOT)**로 삼아, 한 컴포넌트를 Figma `{{FIGMA_DS_FILE}}`에 **정확히** 반영·개선한다. 오케스트레이터(Claude)가 소스와 실제 렌더를 근거로 갭을 찾아 고치되, **판단은 사람·실행은 AI** 원칙으로 모든 변경 전 승인을 받는다.

## 🔒 절대 규칙 (안전장치)

1. **승인 게이트** — ⛔ 표시된 모든 단계는 **계획을 보여주고 승인("진행")을 받은 뒤에만** 실행한다. 승인 없이 Figma/코드를 수정하지 않는다. 승인은 `AskUserQuestion` 또는 명확한 "진행할까요?"로 받는다.
2. **코드가 SSOT** — Figma는 코드를 따라간다. 반대 방향(Figma→코드 임의 반영) 금지.
3. **임의 생성 금지** — "스펙 해석"이나 "스크린샷 눈대중"으로 그리지 않는다. **컴포넌트 소스 파일 + 실제 Storybook 렌더**만을 근거로 한다.
4. **브랜치** — `main`/`dev` 절대 금지. 코드 변경은 `{{BASE_BRANCH}}`에서 분기(CLAUDE.md).
5. **use_figma는 순차** — 절대 병렬 금지. get_screenshot 읽기·playwright 캡처는 병렬 가능.

## 입력

- `$ARGUMENTS` = 대상 컴포넌트명 (예: `Button`, `Card`, `Modal`, `Tabs`).
- 인자가 없으면 "어떤 컴포넌트를 개선할까요?"라고 먼저 묻는다.

## 워크플로우

### 0. 스코프 확정 ⛔
- 대상의 **3좌표**를 특정한다: ① 소스 파일 `{{UI_COMPONENTS_DIR}}/<Name>.tsx`(+ `<Name>.stories.tsx`), ② Storybook story id(`{{STORYBOOK_URL}}/index.json`에서 검색), ③ Figma 페이지·노드({{FIGMA_DS_FILE}}에서 이름으로 검색).
- 셋을 사용자에게 보고하고, 개선 목표(전체 재검수 / 특정 부분)를 확인받는다.

### 1. 3-플랫폼 현행 파악 (내부 병렬 — 무료, 게이트 없음)
목적: 개선 전에 **모든 플랫폼의 현재 스펙**을 파악하고 **플랫폼 간 불일치를 자동으로 드러낸다**(DS 자동화 1단계 "현행 파악"). 프로젝트는 모노레포(`{{ORG}}/{{REPO}}`), 플랫폼 3종 = **web · desktop · mobile**(mobile = iOS/Android 공통 정본).
- ⚠️ **비용 주의**: 이 단계는 **우리 레포를 읽는 것**이므로 **내부 서브에이전트(Agent 툴) 또는 직접 읽기 = 세션 내부(무료)**. 외부 유료 에이전트(별도 유료 CLI 등)가 아님 → 승인 게이트 없이 바로 진행. (외부 유료는 Phase 2 벤치마킹에서만.)
- **대상 위치 확인** (플랫폼별):
  - web: `{{UI_COMPONENTS_DIR}}/<Name>.tsx` (+ `<Name>.stories.tsx`·`fixtures.ts`·`icons.tsx`·`avatars.tsx`, 토큰 `{{TOKENS_DIR}}`의 토큰 파일)
  - desktop: `desktop/src/**/components/` 에서 이름 검색(React/Electron)
  - mobile: `mobile/lib/**` 에서 `<name>*.dart`·위젯 검색 (+ 공유 UI theme·components·widgets)
- **3개 병렬 서브에이전트 스폰** (Agent 툴 — 한 메시지에 3개 tool-use로 동시 실행). 각 에이전트 프롬프트: *"당신은 <플랫폼> 담당. 오직 <해당 경로>만 읽어 이 컴포넌트의 **props/params · variants · sizes · states · 참조 토큰/테마값**을 표로 추출해 반환하라. 코드 수정 금지, 읽기만."* (읽기 전용 에이전트: general-purpose 등.)
- **종합 + 불일치 검출**: 오케스트레이터가 3표를 **통합 매트릭스**(행=속성, 열=web·desktop·mobile)로 합치고, ⚠️ 불일치를 자동 표기 — ① 어느 플랫폼에만 있는 prop/variant/size/state ② 값·토큰·네이밍 차이 ③ 누락. 결과를 사용자에게 리포트.
- **판단**: Storybook(web)이 DS SSOT지만, 불일치가 나오면 *어느 쪽이 정본인지는 사람이 판단*(판단=사람·실행=AI). 확정된 정본 스펙을 이후 단계 기준으로 삼는다.
- (단일 컴포넌트만 빠르게 볼 때는 web `.tsx` 정독만으로 축약 가능 — 단 크로스플랫폼 정합이 목적이면 3-에이전트 필수.)

### 2. 외부 라이브러리 벤치마킹 (병렬 에이전트) ⛔(에이전트 스폰 승인)
목적: 시중 최신 디자인 시스템을 참고해 **개선점·인사이트**를 도출한다(DS 자동화 2단계 "리서치"). 최근 공개된 것 다수 — 당근(Karrot), 원티드(Wanted), Apple HIG 등.
- **라이브러리별 1에이전트 병렬 스폰**: 참고 대상(예: 당근·원티드·Apple·Toss·shadcn·Material 3 중 **사용자가 고른 N개**)마다 에이전트 하나를 붙여 동시 조사. 각 에이전트: *"<라이브러리>에서 이 컴포넌트(또는 대응 패턴)의 구조·variants·size·state·토큰·a11y·모션을 조사해 표로 반환. 우리 것과 비교 가능하게."* (외부 조사 → general-purpose 에이전트; 웹/문서 접근 필요.)
- **대조 + 인사이트**: 각 라이브러리 표를 **Phase 1의 우리 현행 스펙과 대조**해 개선점·인사이트 도출(무엇이 더 나은가 · 우리가 빠뜨린 상태/변형 · 토큰 체계 차이 · a11y·모션 갭 등).
- **🔒 스펙 채택은 사람이 결정 (원칙)**: AI는 개선점·인사이트를 **제안만** 한다. **실제 업데이트에 반영할 스펙 판단은 반드시 사용자가 한다.** AI가 "이걸 반영합시다"라고 결정 금지 — 옵션과 트레이드오프를 나란히 제시하고 사용자의 선택을 받는다.

### 3. 실제 렌더 + 현재 Figma 캡처 (증거 수집)
- 실제 Storybook: `playwright_navigate` → `{{STORYBOOK_URL}}/iframe.html?id=<story>&viewMode=story` → `playwright_screenshot`(fullPage) → 다운로드 후 Read.
- 현재 Figma: 대상 노드 `get_screenshot` → 다운로드 후 Read.
- 두 이미지를 나란히 비교한다.

### 4. 종합 → 개선안 보고 + 사람 판단 ⛔
- 세 입력을 종합한다: **① Phase 1 크로스플랫폼 현행 스펙·불일치 ② Phase 2 외부 벤치마킹 인사이트 ③ Phase 3 실제 렌더 vs 현재 Figma 갭.**
- **구체적 개선안 목록**을 표로 만든다(각 항목: 무엇이/현재값→제안값/근거[소스·플랫폼·외부라이브러리]/영향). 예: "외곽 카드 임의 추가 → 제거(소스)", "placeholder → 실제 에셋 임베드(소스)", "size 토큰 web/mobile 불일치 → 정본 채택 필요", "당근처럼 focus-visible 링 추가?(인사이트)".
- **🔒 사용자가 채택 스펙을 결정한다** — AI는 옵션·트레이드오프를 제시, 반영 여부는 사람. **승인받은 항목만** 다음 단계로.

### 5. Figma 수정 (승인 후 실행)
- `use_figma`(figma-use + figma-generate-library 스킬 로드)로 승인된 차이만 수정. 재사용 헬퍼 preamble(아래 레퍼런스) 사용.
- **실제 에셋**(아이콘/이미지/아바타 등)이 필요하면 `upload_assets`로 임베드(아래 절차).
- 3단 페이지 구성 유지: `{Name}/Documentation`(제목34+스펙1줄) + 변형세트/예제 + `{Name}/Usage`(개요·주요 사용처·Props·Do/Don't).

### 6. 검증 (1:1 대조)
- 수정본 `get_screenshot` → 실제 Storybook 렌더와 다시 비교. 남은 차이가 있으면 3~5 반복(수렴할 때까지).
- 통과하면 사용자에게 before/after 요약.

### 7. (선택) 코드 개선 ⛔
- 컴포넌트 자체를 바꿔야 하면(디자인 개선 등): `git switch -c <작업브랜치> {{BASE_BRANCH}}` → `<Name>.tsx`/`.stories.tsx`/토큰 수정 → `{{STORYBOOK_URL}}` 로컬 검증 → 이후 4~5로 Figma 재동기화. **이 단계는 별도 승인.**

### 8. 문서 갱신 (핸드오프)
- Figma의 `{Name}/Documentation`·`{Name}/Usage`에 **변경 내역** · 업데이트된 예시 · **정책 · 접근성(a11y)** 내용을 갱신(기존 Usage 패턴 유지). **복잡한 계산식**(예: 아바타 크기 커스텀 시 기본 inset 공식)이 필요하면 AI가 유도해 문서에 명시.
- 메모리/결정 로그에 결정·노하우 기록. 팀 라이브러리 **게시는 수동**(Assets→게시).

### 9. 티켓 자동 발급 ⛔
- 핸드오프가 정리되면 **지정 양식으로 티켓 자동 발급**. GitHub(`{{ORG}}/{{REPO}}`) → `github` MCP `create_issue`(제목 · 본문[변경 요약 · 근거 · before/after · 영향 플랫폼 · Figma 링크] · 라벨). *(Atlassian/Jira MCP 연결 시 Jira로 대체 가능.)*
- 발급 **전** 티켓 초안을 보여주고 승인.

### 10. 지정 패널 공유 ⛔
- 티켓 발급 후 **지정된 패널에 지정 양식으로 메시지 발송**. 발송 수단(webhook/API/채널 id)이 아래 설정에 있으면 그걸로 발송(curl/API), 없으면 **포맷된 메시지를 산출**해 수동 게시하도록 제공.
- 발송 **전** 메시지 초안 승인.

### 11. 요약 리포트
- 위 단계까지 끝나면 **작업 내역 요약 리포트를 사용자에게** 제출: 대상 컴포넌트 · **채택된 개선 스펙(사람 결정)** · Figma 변경 목록 · 발급 티켓 링크 · 공유 패널 · 남은 수동 작업(라이브러리 게시 등).

## 설정 (운영자가 채움 — 없으면 기본/수동)
- **티켓**: 대상 = GitHub repo `{{ORG}}/{{REPO}}`(기본) 또는 Jira 프로젝트키. 제목/본문/라벨 **양식 템플릿**.
- **패널 공유**: 지정 대상 패널/채널 id + **발송 수단**(webhook URL 또는 API 엔드포인트) + 메시지 **양식 템플릿**. 미설정 시 포맷 메시지만 산출(수동 게시).

---

## 레퍼런스 (재사용 자산 — 매번 재유도 금지)

> ⚠️ 아래 **프로젝트별 값**(fileKey·경로·토큰 bare ID·에셋 노드 ID·페이지 구조·폰트 스택)은 모두 **프로젝트별 설정(config.md)에서 채운다.** 이 문서는 *기법*만 제네릭으로 남긴다.

**파일/환경**
- Figma fileKey: `{{FIGMA_DS_FILEKEY}}` ({{FIGMA_DS_FILE}}). 모든 figma 툴에 fileKey 필수.
- Storybook: `{{STORYBOOK_URL}}`, 인덱스 `/index.json`, 렌더 `/iframe.html?id=<id>&viewMode=story`.
- 소스 루트: `{{UI_COMPONENTS_DIR}}/*.tsx` + `*.stories.tsx` + `fixtures.ts`·`avatars.tsx`·`icons.tsx`. 토큰 SSOT: `{{TOKENS_DIR}}`의 토큰 파일.
- 페이지 구조는 프로젝트별 설정(config.md). 페이지 재정렬 `figma.root.insertChild(index, page)`.

**토큰 bare ID** (조회·바인딩 시 `"VariableID:"+id` 프리픽스 필수)
- 실제 토큰 bare ID 목록(text/border/brand/surface/radius 등)은 **프로젝트별 설정(config.md)**. 변수 조회·바인딩 시 반드시 `"VariableID:"+id` 프리픽스를 붙인다.

**아바타·아이콘·에셋**
- 실제 에셋(아이콘/이미지/아바타)의 **노드 ID·인스턴스 경로·파일 경로는 프로젝트별 설정(config.md)**. 아바타 정책(이니셜 원 사용/금지 등)도 프로젝트 정책을 따른다.

**실제 이미지 임베드 절차**
1. `upload_assets(fileKey, count=N)` → N개 submitUrl.
2. **병렬** `curl -s --max-time 30 -F "file=@<path>;type=image/png" <submitUrl>` (순차/타임아웃無면 첫 요청이 멈춰 전체 블록 — 반드시 병렬+max-time). 응답의 `imageHash` 수집.
3. use_figma에서 `frame.fills=[{type:"IMAGE",scaleMode:"FIT"(투명 스티커)/"FILL"(꽉찬 아이콘),imageHash}]`.
4. upload_assets가 캔버스에 자동 배치한 stray 프레임(`placedOnNodeId`)들을 작업 후 `getNodeByIdAsync+remove`로 삭제.

**use_figma 헬퍼 preamble** (각 콜에 포함)
```js
for(const st of ["Regular","Medium","Semi Bold","Bold","Extra Bold"]) await figma.loadFontAsync({family:"Inter",style:st});
const _vc={}; const V=async b=>{ if(!_vc[b]) _vc[b]=await figma.variables.getVariableByIdAsync("VariableID:"+b); return _vc[b]; };
const paint=async b=>figma.variables.setBoundVariableForPaint({type:"SOLID",color:{r:0,g:0,b:0}},"color",await V(b));
const AL=(d,p)=>figma.createAutoLayout(d,p||{});
const T=async(c,s,st,b,lh)=>{const t=figma.createText();t.fontName={family:"Inter",style:st};t.fontSize=s;t.characters=c;if(b)t.fills=[await paint(b)];if(lh)t.lineHeight={unit:"PERCENT",value:lh};return t;};
const fillTxt=t=>{t.textAutoResize="HEIGHT";t.layoutSizingHorizontal="FILL";};
```
- Doc/Usage 카드: surface/default fill + border/subtle stroke + radius 토큰(구체 토큰 ID는 config.md). Doc x40 y40 w560 pad32 · Usage 우측 x680 w600 pad24(넓은 셸은 그리드 아래로).
- 하위 컴포넌트 조립은 인스턴스로: `(await figma.getNodeByIdAsync(compId)).createInstance()` 후 텍스트 오버라이드는 `inst.findOne(n=>n.type==="TEXT"&&n.characters.includes(...)).characters=...`.

**폰트 (중요)**
- 프로젝트 폰트 스택은 **프로젝트별 설정(config.md)**. CJK 프로젝트는 보통 Latin/숫자용 폰트 + CJK(한글 등)용 폰트를 함께 쓴다. Figma에서 CJK 텍스트는 반드시 CJK 폰트로, Latin/숫자/토큰명은 Latin 폰트로 지정한다(단일 폰트만 쓰면 CJK가 시스템 폴백으로 잘못 렌더됨).
- ⚠️ **하드 제약:** `use_figma` MCP는 **Figma 서버(클라우드) 환경**에서 실행 → **Google Fonts만 접근 가능**. **OS 설치/커스텀 로컬 폰트(예: 로컬 한글 폰트)는 로드 불가** = OS에 깔아도 MCP로는 못 씀. **MCP로 커스텀 로컬 폰트 적용은 물리적으로 불가능.** → MCP 작업물은 Google Fonts(CJK는 서버 폴백)로 두고 "커스텀 폰트 미반영"을 리포트. **진짜 커스텀 폰트는 해당 폰트를 보유한 데스크탑 Figma에서** 폰트교체 플러그인(Batch Styler 등) 또는 텍스트스타일 일괄 변경으로 처리(사용자 조치). Google Fonts 대체가 필요하면 근사 CJK 폰트(예: IBM Plex Sans KR 등)를 쓸 수 있으나 '진짜'는 아님.
- 혼합 텍스트(CJK+Latin/숫자)는 **per-character 폰트 런**으로 분리: `node.getStyledTextSegments(['fontName'])` 후 문자 스캔 → CJK 범위(예: 한글 U+AC00~D7A3·U+3130~318F)만 `setRangeFontName(s,e,<CJK폰트>)`, 나머지는 Latin 폰트 유지. weight 매핑은 두 폰트 간 대응 스타일명을 config.md에서 확인. 텍스트 스타일은 Latin 기준으로 두고 노드에서 CJK 범위만 오버레이한다.

**게처 (반복 실수)**
- `resize(w,h)`는 auto-layout의 primary/counterAxisSizingMode를 FIXED로 리셋 → 자식 append 후 `primaryAxisSizingMode="AUTO"` 재설정(안 하면 높이 10으로 붙음).
- TEXT 노드엔 padding 없음(`paddingLeft` 설정 시 throw) → 인셋은 프레임으로 감쌈.
- 프레임 per-side 보더: `strokeWeight=0` 후 `strokeTopWeight/Bottom/Right/LeftWeight=1`.
- `layoutSizingHorizontal="FILL"`은 auto-layout 부모에 append 후에만. `counterAxisAlignItems`는 STRETCH 없음(MIN/MAX/CENTER/BASELINE).
- 막대 top-only 라운드는 `topLeftRadius/topRightRadius`만.

## 안티패턴
- ❌ 승인 없이 Figma/코드 수정  ❌ 소스 안 읽고 스펙 추측으로 그리기  ❌ 실제 렌더 대조 생략
- ❌ 실제 에셋 있는데 placeholder로  ❌ main/dev 건드리기
- ❌ 외곽 카드/배경을 소스에 없는데 추가  ❌ use_figma 병렬 호출
