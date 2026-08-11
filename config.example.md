# Config — 이 파일을 `config.md`로 복사해 값을 채우세요

에이전트·스킬은 이 값들을 참조합니다. **당신의 프로젝트 값만 채우면** 그대로 동작합니다.
(공개 배포 시 `config.md`는 `.gitignore`로 커밋 제외됩니다.)

## 프로젝트

| 키 | 설명 | 예시 |
|---|---|---|
| `{{PROJECT}}` | 프로젝트/제품 이름 | `Acme` |
| `{{ORG}}/{{REPO}}` | GitHub 조직/레포 | `acme/design` |
| `{{UI_PACKAGE}}` | 컴포넌트 패키지명 | `@acme/ui` |

## 경로 (모노레포 기준)

| 키 | 설명 | 예시 |
|---|---|---|
| `{{TOKENS_DIR}}` | 디자인 토큰 SSOT 폴더 | `packages/tokens` |
| `{{TOKENS_FILE}}` | 토큰 원본 파일 | `tokens.css` / `design-tokens.json` |
| `{{UI_COMPONENTS_DIR}}` | 컴포넌트 소스 폴더 | `packages/ui/src/components` |
| `{{PLATFORMS}}` | 정합 대상 플랫폼 | `web, desktop, mobile` |

## Storybook (컴포넌트 SSOT · 시각 검증)

| 키 | 설명 | 예시 |
|---|---|---|
| `{{STORYBOOK_URL}}` | 로컬 Storybook 주소 | `http://localhost:6006` |
| `{{STORYBOOK_CMD}}` | 실행 명령 | `pnpm storybook` |

## Figma (디자인 정합 — 선택)

| 키 | 설명 | 예시 |
|---|---|---|
| `{{FIGMA_DS_FILE}}` | 디자인 시스템 라이브러리 파일명 | `Acme DS` |
| `{{FIGMA_DESIGN_FILE}}` | 화면 디자인 파일명 | `Acme App v2` |
| `{{FIGMA_DS_FILEKEY}}` | 디자인 시스템 라이브러리 파일키 | `AbC123...` |
| `{{FIGMA_DESIGN_FILEKEY}}` | 화면 디자인 파일키 | `XyZ789...` |
| `{{BASE_BRANCH}}` | 작업 분기 base 브랜치 | `develop` |

## 토큰 정책 (당신 팀의 규칙 — 자유 기술)

> `migration-agent`·`ds-benchmark-researcher`가 이 정책을 읽고 위반을 차단합니다.
> **팀이 "하지 않기로 한 것"을 여기에 명문화하세요.** (예: "메인 UI 상태색은 brand·danger·neutral만. success/warning 색 미사용.")

```
{{TOKEN_POLICY}}
```

---

> 이 킷은 특정 회사에 종속되지 않습니다. 위 placeholder만 당신 값으로 바꾸면,
> 에이전트 팀이 당신의 디자인 시스템 위에서 동작합니다.
