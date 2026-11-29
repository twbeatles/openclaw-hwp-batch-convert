# HWP COM 수동 검증 체크리스트 (CLI)

- 대상: `hwp-batch-convert` (`scripts/hwp_batch_convert.py`)
- 목적: 단위 테스트(mock)로 확인하기 어려운 한컴오피스 한글 COM 자동화, 팝업 자동 응답, 실제 파일 저장 동작을 배포 전 확인합니다.
- 원본: `twbeatles/HwpMate`의 `HWP_COM_SMOKE_TEST_CHECKLIST.md`를 CLI 구조에 맞게 축소·적용했습니다.

## 준비

- Windows 10/11 64-bit
- Python 3.10 이상 (`pip install -r requirements.txt`: `pywin32` 필요)
- 한컴오피스 한글 2018 이상 설치
- 테스트용 `.hwp`, `.hwpx` 문서 각 1개 이상 (2쪽 이상 권장)

## 자동 검증 (HWP 없이 가능)

- [ ] `python -m pytest -v` → 전부 통과
- [ ] `python scripts/hwp_batch_convert.py "<샘플폴더>" --format PDF --output-dir <출력폴더> --plan-only --json` → 계획 JSON 정상
- [ ] `--mode mock` 변환 → `created_files`, `output_size`, `save_format`, `export_method` 감사 필드 기록 확인
- [ ] `python scripts/hwp_batch_convert.py --self-test-dialog-handler` → 테스트 `한글` 창이 자동으로 허용 클릭됨 (대화형, `gui_real`)

## 실제 COM 변환 (한글 설치 환경, opt-in)

- [ ] PDF 1건: `python scripts/hwp_batch_convert.py <샘플.hwp> --format PDF --output-dir <폴더>` → `%PDF` 매직 헤더 산출물 생성
- [ ] 전 형식 스모크: `--format`을 `PDF,DOCX,HWPX,ODT,HTML,RTF,TXT,PNG,JPG,BMP,GIF`로 순환 → 전부 성공 (ODT의 `save_format`은 `ODF`)
- [ ] 표·각주 문서 → DOCX 변환 시 「호환 문서 — 배치가 변경될 수 있습니다」 창에서 멈추지 않고 진행 (기본 켜짐; `--no-auto-continue-compat-dialog`으로 끄면 창에서 멈추는지 확인)
- [ ] 보안 팝업: `--auto-allow-dialogs` 지정 시 「접근하려는 시도」 팝업 자동 허용 (소유 HWP 프로세스 범위 한정)
- [ ] `a.hwp` + `a.hwpx` 폴더에서 `--overwrite --format HWP` → 원본 `a.hwp`는 그대로, 결과는 번호 부여 (`원본 한글 문서 보호`)
- [ ] `--backup` 지정 시 `backup/` 폴더에 원본 백업 생성, `--backup-max-per-stem` 초과 시 오래된 백업 정리
- [ ] `--report-json result.json` → 결과 파일 저장, 실패 시 불완전 산출물·보조 산출물(`.files`, `_1.png` 등) 자동 정리
- [ ] 경로 길이 240자 이상 샘플: 경고 표시, 260자 이상: 사전 차단
- [ ] 변환 후 숨겨진 한글 프로세스 잔류 없음 (작업 관리자 또는 `--kill-owned-hwp-on-timeout` 동작 확인)

## 회귀 확인 (HwpMate 감사 반영분)

- [ ] 출력에 동명 파일이 생겼을 때 저장 직전 재검증으로 번호가 동적 할당된다 (TOCTOU 방어)
- [ ] PDF SaveAs 실패 시 `PrintToPDFEx` 폴백이 동작하고 `export_method`에 기록된다 (`--pdf-export-mode` 전환 포함)
- [ ] 실패한 이미지/HTML 변환의 보조 산출물이 기존 파일을 지우지 않고 정리된다
