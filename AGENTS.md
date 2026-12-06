# AGENTS — hwp-batch-convert

AI coding agents should read Spec Kit artifacts before large changes.

<!-- SPECKIT-AGENT-GUIDE:START -->

## Spec Kit / Spec-Driven Development (AI 에이전트 필독)

> 이 블록은 GitHub Spec Kit 활성화 및 기능 명세 작업 결과를 AI 에이전트가 바로 쓰도록 정리한 안내입니다.
> 수정 시 마커 주석을 유지하세요. 스크립트/후속 세션이 이 구간을 갱신합니다.

### 이 저장소 상태

- **프로젝트**: `hwp-batch-convert`
- **Spec Kit 초기화**: `.specify/ 있음`
- **에이전트 스킬**: Grok=True, Claude=True, Codex/Agy(.agents)=True
- **활성 기능**: 아직 `specs/` 기능 명세 없음 — `.specify/` 만 준비된 상태

### 에이전트가 먼저 읽을 파일

1. `.specify/` 및 `.grok/skills` / `.claude/skills` / `.agents/skills` 의 `speckit-*`
2. 기능 작업 시작 시 `/speckit-specify` 로 `specs/00N-...` 생성

### 권장 워크플로 (스킬 / 슬래시 커맨드)

| 단계 | 커맨드 (Grok/Claude 등) | 산출 |
|------|-------------------------|------|
| 원칙 | `/speckit-constitution` | `.specify/memory/constitution.md` |
| 명세 | `/speckit-specify` | `specs/<id>/spec.md` |
| 계획 | `/speckit-plan` | `plan.md`, `research.md`, `data-model.md`, `contracts/`, `quickstart.md` |
| 작업 | `/speckit-tasks` | `tasks.md` |
| 구현 | `/speckit-implement` | 코드 (tasks 순서) |
| 갭점검 | `/speckit-converge` | `tasks.md` 에 Phase Convergence **append-only** |

- Codex skills 모드: `$speckit-specify` 형태일 수 있음
- 스킬 파일: `.grok/skills/speckit-*/SKILL.md`, `.claude/skills/speckit-*/SKILL.md`

### 작업 규칙 (에이전트)

1. **새 기능/큰 변경 전** 활성 `spec.md`·`tasks.md` 를 읽고, 없으면 specify→plan→tasks 순으로 만든다.
2. **구현은 tasks.md 체크리스트**를 따른다. 완료 시 `- [ ]` → `- [x]`.
3. **`/speckit-converge` 는 tasks.md 를 rewrite 하지 않는다** — 잔여 갭만 하단 Phase 로 append.
4. brownfield 프로젝트는 상당 기능이 이미 있을 수 있다. 중복 구현 전에 코드·`[x]` 태스크를 확인한다.
5. 웹/데스크톱 패리티 등 **out-of-scope Assumptions** 는 새 feature 로 분리하는 것을 선호한다.
6. 기본 integration 은 **grok** 이며, 동일 레포에 claude / codex / agy 스킬도 multi-install 되어 있을 수 있다.

### 관련 링크

- Spec Kit: https://github.com/github/spec-kit
- 로컬 CLI: `specify` (uv tool, 버전은 `specify version`)

<!-- SPECKIT-AGENT-GUIDE:END -->

---

## 공통 작업 규칙

이 저장소의 개발 작업에서는 다음 규칙을 따른다.

1. 적용되는 AGENTS.md 및 README.md, CLAUDE.md, GEMINI.md, 관련 설계·빌드 문서와 설정을 읽고 프로젝트 목적과 현재 상태를 파악한다. 문서가 실제 코드와 충돌하면 코드·설정의 근거를 확인하고 불일치를 기록한다.
2. CodeGraph MCP가 사용 가능하고 인덱스가 최신이면 구조/호출 관계/영향 범위 분석에 우선 사용한다. 실제 소스·테스트로 교차 검증하고, 미설치·미지원·오래된 인덱스이면 일반 검색과 직접 열람으로 대체한다.
3. 기존 사용자 변경사항과 정상 동작하는 기능을 보존한다. 변경 전 git status와 diff를 확인하고, 큰 변경은 사용자 변경을 덮어쓰지 않는 복구 지점과 단계별 계획을 마련한다.
4. 실제 코드 근거를 바탕으로 판단하며, 확인된 사실과 추정을 구분한다. 범위 밖의 기능 변경, 불필요한 리팩토링, 무분별한 의존성 추가는 피하고 작업 목적에 맞는 최소 충분한 변경을 한다.
5. 구현 요청이라면 계획에서 멈추지 말고 가능한 범위의 구현과 회귀 테스트, 정적 검사, 필요 시 빌드까지 진행한다. 분석 전용 요청이라면 제품 코드를 변경하지 않는다.
6. 테스트 결과를 통과시키기 위해 검증을 삭제하거나 오류를 숨기지 않는다. 실패 원인을 분석하고, 기존 실패와 변경으로 새로 발생한 실패를 구분한다. 실행하지 못한 검증은 이유와 함께 남긴다.
7. 기존 API, 사용자 데이터, 환경 설정 및 플랫폼 호환성을 보존한다. 비밀정보·개인정보를 로그·문서·커밋에 노출하지 말고, 외부 서비스와 운영 데이터에 부작용을 일으키는 테스트는 피한다.
8. 커밋·푸시·릴리즈·외부 배포는 명시된 범위에서만 수행한다. 기록 재작성, 강제 푸시, 원격 브랜치·태그·릴리즈 삭제, 사용자 데이터 삭제는 대상과 영향을 제시하고 승인받은 뒤 진행한다.
9. 작업 완료 후 실제 변경사항, 검증 명령과 결과, 제한사항, 남은 문제를 간결하게 보고한다. 필요한 문서와 인수인계 정보도 현재 상태에 맞게 업데이트한다.
