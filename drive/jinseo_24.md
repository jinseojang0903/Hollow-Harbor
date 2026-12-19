# Issue #24 완료 보고 — 파밍 오브젝트 가시성 개선 설계 및 하이라이트·탐색 UX 구현

- **담당자**: `jinseojang0903`
- **대상 이슈**: #24
- **클라우드 저장**: Roblox Studio `홀로 하버 (placeId: 112807190144286)` **버전 391** 저장 완료

## 작업 내용

1. **1단계 — 정적 외형 구분 (`Workspace.Map.Raid.DocksLoot`, 101개)**
   - 동부부두 야외·상가 파밍 상자 및 공구함 101개 전수에 아포칼립스 풍화 톤의 보급 결속 테이프 띠(`StrapTop/F/B`) 및 상단 물류 태그(`SupplyTag`)를 `LootVisualMarker` 폴더로 부착(`Anchored = true`, `CanCollide = false`, `CanQuery = false`, `CastShadow = false`).
   - 일반(`Tier 1~2`)은 낡은 황토색(`RGB 178,146,56`), 고급(`Tier 3`)은 낡은 앰버 주황(`RGB 186,108,44`)으로 구분해 배경 장식 상자(`RoadPile`/`SeizedPile`)와 하이라이트 전에도 육안으로 즉시 구별되도록 구성.

2. **2단계 — 서버 상태 복제 (`ServerScriptService.Server.Services.LootService`)**
   - `syncLootState(state)`를 추가해 모든 `LootContainer`(766개 + 런타임 생성 `DropBag`/`SupplyCrate`)에 `LootState` 속성(`"unopened"` | `"opened"` | `"empty"`)을 자동 복제.
   - 꽝/빈 상자를 처음 열어 수색 연출이 끝났을 때도 `"비어 있음"`(`empty`) 상태로 전환되도록 기존 누락 버그 함께 수정.
   - 아이템이 일부 남은 상태는 `"opened"`(`"다시 보기"`), 전부 꺼낸 상태는 `"empty"`(`"비어 있음"`), `ResetZone()` 시 모든 일반 컨테이너를 `"unopened"`(`"수색"`)로 초기화.
   - `CreateDropBag`에 `IsDropBag = true` 속성을 부여해 사망 가방 전용 윤곽선 톤 구분 지원.

3. **3단계 — 클라이언트 동적 가시성 (`StarterPlayerScripts.Client.Controllers.LootVisibilityController` 신규)**
   - **Roblox `Highlight` 31개 엔진 상한 및 렌더링 규칙 대응**:
     - 재사용 `Highlight` 풀(최대 6개)을 `workspace.CurrentCamera.LootHighlightPool`에 배치(Workspace 하위 배치로 정상 렌더링 + 사망·리스폰 시에도 파괴되지 않음)하고 `DepthMode = Enum.HighlightDepthMode.Occluded` 고정으로 벽 투시(Wallhack) 원천 차단.
     - 초소형 근접 다이아몬드 점(`BillboardGui` 풀, 최대 6개)은 `PlayerGui.LootVisibilityPool`(`ScreenGui`, `ResetOnSpawn = false`)에 보관해 리스폰 영속성 보장.
   - **실내 M12 투명 `Collider` 자동 해석**: `Transparency = 1`인 실내 가구(579개: 서류함·약품장·냉장고·금고 등)는 부모 `Model`(파트 20개 이하)을 `Highlight.Adornee`로 자동 지정해 가구 전체 외곽선이 깔끔하게 표시되도록 구현.
   - **근접·시야(FOV)·시선(LOS) 기반 우선순위 & 등급/상태별 톤**:
     - 레이드 모드에서 0.1초 주기로 반경 14스터드 · 시야각 · Raycast 시선 통과 대상만 선별(벽/유리판 너머 차단).
     - 조준 최우선 1개 강조(`Out 0.06~0.10`, `Fill 0.85~0.88`, 도트 9px) + 주변 최대 5개 은은한 거리 페이드(`Out 0.26~0.62`, 도트 7px).
     - `Tier 1~2` 따뜻한 아이보리/황동, `Tier 3~4` 앰버 골드, `DropBag` 옅은 러스트, `opened` 조준 시에만 저채도 회청색, `empty` 즉시 하이라이트·도트 완전 제거.

4. **프롬프트 UX 연동 (`StarterPlayerScripts.Client.Controllers.PromptController`)**
   - `LootState` 속성 및 실시간 변경(`GetAttributeChangedSignal("LootState")`)을 구독해 프롬프트 카드 색상·투명도를 상태별로 차별화:
     - `unopened`: 선명한 `Theme.Color.Ash` 텍스트 (`Tier ≥ 3`는 `Theme.Color.Brass` 강조 테두리)
     - `opened`: 보조 톤(`Theme.Color.TextMuted`)
     - `empty`: 흐린 비활성 톤(`BackgroundTransparency = 0.52`, `Theme.Color.Fog`)

## 검증 결과

- **서버 초기화**: 766개 `LootContainer` 전수 `LootState = "unopened"` 확인 (`Client` 31개 모듈, `Server` 32개 모듈 정상 시작, 콘솔 오류 0건).
- **라이브 플레이테스트 검증 (`Ward_13_Hospital_S5` 실내 `MedCabinet` 투명 Collider)**:
  - `unopened`: `Workspace.Camera.LootHighlightPool` → `LootHL_1 -> MedCabinet (Model) Out=0.10 Fill=0.88 Depth=Occluded` + `[F] 수색 / 약품장` 선명하게 표시(옆 배경 책상·의자는 미표시).
  - `empty` 전환 즉시: `MedCabinet` 윤곽선·도트 즉시 소멸 및 `[F] 비어 있음 / 약품장` 회색 비활성 톤 전환 스크린샷 확인.
  - 벽/창문 가림 시(`Shops_crate_18`): Raycast LOS 차단으로 `ActiveHL = 0` 확인(벽 투시 0건).
- **야외 상자 마킹**: `DocksLoot` 101개(`Loot_Yard_crate_20` 등) 보급 결속 테이프 육안 검수 완료.
