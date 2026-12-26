# #18 작업 완료 기록 — 무기 스킨 장착·저장 및 1·3인칭 적용 시스템

- **이슈 번호**: #18 (`P0`)
- **작성자**: `jinseojang0903` (장진서)
- **완료일**: 2026-12-26

## 1. 현황 점검 및 이슈 보완 요약
기존 코드에는 `Monetization.Skins`(6종)·`MonetizationService`·`Shop` 스킨 탭의 기초 골격만 있었고 아래 핵심 결함이 존재하여 이슈 본문을 현실에 맞게 보완한 뒤 진행했습니다.
1. `ToolFactory`가 PBR `SurfaceAppearance` 충돌을 이유로 **총기 스킨 적용을 전면 생략**하고 있었으며, `SurfaceAppearance`가 붙은 근접 무기(`Crowbar`, `Balisong`)도 스킨 색상이 가려짐.
2. `PlayerDataService`에 스킨 보유/장착 전용 API 및 로드 시 `cosmetics` 정합성 정리가 없음.
3. 1인칭 `Viewmodel`/`MeleeViewmodel`의 `Skin` 속성 변경 동기화와 로비 작업대 `GunMod` 화면의 스킨 선택·3D 미리보기 UI가 누락됨.

## 2. 구현 내용

### 신규 모듈 (2개)
- `ReplicatedStorage.Shared.Definitions.WeaponSkins`
  - 무기 스킨 단일 원본(SSOT) 정의: `Rarity`(`Common`/`Uncommon`/`Rare`/`Epic`) 및 `RarityInfo`(한글 등급명·색상), `SkinDef`(무기별 ID, 색상, 재질, 선택 `surfaceAppearance`/`textureId`/`surfaceTint`/`stripSurface`).
  - 기존 6종 키를 100% 유지하면서 총기 테스트 스킨을 확충해 총 9종 구성(`pistol` 2종, `semi_rifle` 2종, `pump_shotgun` 1종, `smg` 1종, `crowbar`/`fire_axe`/`combat_knife` 각 1종).
  - 조회 유틸 `forWeapon`, `get`, `isValidForWeapon` 제공.
- `ReplicatedStorage.Shared.Combat.WeaponSkin`
  - 서버(`ToolFactory`/`GunService`/`CombatService`)와 클라(`Viewmodel`/`MeleeViewmodel`/`GunMod`)가 공유하는 멱등 스킨 렌더러 `WeaponSkin.apply(holder, handle, skinKey, weaponId)`.
  - 사전 제작 `SurfaceAppearance` 템플릿 교체, `stripSurface`/`textureId` 오버라이드(원본 `SurfaceAppearance`는 `_HH_BaseSA`에 보존해 해제 시 원본 PBR 복원), PBR `SurfaceAppearance.Color` 틴트 3가지 모드를 모두 지원.
  - `GunBuild` 부착물 파트(`Att_*`)는 제외하고 총 몸체·가늠자(`Irons`)·근접 분할 부품만 적용.

### 수정 스크립트 (11개)
- `ReplicatedStorage.Shared.Definitions.Monetization`: `Skins`/`SkinByKey`를 `WeaponSkins`에서 재노출하도록 통합.
- `ServerScriptService.Server.Services.PlayerDataService`:
  - 스킨 API 6종 추가: `GetOwnedSkins`, `HasSkin`, `GrantSkin`, `GetEquippedSkin`, `GetEquippedSkins`, `SetEquippedSkin`.
  - `migrate(data)`에 `cosmetics`(알 수 없는 스킨 키, 미보유·무기 불일치 장착 항목) 정합성 정리 추가.
- `ServerScriptService.Server.Services.MonetizationService`: `BuySkin`/`EquipSkin`이 `PlayerDataService` 스킨 API 및 `Save`를 사용하도록 연동하고, 장착·해제 시 현재 `Backpack`/`Character`의 동일 무기 Tool에도 즉시 스킨 반영(`syncLiveWeaponTools`).
- `ServerScriptService.Server.Classes.ToolFactory`: 총기 에셋 조기 반환 구간의 스킨 생략을 제거하고 총기·근접 모두 `WeaponSkin.apply`를 통해 일관 적용.
- `ServerScriptService.Server.Services.GunService`: `SyncTool`에서 `GunBuild` 적용 후 장착 스킨 동기화.
- `ServerScriptService.Server.Services.CombatService`: `SyncTool`에서 근접 등 비-총기 무기 스킨 동기화.
- `ServerScriptService.Server.Services.RaidService`: 도구 생성 시 `PlayerDataService:GetEquippedSkin` 사용.
- `StarterPlayer.StarterPlayerScripts.Client.Combat.Viewmodel`: `tool.AttributeChanged`에 `"Skin"` 추가 및 `KEEP_IN_GUN` 확장(`SpecialMesh`/`Decal`/`Texture`)으로 1인칭 총기 뷰모델 실시간 동기화.
- `StarterPlayer.StarterPlayerScripts.Client.Combat.MeleeViewmodel`: `_HH_BaseSA` 보존 및 `tool:GetAttributeChangedSignal("Skin")` 구독(파괴 시 정리)으로 1인칭 근접 뷰모델 실시간 동기화·복원.
- `StarterPlayer.StarterPlayerScripts.Client.UI.UI`: `UI.row` `RowSpec`에 선택적 색상 스와치(`swatch`, `swatchStroke`) 지원 추가.
- `StarterPlayer.StarterPlayerScripts.Client.UI.Screens.GunMod` & `Shop`:
  - `GunMod` 오른쪽 패널에 `[부착물 | 스킨]` 탭 추가, 기본 외형 및 해당 무기 스킨 목록·희귀도 스와치·장착/해제/토큰 구매 버튼 구현, 선택 시 중앙 3D `ViewportFrame`에 실시간 미리보기 반영, 하단 스탯에 `장착 스킨` 항목 표시.
  - `Shop` 스킨 탭에 희귀도·색상 스와치 및 `GunMod` 미리보기 안내 보강.

## 3. Studio Playtest 검증 결과
- **부팅 및 콘솔**: 서버 36개·클라이언트 36개 모듈 정상 기동, 에셋 107개 프리로드 실패 0건, 전체 테스트 중 스크립트 오류·경고 **0건**.
- **SSOT & 검증**: `WeaponSkins.List == Monetization.Skins` (9종, `pistol` 2종 / `semi_rifle` 2종).
- **구매·장착·해제 및 예외 차단**:
  - `BuySkin` (`skin_pistol_brass`, `skin_pistol_rust`, `skin_rifle_sea`, `skin_rifle_rust`, `skin_crowbar_red`) 정상 구매 및 중복 구매 차단(`ok=false`).
  - 무기 불일치(`pistol`에 `skin_rifle_sea`), 미보유 스킨(`skin_smg_obsidian`), 잘못된 무기 ID(`fake_gun`) 모두 서버 거부(`ok=false`).
  - `EquipSkin`으로 `pistol` 스킨 전환·해제·재장착 정상 동작.
- **재접속 영속성 (`DevReload` / ProfileStore)**:
  - 세션 종료 → 재로드 전후 보유 스킨 5종 및 무기별 장착(`crowbar=skin_crowbar_red`, `pistol=skin_pistol_brass`, `semi_rifle=skin_rifle_sea`) 100% 유지 확인.
- **1인칭 · 3인칭 동기화 및 원본 PBR 복원 (Dock 레이드 실테스트)**:
  - `pistol` (`skin_pistol_brass`): 3인칭 `Handle`과 1인칭 `HH_Viewmodel.Gun` 모두 `Color=(181,140,70) Mat=Metal SA=false` 일치.
  - 장착 중 실시간 `skin_pistol_rust` 변경: 3인칭·1인칭 즉시 `Color=(150,86,48) Mat=CorrodedMetal SA=false` 동기화.
  - 장착 중 해제(`nil`): 3인칭·1인칭 모두 원본 PBR `SurfaceAppearance` 복원(`SA=true`, `Skin=nil`).
  - `semi_rifle` (`skin_rifle_sea` + `Suppressor` + `Scope_03`): 몸체와 가늠자(`Irons`)는 스킨 `(91,107,120)/Metal` 적용, 부착물 `Att_Muzzle`/`Att_Sight`는 원본 재질·`SurfaceAppearance` 보존 확인.
  - `crowbar` (`skin_crowbar_red`): 3인칭과 1인칭 `HH_MeleeViewmodel.Weapon` 모두 `(176,44,38)/SmoothPlastic/SA=false` 일치 및 해제 시 원본 `SurfaceAppearance` 복원 확인.
- **로비 `GunMod` 3D 미리보기 UI**:
  - `Skin_default`, `Skin_skin_pistol_brass`, `Skin_skin_pistol_rust`, `SkinActionBtn` 정상 렌더링.
  - `brass`(장착 중) → `rust`(미리보기, 버튼 `스킨 장착`) → `default`(미리보기, `SA=true` 복원, 버튼 `기본 외형 적용 (해제)`) → `semi_rifle`(`Rifle_03` `skin_rifle_sea`) 모두 `ViewportFrame`에 즉시 반영 확인.

- **자체 리뷰 전수 점검 및 보완 (version 500)**:
  - **스킨 9종 전체 적용·원본 복원 전수 테스트**: 총기 6종(`pistol`/`semi_rifle`/`pump_shotgun`/`smg` — PBR `SurfaceAppearance`) 및 근접 3종(`crowbar` `SurfaceAppearance`, `fire_axe`/`combat_knife` `TextureID`) 모두 9/9 적용·복원 통과.
  - **`PlayerDataService._migrateForTest` 정합성 테스트**: 알 수 없는 스킨 키, 미보유·무기 불일치 장착 항목, 음수 `titleTickets` 정리 정상 통과.
  - **`GunMod` UI 텍스트 잘림 및 정렬 수정**: 좁은 오른쪽 목록(`236px`)에서 `UI.row`의 `96px` 우측 태그 때문에 `"바다 안개 소총"` 제목 폭이 `68px`로 줄어 잘리던 문제를 발견해 상태를 `subtitle`(`희귀 · 장착 중` / `보유` / `N 토큰`)로 통합(`164px` 확보), `[부착물 | 스킨]` 탭 우측 `2px` 어긋남(`rDelta=0`, `gap=4`) 수정 및 토큰 부족 시 버튼 문구(`토큰 부족 · N T`) 개선. 재측정 결과 `GunMod`(5종 총기, `1080×512`)·`Shop` 스킨 탭 모두 텍스트 잘림·오버플로우 **0건** 확인.

- **실제 스크린샷 기반 UI/UX 추가 보완 (version 501)**:
  - **`Shop` 스킨 탭 `crowbar` 영문 노출 버그 수정**: 기본 무기(`itemId = nil`)인 `crowbar`가 `UI.itemName`에서 영문 원문(`crowbar · 일반`)으로 표시되던 문제를 `Weapons.ById[skin.weapon].name` 우선 조회로 수정(`쇠지렛대 · 일반` / `대상 무기: 쇠지렛대`).
  - **`Shop` 상세 패널 시각 미리보기 추가**: 총기 스킨은 3D `ViewportFrame` + 재질·색상 스와치 배지(`SkinPreview`), 근접 스킨은 색상 스와치·마감 재질 카드(`SkinPreviewCard`)를 추가하고 총기/근접별 안내 문구 분리.
  - **`GunMod` 뷰포트 조명 및 좌측 목록 부제 개선**: 금속(`Metal`/`CorrodedMetal`/`DiamondPlate`) 스킨이 어둡지 않게 `ViewportFrame` 조명을 보강(`Ambient 195/195/200`, `LightDirection 0.85/-0.55/0.35`)하고, 스킨 장착 시 좌측 총기 부제를 `장착 {mounted}/{#slots} · {스킨명}`으로 압축해 최장 스킨명(`방파제 산화 소총`)에서도 잘림 0건 확인.

## 4. 저장 및 참고 사항
- Roblox Cloud에 플레이스 저장 완료 (**version 501**; 실서버 반영을 위해서는 Studio에서 **Publish to Roblox** 필요).
- 향후 아티스트가 제작한 커스텀 PBR `SurfaceAppearance`를 `ReplicatedStorage.Assets.Skins`에 넣고 `WeaponSkins` 항목의 `surfaceAppearance`에 이름만 지정하면 코드 수정 없이 즉시 적용됩니다.
