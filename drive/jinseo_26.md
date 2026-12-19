# Issue #26 완료 보고 — 전 구역 감염체 아포칼립스 비주얼 리터치 (혈흔·파손 간판·격리 낙서·오염)

- **이슈 번호**: #26 (`[Art/World] 전 구역 감염체 아포칼립스 비주얼 리터치 (혈흔·파손 간판·격리 낙서·오염)`)
- **담당자**: `jinseojang0903`
- **완료 일시**: 2026-12-19

## 1. 작업 범위
`Workspace.Map.Docks` 전 구역(`Shops`, `Hospital`, `Customs`, `Workshop`, `Residential`, `Interiors`, `Yard`, `Waterfront`, `Extracts`, `SightProps`) 및 `Workspace.Map.JunkerTown` 전체에 감염체 아포칼립스 세계관에 맞는 비주얼 리터치를 적용했습니다.

## 2. 주요 구현 내역

### 2-1. 전 구역 간판·표지판 아포칼립스 손상 리터치
- 동부부두 전 구역의 간판·표지판 **150개** (`SurfaceGui`)에 `ApocSignOverlay`(`ZIndex = 100`, `LightInfluence ≥ 0.90`) 적용:
  - 상·하단 빗물·그을음 오염 그라데이션 및 세로 빗물 자국
  - 대각선 아크릴/유리 균열선 및 일부 구역 소손(정전/어두워진 코너) 연출
  - 건조 혈흔 얼룩 및 흘러내림 자국 (`Hospital` `성 아그네스 병원` / `격리 검문소`, `Shops` `하루24 편의점`·`포구 공인중개사`, `Customs` `보세창고`, `Extracts` 등)
  - 생존자/군경 경고 스텐실(`감염 주의`, `격리 실패`, `약탈됨`, `출입 금지`, `위험`)
- 간판 프레임 **41개** `CorrodedMetal` 녹 처리, 벽면 간판 **10개** 자연스러운 기울어짐 연출, 차량 번호판(`KoreanPlate`) **70개** 도로 흙먼지 오염 처리.

### 2-2. 전 구역 벽면 혈흔·감염체 손톱 긁힘·격리 경고 낙서 및 바닥 끌린 자국 (`Workspace.Map.ApocalypseStorytelling`)
- **외벽/실내 벽면 연출 (총 124개, 창문·유리·출입구 겹침 40개 자동 필터링 완료)**:
  - 건물 외벽은 바운딩 박스 중심 법선 및 상공 레이캐스트 검증을 거쳐 **100% 도로·광장 바깥쪽(플레이어 시야 방향)** 으로만 배치.
  - **건조 혈흔 및 흘러내림(`BloodWall`)**, **감염체 4줄 손톱 긁힘 + 혈흔 스미어(`ClawMark`)**, **구역별 한국어 격리/생존자 경고 낙서(`Graffiti`)** (사각 배경 박스 없는 순수 스프레이 페인트 + 흘러내림 질감: `"격리 실패 · 접근 금지"`, `"1층 감염체 다수"`, `"소리 내지 마"`, `"약탈 완료 · 물자 없음"`, `"항만 통제 · 출입 금지"`, `"생존자 없음"`, `"대피 → 동부 부두"`, `"함정 주의"` 등).
- **바닥 혈흔 끌린 자국 (`FloorBloodTrails`, 56개)**: `Shops`, `Hospital`, `Customs`, `Workshop`, `Residential`, `Yard`, `Extracts`, `JunkerTown` 바닥 평면 레이캐스트로 밀착 배치.
- **기초 습기·이끼·오염 얼룩 (`FoundationStains`, 70개)**: `Hospital`, `Customs`, `Workshop`, `Residential` 주요 외벽 하단 배치.
- 모든 추가 오버레이 **250개 파트**는 `Anchored = true`, `CanCollide = false`, `CanQuery = false`, `CanTouch = false`, `CastShadow = false`로 설정해 프레임 및 동선 영향 0 유지.

### 2-3. 나머지 지구·실내·JunkerTown 메테리얼 노후화 통일
- `Hospital`, `Customs`, `Workshop`, `Residential`, `Yard`, `Waterfront`, `Interiors`, `JunkerTown` 전체 대상 총 **15,845개 파트** 톤 다운/채도 억제(과도하게 밝거나 깨끗한 표면 제거) 및 금속 구조물 **564개** `CorrodedMetal` 녹 처리.

## 3. 검증 결과
- **시각 검증 (야간 레이드 `Edit` 스크린샷 확인)**: `하루24 편의점`, `포구 공인중개사`, `성 아그네스 병원 / 격리 검문소`, `세관` 외벽 혈흔 및 낙서 자연스러움·가시성 확인 및 창문 겹침 0건 정리 완료.
- **동선·충돌체 회귀 점검**:
  - `ApocalypseStorytelling` 비고정/충돌 오류: **0건**
  - `Docks` 비고정(`Anchored=false`) 파트: **0건**
  - `RaidSpawns` (12개) / `DocksInfectedSpawns` (122개) 막힘: **0건**

## 4. 추가 리터치 반영 (리얼 손톱 긁힘 데칼 교체 및 부유 오버레이 정밀 필터링)
- **벽면 긁힘 자국 전면 교체**: 기존 직선형 `Frame` 기반 `ClawMark`를 Roblox Creator Store 무료 투명 리얼 손톱 텍스처 3종(`rbxassetid://18187711830`, `rbxassetid://18187774610`, `rbxassetid://12830341679`) 기반 `Decal`로 전 구역 교체(각도·명암 대비·건조 혈흔 보조 레이어 적용).
- **간판 직선 균열(`Crack`) 451개 전면 교체**: 150개 간판 `ApocSignOverlay` 내부의 직선 균열 바를 모두 제거하고 리얼 손톱 긁힘 이미지(`ImageLabel`)로 교체.
- **5점 후면 레이캐스트 정밀 검증**: 전 구역 벽면 플레이트의 중앙+4모서리 후면 실벽 지지 및 전면 시야를 재검증해 열린 문틀·창문 구멍에 걸친 부유 플레이트 36개를 추가 제거(순수 실벽 밀착 88개 확정).

