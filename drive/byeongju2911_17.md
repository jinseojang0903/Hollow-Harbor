# #17 작업 완료 기록 — 베이스캠프(개인 부지) 층 수 증축 및 치장 확장

- **이슈 번호**: #17
- **작성자**: `byeongju2911`
- **완료일**: 2026-12-23 (2인 방문자 동기화 검증: 2026-12-26)

## 1. 작업 요약

### 핵심 구현
- **베이스캠프 하우스 3단계 증축 (`Lv.1 → Lv.2 → Lv.3`)**:
  - `Lv.1` 소형 컨테이너 하우스(`30×12`, 1층, 배치 한도 `10개` / `14pt`) → `Lv.2` 중형 2층 확장 하우스(`38×20`, 2층+테라스, `22개` / `30pt`) → `Lv.3` 대형 2층 항구 아지트(`44×28`, 2층+발코니+박공 지붕, `40개` / `54pt`).
  - 내부 정문 쪽 시작 계단(벽 밀착, 난간 제거), 낡은 컨테이너(`CorrodedMetal` + 3D 리브 + `WoodPlanks` 내벽), 내부에서 보이는 창문(`SmoothPlastic`, `Reflectance = 0` 반사 완화), Lv.3 앞/뒤 박공 벽 마감.
  - **무료 과거 단계 전환(`SetHouseLevel`)**: 해금한 `1..Lv` 사이를 무료로 자유 전환 가능.
  - **즉시 증축 독립 진행**: 소요 시간이 `0`인 집 증축(`floor`)은 다른 시간 소요 시설이 건설 중이어도 타이머를 덮어쓰지 않고 즉시 업그레이드 가능.
  - **겹침 가구 자동 회수 동의**: 증축/단계 전환 시 새 외벽·계단·기둥과 겹치는 배치물이 있으면 목록을 안내하고, 사용자 동의(`confirmRecall = true`) 시 창고로 자동 회수.
- **자유 배치 · 회수 시스템 (`PlacementRules`, `PlacementController`, `PlotInterior`, `HideoutService`)**:
  - 위치·높이 자유(0.1 stud 양자화) + 90° 회전, 개수·부하 예산(`loadBudget`)·경계·금지 구역(출입구·시설·계단·외벽)·가구 간 충돌 공용 검증.
  - Hollow Harbor UI 테마(`Client.UI.UI` / `Theme`)에 맞춘 탭형 배치 UI(`설치` / `회수 [X]` 동적 `[X]` 표시, `닫기 [Q]`, `[B]` 진입).
  - 빈손 시작 + 재클릭 선택 해제, `TrophyModels.build` 실물 실루엣 프리뷰, `R` 90° 회전(배치 중 우선 바인딩), `Shift + 마우스 휠` 높이 조절(카메라 줌 Sink + 마우스 휠 아이콘), 공중 배치 시 수직 바닥 기준선·투영 패드 표시, 최외곽 배치 가능 경계(`Plots.PlaceBounds`) 표시.
- **부지 및 로비 정비**:
  - 개인 부지 울타리 대신 바닥 경계선 + 모서리 볼라드 + 소형 마당 우체통 배치, 기본 시설 위치 정리(겹침 0건).
  - 공용 로비 외곽 투명 경계벽(24분할, `Lobby.Plaza.Boundary`) 추가.
  - `GalleryPicker`의 구 슬롯형 층 치장 데드 코드 정리.

### 수정/신규 스크립트 (Roblox Studio Team Create)
- **신규 (2개)**:
  - `ReplicatedStorage.Shared.Util.PlacementRules`
  - `StarterPlayer.StarterPlayerScripts.Client.Controllers.PlacementController`
- **수정 (12개)**:
  - `ReplicatedStorage.Shared.Definitions.Plots`, `Hideout`, `Lobby`
  - `ServerScriptService.Server.Services.PlayerDataService` (`SCHEMA_VERSION = 5`), `StateSyncService`, `HideoutService`, `PlotService` (`LAYOUT_VERSION = 3`), `LobbyService`
  - `StarterPlayer.StarterPlayerScripts.Client.World.PlotInterior`, `Controllers.HideoutController`, `UI.Screens.Facility`, `UI.Screens.GalleryPicker`

## 2. 완료 기준 검증 결과
- [x] **증축 및 구조 검증 (Studio Play)**: `Lv.1 → Lv.2 → Lv.3` 증축, 무료 단계 전환(`Lv.2 → Lv.1`), 겹침 가구 자동 회수 동의, 타 시설 건설 중 `floor` 즉시 증축 독립 실행 확인.
- [x] **구조 무결성 검증**: 내부 창문 10곳 개방 확인, `Lv.2`/`Lv.3` 계단 막힘 및 벽 틈새 `0`, `Lv.3` 앞/뒤 박공 마감 확인, `WindowGlass` `SmoothPlastic`/`Reflectance = 0` 확인.
- [x] **자유 배치 · 회수 UX 검증**: `[B]` 진입, `[Q]` 닫기, `[X]` 탭 전환 및 동적 표시, 빈손 시작/재클릭 해제, 실물 실루엣 프리뷰, `R` 90° 회전, `Shift + 휠` 높이 조절 및 바닥 기준선(`HH_PlaceDropLine`/`Pad`/`Dot`), 최외곽 배치 가능 경계(`HH_PlaceBounds`) 표시·정리, 콘솔 오류 0건 확인.
- [x] **2인 세션 방문자 동기화 실테스트 (2026-12-26 Local Server)**: `Player1`(부지 1 주인)이 `trophy_clock`(벽걸이 시계) 자유 배치(`p56639_1`) 시 방문자 `Player2` 클라이언트의 `HH_PlotInteriors`에서 배치 가구가 실시간 렌더링·동기화됨을 확인.
- [ ] **실제 라이브 서버 재접속 영속성 실테스트**: Studio는 `ProfileStore.Mock` 환경이므로 실제 배포 환경 검증은 후속 이슈 **#30**에서 함께 확인.

## 3. 참고 및 후속 사항
- 현재 자유 배치 허용 품목은 기존 트로피 9종(`PlacementRules.isPlaceable`)이며, 일반 가구 추가 및 정수기(Water Purifier) 활용 방안은 후속 이슈 **#30**에서 이어서 진행합니다.
- 외형 스타일 테이블(`Plots.Styles`)이 좌표와 분리되어 있어 추후 은신처 외형 스킨 추가 시 구조 변경 없이 색상·재질만 확장할 수 있습니다.
