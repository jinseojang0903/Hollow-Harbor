# Issue #9 완료 보고 — 선착장(Docks) 전 구역 동선·탈출구·충돌체 전수 점검

- **이슈 번호**: #9 (`[World/QA] 선착장(Docks) 전 구역 동선·탈출구·충돌체 전수 점검`)
- **담당자**: `jinseojang0903`
- **완료 일시**: 2026-12-19

## 1. 전수 점검 범위
`Workspace.Map.Docks` 및 `Workspace.Map.Raid` 전체를 대상으로 자동화 Luau 공간 충돌·바닥 레이캐스트 전수 검사를 수행했습니다.

- **플레이어 스폰 (`Raid.RaidSpawns`)**: 12개 전수 점검 → 막힘 **0건**
- **감염체 스폰 (`Raid.InfectedSpawns` / `Raid.DocksInfectedSpawns`)**: 전 구역 122개 점검
- **파밍 오브젝트 (`Raid.DocksLoot`)**: 6개 구역(`Shops`, `Hospital`, `Customs`, `Workshop`, `Yard`, `Residential`) 총 101개 전수 점검
- **탈출 구역 (`Docks.Extracts` 4개 + `Raid.Features.ExtractZone` 2개)**: 바닥 지지 및 상단/주변 충돌체 전수 점검
- **상가 출입구 (`Docks.Interiors.Shops` 진입 가능 건물 10개)**: 문틀/문턱 끼임 여부 전수 점검
- **물리 안정성 (`Docks` 전체 `BasePart`)**: `Anchored = false` 누락 파트 전수 점검

## 2. 발견 및 수정 내역

### 2-1. 감염체 스폰(`InfectedSpawns` / `DocksInfectedSpawns`) 끼임 해소 — 총 15건 수정
- 상가/병원/세관/야드 가구 및 오브젝트(`WasherBody`, `SM_MetalPipeCrate`, `StreetVan_08/09`, `Ward_02` 난간, `TableTop`, `PCDeskTop`, `CounterTopSide`, `PubCounter`, `Stair_Interior_12.Collider`, `FilingCabinet.Collider`, `Loot_Shops_crate_16`) 내부에 겹쳐 있던 감염체 스폰 포인트 15개를 동일 층 인접 평지(바닥 레이캐스트 + 2.4×4.6×2.4 스터드 충돌 검증 완료 위치)로 재배치했습니다.

### 2-2. 전 구역 파밍 상자(`DocksLoot`) 가구/벽체 매몰 해소 — 총 36건 수정
- **Shops (3건)**: `Loot_Shops_crate_15` (`CounterBodyMain`), `crate_16` (`PCDeskBack`), `crate_19` (`KimbapCaseBody`) 내부 겹침 해소
- **Hospital (4건)**: `WaitingBench`, `NurseDesk`, `MedCabinet` 콜라이더와 겹친 상자 4개 재배치
- **Customs (3건)**: `Locker`, `StockRack`, `FilingCabinet` 콜라이더와 겹친 상자 3개 재배치
- **Workshop (20건)**: `Workbench`, `MetalShelf`, `ToolCabinet`, `InteriorWall`에 파묻힌 상자/공구함 20개 재배치
- **Residential (6건)**: 실내 가구/벽체 콜라이더와 겹친 상자 6개 재배치

### 2-3. 탈출구·출입구·앵커 검증
- `Docks.Extracts` (`E1_EscapeBoat`, `E2_CraneControl`, `E3_TunnelEntrance`, `E4_Helipad`) 4개소 모두 진입 동선 및 중앙 공간 막힘 **0건** 확인.
- `Raid.Features.ExtractZone` 2개소(`(436, 3, 40)` → `Manhole @ Y=0.70`, `(300, 3, -36)` → `HelipadH @ Y=0.73`) 바닥 지지 및 주변 장애물 **0건** 확인.
- `Docks.Interiors.Shops` 10개 출입구 통과 이상 없음 확인.
- `Docks` 전체 `BasePart` 중 `Anchored = false` 파트 **0건** 확인.

## 3. 최종 검증 결과
| 점검 항목 | 전체 수량 | 수정 후 오류/끼임 |
| :--- | ---: | ---: |
| `Docks` 비고정(`Anchored=false`) 파트 | 전체 | **0건** |
| `RaidSpawns` (플레이어 스폰) | 12 | **0건** |
| `DocksInfectedSpawns` (감염체 스폰) | 122 | **0건** |
| `DocksLoot` (전 구역 파밍 오브젝트) | 101 | **0건** |
| `Extracts` / `ExtractZone` | 6 | **0건** |
| 상가 진입 가능 출입구 | 10 | **0건** |
