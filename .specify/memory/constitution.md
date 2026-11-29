# hwp-batch-convert Constitution

## Core Principles

### I. Windows COM First, Mock/Plan Parity
실변환은 Windows + 한컴오피스 한글 COM 자동화가 유일한 경로이며, 그 외 환경에서는
`--plan-only`와 `--mode mock`으로 동일한 계획·리포트 경로를 검증할 수 있어야 한다.
새 기능은 실변환 경로와 mock/plan 경로를 함께 제공한다.

### II. 원본·기존 산출물 무손실 (NON-NEGOTIABLE)
`--overwrite`와 무관하게 원본 `.hwp`/`.hwpx`를 교체하지 않고, 저장 직전 충돌을
원자적으로 재검증(TOCTOU 방어)하며, 실패 시 불완전 산출물과 보조 산출물을
시도 전에 존재하던 파일을 제외하고 정리한다.

### III. 소유 범위 자동화
보안 팝업·호환 확인 창의 자동 응답은 이번 실행이 띄운 HWP 프로세스 범위와
화이트리스트된 대화상자로 한정한다. 사용자의 다른 한글 작업에 간섭하지 않는다.

### IV. 기계 가독 리포트
모든 실행 결과는 `--json`/`--report-json`으로 감사 메타데이터
(`created_files`, `output_size`, `save_format`, `export_method` 등)와 함께
재현 가능하게 기록한다.

### V. Simplicity
`scripts/` 평면 CLI 구조를 유지하고, `HwpMate`(`twbeatles/HwpMate`)의 검증된
로직을 재사용한다. GUI·MCP 등 새 진입점은 별도 기능 명세로 분리한다.

## Additional Constraints

- Runtime: Windows 10/11 64-bit, Python 3.10+, `pywin32` (COM), 한컴오피스 한글 2018+.
- 실제 COM·GUI 검증은 수동 체크리스트(`HWP_COM_SMOKE_TEST_CHECKLIST.md`)를 따르고,
  자동 테스트에 편입되는 실COM 테스트는 `pytest.ini`의 `com_real`/`gui_real` 마커로 opt-in한다.
- 보안 관련 변경(화이트리스트 문구, 레지스트리 등록, 자동 클릭 범위)은
  `references/auto-allow-dialogs.md`를 함께 갱신한다.

## Development Workflow

- 완료 기준: `ruff check scripts tests`, `pyright`, `pytest` 전부 통과.
- 새 기능/큰 변경은 `specs/` 기능 명세 → `tasks.md` 체크리스트 순으로 진행하고,
  구현은 `tasks.md` 순서대로 수행한다.
- 스킬 변경(`SKILL.md`) 시 `hwp-batch-convert.skill` 번들을 함께 재빌드한다.
- 명시적 요청 없이 commit·push하지 않는다.

## Governance

Constitution이 다른 모든 관행을 우선한다. 개정 시 본 문서와 영향을 받는
`references/`·체크리스트를 함께 갱신한다.

**Version**: 1.0.0 | **Ratified**: 2026-11-29 | **Last Amended**: 2026-11-29
