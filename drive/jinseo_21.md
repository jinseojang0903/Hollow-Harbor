# #21 작업 완료 기록 — 동부부두(Docks) 상가 과다 조명·발광 튜닝 및 시야 제한 해결

- 작성자: jinseo (`jinseojang0903`)
- 완료일: 2026-12-19

## 1. 원인 분석 및 작업 요약
- **근본 원인**: `ReplicatedStorage.Shared.Definitions.Environment`의 야간 레이드 프로필(`RAID_LIGHTING`)에서 `ExposureCompensation = 1.2`(약 2.3배 밝기 증폭)와 `Night.bloom = { Intensity = 1, Size = 34, Threshold = 1.15 }`가 동시에 적용되면서, 동부부두 상가(`Docks.Shops` / `Interiors.Shops`)의 `Neon` 형광등·간판 바(`31`개)와 `PointLight`(`22`개), 낮은 `LightInfluence`(`0.55~0.78`) `SurfaceGui`가 극심한 눈부심(화이트아웃)을 유발하고 있었음.
- **수정 내용**:
  - `ReplicatedStorage.Shared.Definitions.Environment`: `Night.bloom`을 `{ Intensity = 0.38, Size = 18, Threshold = 1.65 }`로 하향, `RAID_LIGHTING.ExposureCompensation`을 `1.2 → 0.85`로 완화하고 `Ambient(52,58,70)` / `OutdoorAmbient(95,106,126)`을 미세 보정해 어두운 골목 가독성은 유지하면서 광원 눈부심을 제거.
  - `Workspace.Map.Docks.Shops` & `Docks.Interiors.Shops`: 눈부신 `Neon` 조명 파트 31개를 저채도 `SmoothPlastic`으로 교체, `PointLight` 22개의 `Brightness`를 `0.14~0.38`·`Range`를 `6~16`으로 하향 및 `Shadows = true` 활성화, 편의점 2곳 실내 천장등 1개 소등 연출 적용.
  - 상가 간판/실내 `SurfaceGui` 99개의 `LightInfluence`를 `0.88~0.96`으로 상향해 야간 자발광 시야 방해 제거.

## 2. 완료 기준 검증 결과
- [x] 야간 레이드 프로필(`ClockTime = 0`, `ExposureCompensation = 0.85`) 기준 `하루 24 편의점`, `항구 온누리 약국`, `항만 아레나 PC방` 정면 및 편의점 내부 스크린샷 검증 — 빛 번짐/화이트아웃 0건, 내부 적·엄폐물 식별 양호.
- [x] 어두운 골목과 상가 구간 전환 시 눈부심·완전 암전 없음 확인.

## 3. 참고 및 후속 사항
- 이어서 `#22`에서 동부부두 상가 건물 외형 및 소품의 아포칼립스 노후화/웨더링 리터치를 진행합니다.
