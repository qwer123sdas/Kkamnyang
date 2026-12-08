# 자율 개발 인수인계

초기화 조사 기준일은 2026-12-08이다. 초기화 산출물을 마련했다. STEP 3는 BLOCKED다. 다음 작업은 [루트 HANDOFF](../HANDOFF.md)의 ‘바로 다음 작업’부터 확인한다. 의사결정 인덱스가 월별 로그를 참조하는 구조를 확인했다. 루트 HANDOFF에 첫 개발 TASK와 실행 권한이 지정되어 있지 않다. [보드](../docs/FRONTEND-BOARD.md)에서 선행 작업이 없는 TASK-030을 첫 로컬 후보로 찾았고, [상세 이력](../docs/HANDOFF.md)의 TASK-027은 실기기 검증이 남아 있다.

## 프로젝트와 검증 환경

- `kkamyang-app/`의 React Native·Expo SDK 54 앱은 Screen → Hook → Service → apiClient로 호출한다. `backend/`의 FastAPI는 API → Service → Repository → Database 계층을 따른다. Supabase Auth·PostgreSQL·Storage와 Google Maps를 사용한다. Bearer 인증과 공통 API 응답은 [계약 문서](../docs/source/frontend-backend-contract.md)를 따른다.
- RUN 활동은 GPS 좌표를 3초 간격으로 모으고 속도 40km/h 초과 또는 거리 변화 5m 이하를 제외한다. 경로를 polyline·GeoJSON·시작점·종료점으로 저장한다. 유사 경로는 활동 종류 일치, 시작·종료점 각각 300m 이내, 거리 차이 ±15%이며, 반복 기록은 Activity 기준이다. RUN 기록·지도·공개/비공개 경로·피드/상세·프로필·북마크를 기존 TASK 범위에서 검증한다.
- 백엔드에는 `backend/tests`가 있다. TASK-026·027의 2026-06-21 기록에는 pytest 57건 통과, 타입 검사 통과, Android Metro 번들 HTTP 200, 로컬 health HTTP 200이 있다. 해당 결과는 과거 기준선이다. 이번에는 문서·경로·Git 상태만 읽어 확인했다. 설치·서버 시작·빌드·테스트와 환경 값 검사는 실행 범위 밖이다.
- 실기기 QA에는 접근 가능한 Android 기기 및 PC 개발 네트워크, Expo Go, 비운영 Supabase/Google OAuth와 테스트 계정, 지도 설정, 전경 위치 권한이 필요하다. 사용자에게 설정과 승인 여부를 확인하고 앱 복귀·세션 복구·users/me·피드/상세·기록 시작/종료·프로필과 실패/fallback을 확인한다.

## 명령 근거

경로는 프로젝트 루트 또는 승인된 워크트리 내부를 기준으로 한다.

| 구분 | 명령 또는 방법 | 실행 위치 | TASK 근거 |
| --- | --- | --- | --- |
| 프론트 타입 검사 | `npx.cmd tsc --noEmit` | `kkamyang-app/` | [018](../docs/task/TASK-018-mvp-stabilization.md), [026](../docs/task/TASK-026-frontend-backend-integration.md), [027](../docs/task/TASK-027-mobile-manual-qa-regression.md) |
| 백엔드 테스트 | `python -m pytest backend/tests` | 루트 | [023](../docs/task/TASK-023-backend-skeleton.md), [026](../docs/task/TASK-026-frontend-backend-integration.md), [027](../docs/task/TASK-027-mobile-manual-qa-regression.md) |
| Expo 개발 서버 | `npm start` 또는 `npm.cmd start` | `kkamyang-app/` | [001](../docs/task/TASK-001-project-skeleton.md), [026](../docs/task/TASK-026-frontend-backend-integration.md) |
| FastAPI 개발 서버 | `python -m uvicorn app.main:app --reload --app-dir backend` | 루트 | [023](../docs/task/TASK-023-backend-skeleton.md) |
| Android LAN용 서버 | 위 명령에 `--host 0.0.0.0 --port 8000` 추가 | 루트, 승인된 테스트 LAN | [023](../docs/task/TASK-023-backend-skeleton.md), [027](../docs/task/TASK-027-mobile-manual-qa-regression.md) |
| Android 개발 번들 | `Invoke-WebRequest -UseBasicParsing -Uri "http://127.0.0.1:8081/index.bundle?platform=android&dev=true&minify=false" \| Select-Object StatusCode` | 로컬 PowerShell, Metro 기동 후 | [026](../docs/task/TASK-026-frontend-backend-integration.md), [027](../docs/task/TASK-027-mobile-manual-qa-regression.md) |
| 차이점 검사 | `git diff --check` | 루트 | [018](../docs/task/TASK-018-mvp-stabilization.md), [026](../docs/task/TASK-026-frontend-backend-integration.md) |
| 코드 정적 검토 | `rg -n "fetch\(" kkamyang-app\src\screens kkamyang-app\src\hooks kkamyang-app\src\components kkamyang-app\src\services` | 루트 | [018](../docs/task/TASK-018-mvp-stabilization.md) |
| 의존성 설치 | `npm.cmd install` / `pip install -r backend/requirements.txt` | 앱 폴더 / 루트 | [026](../docs/task/TASK-026-frontend-backend-integration.md) / [023](../docs/task/TASK-023-backend-skeleton.md) |

TASK-030~038 자체의 실행 명령과 정식 릴리스 빌드·전용 lint·코드리뷰 자동화 명령은 확인되지 않았다. 위 공통 검증은 출처 TASK를 제시하고 후속 TASK에서 적용 범위를 먼저 확인한다. 앱 시작이나 개발 번들 성공은 실기기 검증을 대체할 수 없다.

## Git 분리 제안

조사 시 Git 루트는 `C:\Project\Kkamnyang`, 체크아웃은 `main`, 로컬 원격 추적 기준 `origin/main`보다 2커밋 뒤였다. `AGENTS.md`, `HANDOFF.md` 등 기존 변경 및 미추적 항목이 있고, 등록 워크트리는 하나였다. 원격 최신 상태는 미확인이다. 기존 작업 디렉터리의 변경을 보존하고, 적용할 커밋과 로컬 문서 변경을 먼저 확인한다. 실행 승인을 받으면 작업당 `autodev/task-030` 형식의 전용 브랜치와 별도 워크트리(예: `C:\Project\Kkamnyang-worktrees\task-030`)를 확정 기준 커밋에서 만든다. 제안 경로는 현재 쓰기 허용 범위 밖이므로 Git 메타데이터와 경로 권한을 확인한다. 비밀 정보는 워크트리로 자동 복사하지 않는다.

다음 세션은 [BACKLOG](BACKLOG.md), [POLICY](POLICY.md), [state.json](state.json)을 확인하고, 첫 TASK와 해당 작업 경로·명령 실행 권한이 확인된 후에 STEP 3로 진입한다.
