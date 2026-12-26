# #32 작업 완료 기록

- 작성자: byeongju2911
- 완료일: 2026-12-25 (2인 방문 설정 검증: 2026-12-26)

## 1. 작업 요약
### 설정 UI · 기본값 · 감도/볼륨 연동
- `StarterPlayer.StarterPlayerScripts.Client.UI.Screens.Settings`
  - 슬라이더 클릭·드래그 판정 영역을 `2px` → `28px` 높이 히트 영역으로 확장, 트랙 `4px` / 손잡이 `14×22`로 조작감 개선
  - 마우스 감도(`0.05 ~ 3.00`, `0.01` 단위) 및 전체 음량(`0 ~ 100%`, `1%` 단위) 우측에 직접 입력 가능한 숫자 `TextBox` 추가
  - 토글 우측 `"켜짐"`/`"꺼짐"` 글씨 제거 및 스위치 우측 정렬
  - 왼쪽 탭(`Tabs`)과 오른쪽 설정 영역(`Rows`) 사이 `1px` 세로 구분선 및 오른쪽 영역 `C.HullRaised` 배경 패널 분리 적용
  - 키 배치표(`KEYMAP`)에 누락된 유저 단축키 반영 (`의뢰: L`, `자유 배치: B`, `내 부지 이동: H`, `파티·휴전 수락/거절: Y·N`, `배치물·진열품 회수: R`, `화면 닫기: Q / Tab`)
- `StarterPlayer.StarterPlayerScripts.Client.UI.StationScreen`
  - 설정 화면(`station.id == "settings"`) 열람 시 머리줄의 `CR | TOKEN` 재화 표시 숨김
- `ServerScriptService.Server.Services.PlayerDataService` · `HideoutService`
  - 신규 유저 기본값 변경: `volume = 0.5` (50%), `sensitivity = 1.0`
  - `saveSettings` 감도 허용 범위를 `0.05 ~ 3.0`으로 확장
- `StarterPlayer.StarterPlayerScripts.Client.Controllers.CameraController` · `GunAudioController` · `InfectedFxController` · `AudioController`
  - `UserInputService.MouseDeltaSensitivity`에 `sensitivity(0.05 ~ 3.0)` 즉시 반영
  - `전체 음량`을 총기 사격음(`HH_Gunfire`), 감염체 소리(`Infected`), 근접 타격음(`AudioController`), 환경음(`EnvironmentController`)에 모두 실시간 반영

### 추가 변경 사항 (로비 HUD 통합 · 긴급 탈출 · 방문 설정 UI)
- `StarterPlayer.StarterPlayerScripts.Client.Controllers.HideoutController` · `PlacementController`
  - 로비 좌측 세로 통합 퀵 버튼 컬럼(`LeftDock`)에 `[L] 의뢰`(+ 미수령 배지), `[B] 자유 배치 ↔ [H] 내 부지`(장소 연동 동일 위치), `[M] 설정` 3개 버튼을 동일 디자인으로 통합
  - `L` 키 의뢰 단축키 바인딩 추가 (`TrailerMode`의 `J` 키와 충돌 방지)
- `ServerScriptService.Server.Services.PlotService` · `Screens/Settings`
  - 로비 전용 **긴급 탈출(`LobbyUnstuck`, 5초 쿨타임)** 액션 및 설정(조작 탭) 버튼 추가 (레이드 중 비활성)
  - `내 부지 → 방문 설정` 헤더에서 `PLOT 01` 문구 제거, 3줄 정책 목록을 `방문 허용` 1줄 + `[ 전체 공개 | 친구만 | 잠금 ]` 3칸 세그먼트 버튼으로 간소화, 방문자 목록 헤더에 `새로고침` 버튼 통합

## 2. 완료 기준 검증 결과
- [x] 설정 화면 슬라이더 28px 히트 영역 및 숫자 직접 입력, 토글 글씨 제거, 설정 머리줄 CR/TOKEN 숨김, 좌/우 영역 분리 확인
- [x] 신규 유저 최초 접속 시 `volume = 0.5` (50%), `sensitivity = 1.0` 확인
- [x] `SaveSettings({ sensitivity = 2.35, volume = 0.25 })` 호출 시 `MouseDeltaSensitivity = 2.35`, `HH_Gunfire.Volume = 0.25`, `Infected.Volume = 0.25` 즉시 반영 확인
- [x] 좌측 세로 통합 3버튼(`LeftDock`, `[L] 의뢰`) 및 `LobbyUnstuck` 안전 이동·5초 쿨타임 동작 확인 (콘솔 에러 0건)
- [x] **2인 방문 설정 실테스트 (2026-12-26 Local Server)**: `Player1`이 방문 설정을 `잠금(locked)`으로 변경 즉시 부지 1 안에 있던 `Player2`가 부지 밖(`currentPlot = nil`)으로 자동 퇴출됨을 확인
- [x] 작업 시작 전 Assignees(`byeongju2911`) 등록 및 완료 후 `drive/byeongju2911_32.md` main 업로드

## 3. 참고 및 후속 사항
- 설정 단축키는 기존 `[M]` 유지, 의뢰 단축키는 `[L]`로 설정해 키 배치표에도 반영했습니다.
