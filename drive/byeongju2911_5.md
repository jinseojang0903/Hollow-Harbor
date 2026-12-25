# #5 작업 완료 기록

- 작성자: byeongju2911
- 완료일: 2026-12-25

## 1. 작업 요약
- `ServerScriptService.Server.Services.PlayerDataService`
  - `data.quests` 스키마·템플릿에 `dailyResetAt`, `weeklyResetAt` 타임스탬프 필드 추가
- `ServerScriptService.Server.Services.QuestService`
  - KST(UTC+9) 00:00 기준 일일·주간(월요일 00:00) epoch 및 다음 리셋 타임스탬프 계산·저장
  - 접속(`PlayerDataService.Loaded`), 레이드→로비(`Mode == "Hideout"`) 전환, 30초 주기 백그라운드 체크, 액션/진행도 진입 시 `QuestService:Ensure` 자동 갱신
  - 레이드 중 진행도 갱신 시 실시간 `StateSync` 및 진행/완료 알림(`Net.notify`) 전송
  - 원클릭 일괄 보상 수령 액션 `QuestClaimAll` 추가, `QuestClaim`/`QuestClaimAll`에 로비 모드(`Hideout`) 검증 · 재진입 락(`claiming`) · 지급 전 `claimed = true` 선마킹 및 즉시 저장(`PlayerDataService:Save`)으로 중복 수령 차단
- `ServerScriptService.Server.Services.StateSyncService`
  - `quests` 스냅샷에 `dailyResetAt`, `weeklyResetAt` 포함
- `StarterPlayer.StarterPlayerScripts.Client.UI.Screens.Quests`
  - KST 00:00 갱신 안내 및 실시간 일일 리셋 카운트다운(`일일 갱신 HH:MM:SS`) 표시
  - 목록 상단에 원클릭 `모두 받기 (N)` 버튼(`QuestClaimAll`) 추가 및 리셋 직후 선택 의뢰 자동 보정
- `StarterPlayer.StarterPlayerScripts.Client.Controllers.HideoutController`
  - 로비 HUD 우상단에 클릭 가능한 `의뢰` 퀵 버튼 및 수령 가능 건수 원형 알림 배지(`N`) 추가
- `StarterPlayer.StarterPlayerScripts.Client.Controllers.HUDController`
  - 레이드 HUD 우하단 무기 패널(`WeaponPanel`) 바로 위에 실시간 일일 의뢰 진행도 트래커(`QuestTracker`, 224px 폭, 터치·튜토리얼 시 자동 숨김) 추가

## 2. 완료 기준 검증 결과
- [x] 일일 리셋 시간 경과 시 기존 일일 퀘스트가 새 목록으로 교체됨 (KST `2026-12-26 00:00:00` / 주간 월요일 `2026-12-28 00:00:00` 저장 확인 및 `23:59:59 → 00:00:00` 경계 교체 시뮬레이션 통과)
- [x] 보상 수령 시 중복 수령이 불가능하며 창고/재화에 정확히 반영됨 (FIR 항생제 납품 후 `QuestClaimAll` 호출 시 크레딧 `1500 → 2400`, XP `+200`, 평판 `agnes +6`, 창고 `2 → 1` 반영 확인 및 `QuestClaim`/`QuestClaimAll` 재호출 모두 `ok=false` 차단 확인)
- [x] 로비 HUD `의뢰` 버튼 알림 배지 표시/숨김 및 레이드 HUD 우하단 `QuestTracker` 생성·실시간 표시 확인, 서버·클라이언트 스크립트 에러 0건
- [x] 작업 시작 전 Assignees(`byeongju2911`) 등록 및 완료 후 `drive/byeongju2911_5.md` main 업로드

## 3. 참고 및 후속 사항
- 일일·주간 의뢰 리셋 기준은 KST(UTC+9) 00:00으로 통일되어 있습니다.
- 모바일 터치 레이아웃에서는 우하단 터치 버튼 군과 겹치지 않도록 `QuestTracker`가 자동으로 숨겨집니다.
