# #16 작업 완료 기록

- 작성자: byeongju2911
- 완료일: 2026-12-25 (2인 최종 검증 완료: 2026-12-26)

## 1. 작업 요약
- `ReplicatedStorage.Shared.Definitions.Config`
  - `Config.Raid`에 `MatchmakingWait = 30`(최대 대기 30초), `JoinWindow = 60`(세션 시작 후 60초 후발 합류 허용) 상수 추가
- `ServerScriptService.Server.Services.RaidService`
  - 구역별 **30초 매치메이킹 대기 큐(`MatchQueue`)** 추가: 정원(`MaxPlayers`) 도달 시 즉시 출발, 30초 만료 시 1인이어도 단독 출발, 매칭 취소 액션 `CancelDeploy` 및 퇴장 시 자동 이탈 처리
  - **시작 후 60초(`JoinWindow`) 후발 합류 및 60초 경과 시 새 세션 분리**: `joinableSession()` 판정 + `allZoneSessions` 다중 세션 유지로 60초 경과 후 출격자는 별도의 새 `ZoneSession`으로 분리
  - **후발 합류 안전 스폰**: `chooseSpawn()`에서 해당 구역의 모든 활성 세션 생존자 및 대기 도착 지점과 최소 `60 studs`(`SpawnMinSeparation`) 이상 떨어진 스폰 우선 배정
  - **빈 세션 조기 삭제 방지**: `flushQueue`로 새 `ZoneSession` 생성 직후 `prefetchStream`/도착 대기 중 `tick()`이 빈 세션으로 오판해 조기 삭제(`zoneSessions[zone] = nil`)하지 않도록 유예 조건(대기 중 `arrival` 존재 또는 생성 5초 미만) 추가
  - 매치메이킹 대기 상태 Attribute(`MatchZone`, `MatchZoneName`, `MatchEndsAt`, `MatchPlayers`, `MatchMax`) 실시간 복제
- `StarterPlayer.StarterPlayerScripts.Client.Controllers.HideoutController` · `Screens/Deploy`
  - 로비 상단 중앙에 매치메이킹 대기 배너(`MatchBanner`: 구역명 · 실시간 카운트다운 · 매칭 인원 `N/24` · `취소` 버튼) 추가
  - `Screens/Deploy`에 60초 이내 즉시 합류 안내 및 대기 중 `매칭 취소` 버튼 연동

## 2. 완료 기준 검증 결과 (1인 + 2인 Local Server ALL PASS)
- [x] **혼자 출격 시 30초 대기 후 단독 출발**: `Deploy("Dock")` → 매칭 배너 표시 · `CancelDeploy` 즉시 취소 · 재출격 후 `30.5초` 경과 시 단독 레이드(`Mode = Raid`, `Zone = Dock`) 시작 확인
- [x] **2인 동시 매칭 & 동시 출발**: `Player2(1/24)` → `Player1(2/24)` 동일 카운트다운 공유 → 30초 만료 동시 출발 → 동일 세션(`RaidEndsAt` 일치) · **`100.0 studs`** 안전 스폰 배정 확인
- [x] **60초 이내 후발 합류 + 안전 스폰**: `Player2` 단독 출발 직후 `Player1` 출격 → 대기 없이 **`0.26초` 만에 동일 세션(`RaidEndsAt = 1798257607.37`) 즉시 합류**, 두 생존자 간 스폰 거리 **`423.6 studs`** 확인
- [x] **60초 경과 후 새 세션 분리**: 60초 경과 시 `ZoneStatus.Dock.joinable = false` 전환 및 `Player1` 출격 시 기존 세션이 아닌 **새 30초 매칭 큐(새 세션)로 분리** 확인 (콘솔 에러 0건)
- [x] 작업 시작 전 Assignees(`byeongju2911`) 등록 및 완료 후 `drive/byeongju2911_16.md` main 업로드

## 3. 참고 및 후속 사항
- 매치메이킹 시작/취소 시 불필요한 토스트 팝업 없이 상단 중앙 배너로만 상태를 표시합니다.
