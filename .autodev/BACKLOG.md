# RouteLog 자율 개발 후보

다음 작업의 기준은 [루트 HANDOFF](../HANDOFF.md)의 ‘바로 다음 작업’이다. 작업 상태는 [프론트엔드 보드](../docs/FRONTEND-BOARD.md), 의존성과 완료 조건은 각 TASK가 관리한다. 아래 우선순위는 TASK 문서의 값이며 후보 평가에 사용한다. 모든 프론트엔드 TASK에는 변경 파일과 검증 결과 기록 조건이 있으며, TASK-038의 기록 조건은 표에 별도로 적었다.

루트 HANDOFF의 미완료 항목은 의사결정 인덱스 확인, 월별 로그 누적, 보드 관리다. 인덱스와 2026년 7월 로그의 연결을 확인했다. 첫 개발 TASK는 지정되어 있지 않다. 프론트엔드에서는 선행 작업이 없는 TASK-030이 첫 로컬 후보이고, 별도로 TASK-027 실기기 QA가 남아 있다.

| TASK | 우선순위 및 선행 작업 | 완료 조건 요약 | 검증 경계 |
| --- | --- | --- | --- |
| [030 공통 API 타입](../docs/task/TASK-030-frontend-common-api-types.md) | 높음 · 없음 | 화면 직접 API 호출 없음, 공통 응답과 API 명세 일치, TypeScript 문제 해결 또는 기록, 변경·검증 기록 | 로컬 계약·호출 계층·타입 점검 |
| [031 인증](../docs/task/TASK-031-frontend-auth-flow.md) | 높음 · 030 | Google 인증 검증 또는 차단 기록, 세션 복구, 화면 직접 API 호출 없음 | 로컬 상태·계층 검토. 실제 OAuth, 앱 복귀, 세션 및 users/me에는 테스트 환경과 사용자 조치 필요 |
| [032 피드](../docs/task/TASK-032-frontend-route-feed.md) | 높음 · 030, 031 | Service/Hook 로드, 페이지네이션 검증 또는 기록, 화면 직접 API 호출 없음 | 타입·계층·기존 백엔드 테스트는 로컬. 실제 응답 대조는 승인된 개발 API 필요 |
| [033 상세](../docs/task/TASK-033-frontend-route-detail.md) | 높음 · 030, 032 | Service/Hook 로드, PRIVATE·무권한 처리, 로딩·빈 상태·오류 확인 | 백엔드 정책 테스트는 로컬. 지도와 실제 권한 시나리오는 환경과 테스트 데이터 필요 |
| [034 러닝 기록](../docs/task/TASK-034-frontend-running-record.md) | 높음 · 030, 031 | 지원 환경의 시작·종료, GPS 필터 유지, 화면 직접 API 호출 없음 | payload·필터 검토 및 API 테스트는 로컬. GPS·위치 권한·실시간 지표는 실기기 QA |
| [035 프로필 및 내 경로](../docs/task/TASK-035-frontend-profile.md) | 중간 · 030, 031 | Service/Hook 로드, 기존 인증 세션 규칙 준수 | 계층·백엔드 테스트는 로컬. 실제 users/me와 내 경로는 테스트 세션 필요 |
| [036 북마크](../docs/task/TASK-036-frontend-bookmark.md) | 중간 · 030, 031, 033 | 중복 요청 없이 생성·취소 반영, 내 북마크 목록 확인 | 호출 검토·백엔드 테스트는 로컬. 실제 상태·목록은 테스트 계정과 쓰기 가능한 개발 데이터 필요 |
| [037 공통 화면 상태](../docs/task/TASK-037-frontend-common-states.md) | 중간 · 030 | 로딩·빈 상태·오류 처리 및 기존 디자인 규칙 준수 | 코드·타입은 로컬. 렌더링 확인에는 지원 런타임과 시나리오 필요 |
| [038 통합 QA](../docs/task/TASK-038-frontend-integration-qa.md) | 높음 · 030~037 모두 | 전체 흐름 검증 또는 차단 기록, 명령·결과·기기 이슈 기록, 보드와 상세 HANDOFF 갱신 | 로컬 자동 점검 가능. 통합 흐름은 개발 환경, OAuth, Android 실기기 필요 |
| [026 프론트·백엔드 통합](../docs/task/TASK-026-frontend-backend-integration.md) → [027 Android 회귀](../docs/task/TASK-027-mobile-manual-qa-regression.md) | 문서 우선순위 미지정 · 027의 선행은 026 | 026은 실기기 핵심 흐름·OAuth 이후 users/me·기록 API·오류 처리. 027은 Android 핵심 흐름 무중단, 실패 항목 기록, 028의 검증 기준선 확보 | 로컬 자동 점검의 과거 결과가 있다. 026 실기기 항목은 027에 이관됐다. 기기·OAuth·지도·위치 권한·LAN 및 개발 데이터가 준비될 때까지 실기기 후보는 실행 관점에서 BLOCKED |

보드 기준으로 030~034는 준비, 035~038은 대기다. 035~038의 TASK 헤더에는 ready가 표시되어 있으므로 일정 판단에는 보드 분류를 사용한다. TASK-018의 정적 검토와 TASK-019의 유사 경로·이전 기록 검증은 기존 QA 참조다. TASK-027의 댓글·유사 경로·기록 이력은 기존 화면 회귀 확인이며, TASK-032·033의 제외 범위에 속하는 구현은 후보에 추가하지 않는다.

참조: [상세 HANDOFF](../docs/HANDOFF.md), [MVP 수동 체크리스트](../docs/test/manual-mvp-checklist.md), [로컬 개발 이슈](../docs/issue/ISSUE-001-local-development.md).
