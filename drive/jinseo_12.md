# Issue #12 완료 보고 — DevService 프로덕션 잠금 및 ProfileStore 데이터 무결성 검증

- **담당자**: 장진서 (`jinseojang0903`)
- **대상 이슈**: [#12 [Security/Data] DevService 프로덕션 잠금 및 ProfileStore 데이터 무결성 검증](https://github.com/jinseojang0903/Hollow-Harbor/issues/12)
- **Roblox Studio Cloud 저장 버전**: `v504` (PlaceId `112807190144286`, Team Create)

---

## 1. 작업 요약

### A. Dev 경로 프로덕션 완전 잠금 및 이중 검증
1. **`ReplicatedStorage.Shared.Net.Remotes`**
   - 메타 테이블에 `StudioOnly = table.freeze({ DevMaxOut = true })`를 추가해 프로덕션 비노출 대상 리모트를 명시화.
2. **`ServerScriptService.Server.Net.Net`**
   - `META_KEYS`에 `StudioOnly` 추가 및 `Net.shouldCreateRemote(name, isStudioOverride?)`, `Net.has(name)` 추가.
   - 비-Studio(프로덕션) 환경에서는 `StudioOnly` 리모트 인스턴스 자체를 `ReplicatedStorage.Remotes`에 생성하지 않으며, 잔존 인스턴스가 있더라도 즉시 제거.
3. **`ServerScriptService.Server.Services.DevService`**
   - `ADMIN_USER_IDS = table.freeze({})` 화이트리스트와 `IsAuthorized` / `CheckAccess` 이중 검증 추가.
   - 미인가 계정의 Dev 경로 호출 시 `TelemetryService:Log("DevViolation", player, ...)` 기록 후 즉시 차단.
   - 프로덕션 환경에서 `ADMIN_USER_IDS`가 비어 있으면 즉시 조기 종료하며, `HH_DevBridge` `BindableFunction`은 어떤 경우에도 Studio 전용으로만 생성.
4. **타 서비스 `Dev*` 메서드 `RunService:IsStudio()` 가드 전수 보강 및 잔재 정리**
   - `RaidService`: `DevShiftTime`, `DevForceSpawn`, `DevHoldArrival`에 `RunService:IsStudio()` 가드 추가.
   - `PlotService`: `DevSetLimit`, `DevReassign`, `DevInfo`에 `RunService:IsStudio()` 가드 추가.
   - `PartyService`: `DevAdopt`, `DevConnection`, `DevExpireInvites`에 `RunService:IsStudio()` 가드 추가.
   - `TutorialService`: `DevInfo`에 `RunService:IsStudio()` 가드 추가.
   - `InfectedAIService`: `SpawnDev`에 `if not RunService:IsStudio() and zone ~= Tutorial.Zone then return nil end` 가드 추가 (실제 라이브 튜토리얼 스폰은 정상 유지하면서 일반 구역 임의 스폰 차단).
   - `Workspace.Script`(`print("Hello world!")`) 디버그 잔재 제거.

### B. `ProfileStore` 저장 · 종료 · 복구 무결성 보강
1. **`ServerScriptService.Server.Services.PlayerDataService`**
   - **`BindToClose` 양방향 동기 종료 보장**: `PlayerDataService.ShuttingDown = true` 설정 → (1단계, yield 없음) 모든 활성 플레이어의 `releaseHooks` 동기 실행(`RaidService:EndRaid(player, "shutdown")`로 에스크로 반환 완료) → (2단계) 각 프로필 `EndSession()` 저장·종료 순서를 강제하며, 추가로 `profile.OnLastSave("Shutdown")` 훅을 연결해 **`ProfileStore`의 `BindToClose`가 먼저 실행되는 역순 경합**에서도 `UpdateAsync` 직전에 동일하게 `"shutdown"` 정산이 완료되도록 보장.
   - **중복 퇴장/세션 충돌 방어**: `releasing` 가드로 중복 훅 실행을 차단하고, 타 서버 세션 락 충돌(`OnSessionEnd`) 시 `profiles[player]`를 먼저 해제한 뒤 `runReleaseHooks`로 레이드·튜토리얼 상태를 저장 오염 없이 정리. 서버 종료 중(`ShuttingDown`)에는 오탐 킥 방지.
   - **`raidEscrow` 복구 직후 즉시 저장 및 타입 방어**: `typeof(escrow) == "table"` 검증 후 `raidEscrow`를 `data.stash`로 반환하고 `data.raidEscrow = nil` 처리한 직후 `profile:Save()` 호출(직후 재크래시 시 중복 복구 방지, 비테이블 손상 값도 안전 정리).
   - **`migrate(data)` 수치 · 테이블 정합성 보강**: `sanitizeNonNegInt`(`NaN` / `±math.huge` / 음수 / 비숫자 방어)를 `credits`, `tokens`, `xp`, `stats` 전 항목, `cosmetics.titleTickets`에 일괄 적용하고 `health`를 `1..100`, `hideout` 전체 시설(`stash`~`floor`)을 `1..maxLevel`로 클램프, `purchases` 비테이블 손상 방어 추가.
2. **`ServerScriptService.Server.Services.RaidService`**
   - **`returnToLobby` 확정 저장 대기 추가**: 레이드 서버 → 로비 귀환 텔레포트 직전 `PlayerDataService:SaveConfirmed(player, stored.raidEscrow == nil, 6)` 대기 추가(출격 · 튜토리얼 완료와 동일 기준 통일).
   - 경쟁하던 독립 `game:BindToClose`를 제거하고 `PlayerDataService`의 `BindToClose` / `OnLastSave("Shutdown")` 단일 경로로 통합.
   - `EndRaid(..., "shutdown")`에서 `escrow`/`escrow.items` 타입 검증 및 `reason ~= "shutdown"`일 때만 `PlayerDataService:Save(player)` 호출하도록 분리(종료 시 중복 동시 `UpdateAsync` 방지).
   - 세션 충돌/강제 재접속으로 `EndRaid(player, "left")`가 `player.Parent == Players` 상태에서 호출될 때 `Mode` 속성을 `"Hideout"`으로 정리하도록 보완.

---

## 2. Studio Playtest 실전 검증 결과

| 검증 시나리오 | 검증 항목 | 결과 |
| --- | --- | --- |
| **1. 프로덕션 Dev 잠금** | `Net.shouldCreateRemote("DevMaxOut", false) == false`, `Action == true`, `DevService:CheckAccess(..., false) == false` + `[HH:DevViolation]` 로그 출력, `Workspace.Script` 제거 확인 | **PASS** |
| **2. 탈출 직후 강제 재접속(`DevReload`)** | `Dock` 실출격 → 루팅(`medkit` FIR 2, `bandage` FIR 3) → 탈출 → 즉시 `DevReload` 후 `medkit`/`fir`/`bandage`/`xp`/`credits`/`stats.extracts`/`raidEscrow=nil` 완전 일치 + 내구도(`police_vest` `0.42`) 재접속 후 `0.42` 완전 일치 | **PASS** |
| **3. 서버 종료(`BindToClose` 정순·역순) 에스크로 반환** | `Dock` 레이드 진행 중 `DevSimulateShutdown` 및 `DevSimulateProfileStoreShutdownFirst`(`OnLastSave("Shutdown")` 선실행) 모두 `Mode="Hideout"`, `stats.deaths` 미증가, `raidEscrow=nil`, 출격 장비 `stash` 정상 반환 | **PASS** |
| **4. 잔류 에스크로 크래시 복구 무중복** | `water_bottle=2` 잔류 에스크로 심기 → 1차 `DevReload` 시 `+2` 복구 및 `raidEscrow=nil` 즉시 저장 → 2차 `DevReload` 시 `+2` 유지(이중 복구 없음) | **PASS** |
| **5. 세션 충돌(`OnSessionEnd`) 정리** | 레이드 진행 중 `DevSimulateSessionConflict` 실행 → `Mode="Hideout"`, `raidInv=nil`, `raidEscrow=nil`, 콘솔 오류 0건 | **PASS** |
| **6. 스키마 마이그레이션(`v1`~`v6`) · 오염 · 신규 필드** | `v1`~`v6` 순차 승격(`schemaVersion=6`), `v2` 장비 슬롯 이전(`police_vest`/`backpack_small`), `NaN`/`±inf`/음수/비테이블 `purchases`/전체 `hideout` 시설 범위 클램프/비정상 스킨 정리, 신규 템플릿 필드(`seasonPass`, `futureFlag`) `Reconcile` 하위 호환 | **PASS** |
| **7. 콘솔 오류 점검** | 전체 Playtest 구간 게임 스크립트 오류 · 경고 0건 (`"Hello world!"` 출력 제거 확인) | **PASS** |

---

## 3. 수정 스크립트 목록 (총 9개 수정 + 1개 삭제)

- **수정 (9)**:
  - `ReplicatedStorage.Shared.Net.Remotes`
  - `ServerScriptService.Server.Net.Net`
  - `ServerScriptService.Server.Services.DevService`
  - `ServerScriptService.Server.Services.PlayerDataService`
  - `ServerScriptService.Server.Services.RaidService`
  - `ServerScriptService.Server.Services.PlotService`
  - `ServerScriptService.Server.Services.PartyService`
  - `ServerScriptService.Server.Services.TutorialService`
  - `ServerScriptService.Server.Services.InfectedAIService`
- **삭제 (1)**:
  - `Workspace.Script` (`print("Hello world!")`)

> ※ Studio Cloud **v504** 저장 완료 (자체 심층 리뷰 보완 반영). 라이브 반영을 위해 Studio에서 **Publish to Roblox** 진행 필요.
