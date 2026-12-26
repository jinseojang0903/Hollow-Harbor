# #13 [Analytics] 핵심 KPI(퍼널·경제·레이드 생존율) 이벤트 발화 검증 완료 보고

- **이슈**: [#13](https://github.com/jinseojang0903/Hollow-Harbor/issues/13)
- **작업자**: 장진서 (`jinseojang0903`)
- **완료일**: 2026-12-26
- **대상 플레이스**: Hollow Harbor (`placeId: 112807190144286`, Roblox Cloud **version 506** 저장 완료)

---

## 1. 작업 요약

로블록스 Creator Dashboard Analytics의 온보딩 퍼널, 가상 재화 경제(Source/Sink), 맵별 레이드 생존율 및 사망 원인 CustomEvent가 중복·누락 없이 정확히 집계되도록 서버 텔레메트리 파이프라인을 전수 점검하고 보완했습니다.

### A. Onboarding 6단계 1회 멱등 발화 중앙화
- **발견된 문제**:
  - `HideoutService`에서 `FirstUpgrade`가 중복 방지 없이 모든 시설 업그레이드·증축 시 반복 호출됨
  - `RaidService`의 `FirstRaid`/`FirstExtract`가 `data.onboarding`에 기록되지 않아 `TutorialService`와 중복 관리 기준이 이원화됨
- **조치**:
  - `TelemetryService:Onboarding(player, step, customFields?)` 내부에서 `PlayerData.onboarding[step]` 확인·기록(`os.time()`) 및 `MarkChanged`를 중앙 처리하여 6단계(`Joined` → `TutorialStarted` → `TutorialCompleted` → `FirstRaid` → `FirstExtract` → `FirstUpgrade`) 모두 계정당 정확히 1회만 발화하도록 통일
  - `TutorialService.recordOnce`를 `TelemetryService:Onboarding` 단일 호출로 통합
  - `PlayerDataService.migrate`에 `data.onboarding` 비테이블 손상 방어 추가

### B. Economy (Source / Sink) 누락·오류 전수 보완
모든 서버 서비스의 `data.credits`, `data.tokens` 증감 경로를 전수 대조하여 누락 및 오류 구간을 보완했습니다.
- **`HideoutService` (`craft`)**: 작업대 제작 크레딧 차감 시 `Economy("Sink", "Credits", ..., "Gameplay", "craft_<recipeId>")` 추가
- **`RaidService` (`EndRaid`)**: 레이드 탈출 시 전리품 진열 보너스 지급에 `Economy("Source", "Credits", ..., "Gameplay", "raid_gallery_bonus")` 추가
- **`StashService` (`claimMail` / `Mail` 초과 자동 수령)**: 우편함 크레딧 수령(플리마켓 판매 대금 포함) 시 `Economy("Source", "Credits", ..., "Shop" | "Gameplay", "flea_sale" | "mail_<kind>")` 추가
- **`MonetizationService` (`processReceipt` / `PromptGamePassPurchaseFinished`)**:
  - 토큰 팩 구매 시 누락되어 있던 `Economy("Source", "HarborTokens", g.tokens, data.tokens, "IAP", product.key)` 추가
  - 가상 재화가 아닌 `"Robux"`를 잔액 `0`으로 기록하던 오류 제거 → `IAPPurchase` / `GamePassPurchased` CustomEvent(`CustomField01`)로 전환
- **`FleaService` (`buy`)**: `negative_credit_guard` 발동 시에도 실제 차감액(`paid`)이 기록되도록 정합성 보완
- 모든 Economy 이벤트가 Roblox 표준 `Enum.AnalyticsEconomyTransactionType`(`IAP`, `Shop`, `Gameplay`) 및 2개 가상 재화(`Credits`, `HarborTokens`) 규격을 준수하도록 정비

### C. 레이드 맵별 생존율 및 사망 원인 CustomEvent 추가
- **`HealthService` / `StatusService`**: `LastDamageSource`(`PvP` / `Infected` / `Environment` / `Status` / `Dev`) 속성 추적 추가 및 낙하·포자 피해 시 잔류 `LastAttacker` 정리(출혈은 직전 가해 출처 유지)
- **`TelemetryService`**: `Enum.AnalyticsCustomFieldKeys`(`CustomField01`~`03`) 정규화(`sanitizeCustomFields`), 구조화 로그(`Economy`/`Custom`), Studio 전용 검증 이벤트 버퍼(`DevGetEvents`/`DevClearEvents`, 라이브 차단) 추가
- **`RaidService:EndRaid`**:
  - 서버 종료(`reason == "shutdown"`)는 생존율/손실 KPI에서 제외하고 `RaidShutdown` 운영 로그만 기록
  - `RaidSurvival`: 생존=`1`, 손실=`0` (`CustomField01="Zone - <zone>"`, `CustomField02="Outcome - Extracted|Infected|PvP|Timeout|Left|Environment|Status|Other"`) → Creator Dashboard 평균값이 곧 맵별 생존율
  - `RaidDeathCause`: 손실 시 사망 원인 세분화 (`CustomField01="Zone - <zone>"`, `CustomField02="Cause - <category>"`, `CustomField03="Detail - <detail>"`)
  - 기존 `RaidExtracted` / `RaidLost`에도 `Zone` 및 `Extract` / `Cause` 커스텀 필드 추가

---

## 2. 수정된 스크립트 목록 (11개)

| 스크립트 | 주요 변경 내용 |
|---|---|
| `ServerScriptService.Server.Services.TelemetryService` | 온보딩 6단계 중앙 1회 중복 방지, `CustomField01~03` 정규화, Economy/Custom 구조화 로그, Studio 전용 이벤트 버퍼 |
| `ServerScriptService.Server.Services.TutorialService` | `recordOnce`를 `TelemetryService:Onboarding`으로 일원화 |
| `ServerScriptService.Server.Services.PlayerDataService` | `migrate`에서 `data.onboarding` 테이블 손상 방어 추가 |
| `ServerScriptService.Server.Services.HideoutService` | 작업대 제작 크레딧 차감 `Economy Sink` 추가 (`FirstUpgrade` 자동 중복 차단) |
| `ServerScriptService.Server.Services.StashService` | 우편 수령 및 초과 자동 수령 크레딧 `Economy Source` 추가 (`flea_sale` 등) |
| `ServerScriptService.Server.Services.MonetizationService` | 토큰 팩 `HarborTokens` `IAP Source` 추가, `"Robux"` 오기록 제거, `IAPPurchase`/`GamePassPurchased` CustomEvent 추가 |
| `ServerScriptService.Server.Services.FleaService` | 플리마켓 구매 시 실차감액(`paid`) 기준 `Economy Sink` 기록 |
| `ServerScriptService.Server.Services.HealthService` | `LastDamageSource` 설정(`PvP`/`Infected`/`Environment`/`Dev`), 낙하 시 `LastAttacker` 초기화 |
| `ServerScriptService.Server.Services.StatusService` | 출혈/포자 지속 피해 시 `LastDamageSource` 정합성 유지 |
| `ServerScriptService.Server.Services.RaidService` | 탈출 진열 보너스 `Economy Source`, `shutdown` 제외, `RaidSurvival`/`RaidDeathCause`/`RaidExtracted`/`RaidLost` 커스텀 필드 기록, `LastDamageSource` 정리 |
| `ServerScriptService.Server.Services.DevService` | Studio 전용 `#13` 검증용 `HH_DevBridge` 커맨드 추가 (라이브 생성 차단) |

---

## 3. Roblox Studio 플레이테스트 검증 결과

Studio 플레이테스트에서 `HH_DevBridge`를 통해 실제 서비스 핸들러 및 `AnalyticsService` 호출을 1사이클 전 구간 실행하여 검증했습니다(**콘솔 에러 0건, 경고 0건, 전체 `AnalyticsService` 호출 `ok=true`**).

| 검증 항목 | 시나리오 | 확인 결과 |
|---|---|---|
| Onboarding 6단계 & 중복 방지 | 최초 접속(`Joined`) + 튜토리얼(`TutorialStarted`/`TutorialCompleted`) + 다회 출격(`FirstRaid`) + 2회 탈출(`FirstExtract`) + 3회 업그레이드(`floor` Lv.2/Lv.3 + `stash` Lv.2 타이머 완료) | 6단계 모두 정확히 1회 발화, 모든 재호출·반복 행동 중복 차단 (`dup=false`) |
| Economy Source/Sink | 트레이더 매수/매도, 장비 수리(`repair`), 작업대 제작(`craft_r_bandage`), 시설 업그레이드(`upgrade_floor`/`upgrade_stash`), 플리마켓 판매 우편 수령(`flea_sale`), 레이드 보험(`insurance`), 토큰 팩 IAP(`tokens_100` + 중복 영수증 멱등성), 토큰 상점 스킨 구매(`skin_pistol_brass`) | 전 구간 정확한 금액·잔액·표준 `TransactionType`으로 `AnalyticsService:LogEconomyEvent` 정상 발화 |
| IAP CustomEvent | `tokens_100`(80R$), `crate_pistol`(99R$) | `IAPPurchase` 정상 발화, 기존 `"Robux"` 오기록 0건, 중복 영수증 재발화 0건 |
| Raid 생존율·사망 원인 | `Dock` 탈출(`RaidSurvival=1`, `RaidExtracted`), `Dock` 감염체 사망(`Infected`/`배회자`), `JunkerTown` PvP 사망(`PvP`/`9mm 권총`), `Dock` 시간초과(`Timeout`/`SporeStorm`) | 맵(`Zone`)·원인(`Cause`)·세부(`Detail`) 커스텀 필드 전 항목 정상 발화 |
| Shutdown 제외 | `Dock` 레이드 중 `shutdown` 종료 | `RaidSurvival`/`RaidDeathCause`/`RaidLost` 미발화, `RaidShutdown` 운영 로그만 출력 |

> **참고**: Roblox 정책상 실제 Creator Dashboard Analytics 차트 집계는 **Publish to Roblox** 이후 라이브 서버 트래픽에서 반영됩니다. Studio 플레이테스트에서는 `AnalyticsService: Log...Event event fired.` 엔진 확인 로그와 이벤트 버퍼 검증으로 파라미터·API 호출 무결성을 100% 확인했습니다.
