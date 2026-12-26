# #34 작업 완료 기록

- 작성자: byeongju2911
- 완료일: 2026-12-26

## 1. 작업 요약
- **우편함 옆 자유 배치 구역 신규 배치** (`Shared.Definitions.Lobby`, `Shared.Definitions.Plots`, `Server.Services.LobbyService`, `Client.Controllers.HideoutController`):
  - `placement` 지점(`model = "None"`)을 우편함(`(-8, 0.4, -20)`) 반대편인 `(-15.5, 0.4, -20)`에 배치해 컴퓨터 소품 없이 바닥 열린 사각선 + 중앙 정렬 `BUILD` 코드 + `[F] 배치 모드` 프롬프트로 구성
- **로비 좌측 HUD 정리 · 설정 클릭 버그 수정 · 전용 파티 화면 추가** (`Client.Controllers.HideoutController`, `Client.UI.Screens.Party`):
  - 좌측 HUD에서 `의뢰` · `내 부지` · `자유 배치` 버튼 제거 및 `[M] 설정` 버튼 `self == nil` 클릭 무반응 버그 수정(`HideoutController:ToggleSettings()`)
  - `[P] 파티` 버튼 및 전용 파티 관리 화면(`Screens.Party` — 현재 파티 명단, 준비/파티 나가기, 같은 로비 생존자·온라인 친구 초대) 추가
- **내 부지 · 파티원 부지 입구 마커 및 설정 토글 추가** (`Client.Controllers.PlotController`, `Client.Controllers.TouchHudController`, `Server.Services.PlayerDataService`, `Server.Services.HideoutService`, `Client.UI.Screens.Settings`):
  - 내 부지(주황) 및 파티원 부지(초록) 정면 입구(`z = -Plots.Half`) 기준 3D 마커(`BillboardGui` + 수직 네온 빛 기둥 + 입구 거리 `m`) 추가
  - `[M] 설정 → 화면` 탭에 `부지 위치 표시` ON/OFF 토글(`plotMarker`) 추가 및 저장 연동
- **자유 배치 시간당 수익 복구 · 땅 위 경고 및 설치 경계선 정비** (`Server.Services.HideoutService`, `Server.Services.PlotService`, `Shared.Util.PlacementRules`, `Client.Controllers.PlacementController`):
  - `HideoutService:galleryRates`에 `data.plot.placed` 진열품의 시간당 수익·탈출 보너스·테마 세트 보너스 합산, 배치/회수 시 정산 및 타이머 시작, 내 부지 내 `CollectGallery` 허용, 자유 배치 진열품 `F` 수익 수령 프롬프트 추가
  - 땅 위 배치 불가 시에도 빨간 네온 바닥 패드 + 3D 경고 문구 + 클릭 경고 표시
  - `Plots.PlaceBounds`를 `(-27.2..27.2, -18.0..27.2)`로 조정하고 `mail`/`placement` 금지 구역을 `maxZ = -18.2`로 제한해 앞쪽 경계선을 우편함 뒤로 이동 및 우편함 바로 뒤부터 설치 허용
- **파티원 체력바 HUD · 일일 의뢰 · 공용 버튼 및 닫기 키캡 정비** (`Client.Controllers.HUDController`, `Client.Controllers.HideoutController`, `Client.Controllers.InventoryController`, `Client.UI.UI`, `Client.UI.StationScreen`):
  - 파티 가입 시 로비/레이드 우하단 일일 의뢰 바로 위쪽에 파티원 이름 + 실시간 체력바 표시
  - 레이드 일일 의뢰 트래커 너비(`276px`)·글자 크기(`13px`)·자동 줄바꿈 개선, 로비 일일 의뢰 헤더 `일일 의뢰`로 간소화, 인벤토리/설정 `Tab / I` 문구에서 `I` 제거
  - 공용 버튼(`Ghost`/`Secondary`/`Danger`) 시인성 강화 및 `StationScreen` `닫기 [Q]` 키캡을 버튼 테두리 안쪽으로 정렬

## 2. 완료 기준 검증 결과
- [x] 우편함 옆 `BUILD` 구역으로 자유 배치 진입 및 우편함 뒤(`-8, -16.5`) 배치 허용 / 경계 앞(`-8, -19.0`) 차단·경고·수익 계산(`trophy_clock` 20 CR/h) 정상 확인
- [x] 좌측 HUD `[M] 설정`, `[P] 파티` 표시·클릭 및 내 부지/파티원 부지 입구 마커(`distToEntrance = 0.00`)·설정 토글 정상 확인
- [x] 로비/레이드 파티원 체력바(`aboveQuest = true`), 일일 의뢰 트래커(`width = 276`), 인벤토리 `Tab` 문구, 공용 버튼·`닫기 [Q]` 정렬 및 Play 테스트 콘솔 오류 0건 확인
- [x] `Assignees`에 `byeongju2911` 등록 및 `drive/byeongju2911_34.md`를 `main`에 push 완료

## 3. 참고 및 후속 사항
- 배치 모드 `Plots.PlaceBounds` 앞쪽 경계는 우편함 바로 뒤 `z = -18.0` 기준입니다.
- 파티원 부지 마커는 `PartyRoster`와 각 부지 `OwnerUserId`를 매칭하며, `[M] 설정 → 화면 → 부지 위치 표시`에서 ON/OFF 가능합니다.
