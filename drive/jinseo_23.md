# Issue #23 완료 보고 — 일반 탈출구 사전 상호작용 활성화 및 탈출 경보음·소음 발생

- **담당자**: `jinseojang0903`
- **대상 이슈**: #23
- **적용 대상**:
  - `ReplicatedStorage.Shared.Definitions.Config`
  - `ReplicatedStorage.Shared.Definitions.SoundLibrary`
  - `ServerScriptService.Server.Services.RaidService`
  - `StarterPlayer.StarterPlayerScripts.Client.Controllers.AudioController`
  - `StarterPlayer.StarterPlayerScripts.Client.Controllers.HUDController`

## 작업 내용

1. **일반/특수 탈출구 구분 플래그 및 경보 밸런스 추가 (`Config`)**
   - `Config.Extracts` 각 항목에 `requiresActivation: boolean` 추가:
     - 일반 탈출구(`Always`: `E1 선착장`, `JT-1 배수로 출구`, `JT-2 고철 하치장`) → `requiresActivation = true`
     - 특수 탈출구(`Lever` E2 크레인, `Key` E3 지하 터널, `Helicopter` E4 구조 헬기) → `requiresActivation = false` (기존 전용 기믹 유지)
   - `Config.Raid` 상수 추가: `ExtractActivateHold = 2.5초`, `ExtractActiveWindow = 45초`, `ExtractAlarmNoise = { loudness = 85, radius = 190, pulseInterval = 3.5, pulseLoudness = 65, pulseRadius = 140 }`.

2. **탈출 경보음 음원 등록 및 3D `AudioEmitter` 재생 (`SoundLibrary`, `AudioController`)**
   - Roblox 공식 라이선스 무료 `ProSoundEffects` 경보 음원 2종을 `SoundLibrary`에 등록·사전 로드(`PreloadAsync`):
     - `ExtractAlarm`: `rbxassetid://9118805558` (클랙슨 경보, 감쇠 24~240 스터드)
     - `ExtractSiren`: `rbxassetid://9119162409` (사이렌 블랫, 감쇠 20~220 스터드)
   - `AudioController:PlaySet`에 `maxDuration` 옵션 추가 및 `StateController.RaidEvent` 구독(`extractAlarm`, `extractPulse`, `lever`)으로 탈출구 3D 위치에서 실제 경보음이 울리도록 연동.

3. **사전 상호작용 비상 신호기·소음·게이지 리셋 로직 (`RaidService`)**
   - 일반 탈출구(`requiresActivation = true`) 3곳에 눈높이 비상 신호기 포스트(`ExtractBeaconPost` + `ExtractBeaconHead` + `PointLight`) 및 `ExtractActivatePrompt`(`[F] 탈출 신호 활성화`, `HoldDuration = 2.5초`, `MaxActivationDistance = 14`) 자동 설치.
   - 활성화 전 진입 시 `ExtractProgress`가 오르지 않고 `ExtractBlocked = "[F] 탈출 신호를 활성화해야 합니다 (경보 소음 발생)"` 표시.
   - 홀드 완료 시 신호기 적색 대기 → 녹색 경광등 전환, `NoiseService:Emit(85, 190)` 광역 소음 전파(주변 감염체 어그로 + 생존자 나침반 `NoiseCue`), `RaidEvent("extractAlarm")` 브로드캐스트, 탈출 게이지 카운트다운 시작.
   - 탈출 게이지 진행 중 3.5초 주기로 `extractPulse` 경보 펄스 소음(`65, 140`) 추가 발산.
   - 탈출 구역 이탈 시 `ExtractProgress` 즉시 초기화 + `"탈출 구역을 벗어나 게이지가 초기화되었습니다."` 경고 알림. 활성화 창(45초) 만료 또는 신규 레이드 세션 시작(`startZoneSession`) 시 신호기·프롬프트 자동 리셋.

4. **HUD 안내 및 경보 배너 연동 (`HUDController`)**
   - `extractAlarm` 이벤트 수신 시 상단 적색 경보 배너(`"{이름} 탈출 경보 가동! 주변 감염체가 몰려듭니다"`) 출력.
   - 탈출 진행 바에 남은 초 표시(`탈출 중... XX% (X초)`) 및 튜토리얼 탈출 목표 문구 최신화.

## 검증 결과

- **탈출구 분리 적용**: 일반 3곳(`E1`, `JT-1`, `JT-2`)만 `ExtractActivatePrompt` 부착, 특수 3곳(`E2 Lever`, `E3 Key`, `E4 Helicopter`) 미부착 확인.
- **라이브 플레이테스트**:
  - 활성화 전 `E1` 진입: `ExtractProgress = nil`, `ExtractBlocked = "[F] 탈출 신호를 활성화해야 합니다 (경보 소음 발생)"` 및 비상 신호기 적색 대기 + `[F] 탈출 신호 활성화` 프롬프트 확인.
  - 2.5초 홀드 완료 즉시: 신호기 녹색 전환(`RGB 92,214,128`), `Noise = 85`, 3D 경보음 2종(`9118805558`·`9119162409`) `IsReady=true, IsPlaying=true` 재생, 35스터드 밖 감염체 `D143` 상태 `Idle → Investigate` 반응, 상단 경보 배너 및 `탈출 중... 10% (9초)` 게이지 확인.
  - 구역 이탈 시 `ExtractProgress = 0.10 → nil` 즉시 초기화 확인, 체류 완료 시 `RaidExtracted` 정상 귀환 확인.
  - 서버·클라이언트 콘솔 오류 **0건**.
- **클라우드 저장**: Roblox Studio `홀로 하버 (placeId: 112807190144286)` **버전 412** 저장 완료.
