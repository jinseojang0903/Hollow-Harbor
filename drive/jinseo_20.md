# Issue #20 완료 보고 — 레이드 인게임 체력 UI 중복 제거 및 소음 HUD 정리

- **이슈 번호**: #20 (`[UI/HUD] 레이드 인게임 체력 UI 중복 제거 및 소음 HUD 정리`)
- **담당자**: `jinseojang0903`
- **완료 일시**: 2026-12-19

## 1. 원인 분석
1. **우상단·좌하단 체력 UI 중복**: `StarterPlayer.StarterPlayerScripts.Client.Controllers.HUDController`에서 `Enum.CoreGuiType.PlayerList`만 비활성화하고 `Enum.CoreGuiType.Health`를 비활성화하지 않아, 피격 시 로블록스 기본 체력바가 우상단에 함께 노출되는 문제가 있었습니다.
2. **소음 UI 겹침 및 피드백 미흡**:
   - 기존 소음 게이지가 `UDim2.new(0.5, 0, 1, -40)` 위치에 투명 프레임으로 배치되어 하단 중앙 핫바(`Backpack`) 영역과 겹치고 대비가 낮았습니다.
   - `Kit.Colors.good`과 `Kit.Colors.warn`이 동일한 `Theme.Color.Rust` 색상을 참조해 낮음/주의 구간 색상이 구분되지 않았습니다.
   - 0.1초 폴링 + `60/s` 급감쇠 방식 때문에 `MovementService`의 이동 소음 주기(0.3초)에서 웅크리기(5)/걷기(15) 소음이 깜빡이거나 아예 보이지 않는 문제가 있었습니다.

## 2. 수정 내역 (`HUDController`)
- **기본 로블록스 체력바 완전 비활성화 (`disableCoreGuis`)**:
  - `Enum.CoreGuiType.Health`와 `Enum.CoreGuiType.PlayerList`를 비활성화하고, 클라이언트 초기화 시 코어 스크립트 로딩 타이밍 대응 재시도 루프(최대 8회) + 모드 전환(`renderMode`) 및 리스폰(`CharacterAdded`) 시 재적용하도록 보강했습니다.
- **좌하단 단일 체력·상태·자세 패널 정비 (`StatusPanel`)**:
  - `HP` 라벨, 1px 테두리 트랙 + 8px 체력바, 우측 정렬 `RobotoMono` 수치를 정비하고 `MaxHealth` 변경 이벤트 및 리스폰 시 기존 커넥션 정리(`healthConns`)를 추가했습니다.
  - 체력 30% 이하 시 바 및 수치 모두 `Theme.Color.Danger`로 강조되도록 개선했습니다.
- **전용 소음 HUD 패널 및 실시간 반응 개선 (`NoisePanel`, `updateNoiseHud`)**:
  - `Theme` 규칙(`Hull` 패널 + `1px Line` 테두리)에 맞춘 전용 패널과 30% / 65% 구간 눈금선, 우측 상태 텍스트(`정숙` / `낮음` / `주의` / `위험`)를 추가했습니다.
  - 색상 3단계 분리: `정숙`(`TextMuted`) · `낮음`(`Ash`) · `주의`(`Rust`, ≥30%) · `위험`(`Danger`, ≥65%).
  - `RenderStepped` + `Noise`/`NoiseAt` 속성 즉시 갱신 + `0.32s` 유지(Hold) 후 `45/s` 부드러운 감쇠로 이동/사격 소음의 깜빡임과 지연을 제거했습니다.
- **PC / 모바일 해상도 대응 (`updateResponsiveLayout`)**:
  - PC/와이드(`≥900×560`): 소음 패널을 하단 중앙 핫바 위(`1, -82`)·제스처 메뉴(`-110`) 아래에 정렬.
  - 모바일/좁은 화면(`<900` 또는 `<560`): 소음 패널을 좌하단 체력 패널 바로 위(`0, 10, 1, -92`)에 적층해 핫바·탈출 바와 겹치지 않도록 배치했습니다.

## 3. 검증 결과 (Studio Playtest Client 확인)
- `CoreGui Health enabled: false`, `CoreGui PlayerList enabled: false` 확인.
- 레이드 상태 + 피격(`HP 65`, `HP 24 + 출혈`) 시뮬레이션 스크린샷 검증: 우상단 중복 체력바 **완전 제거**, 좌하단 단일 체력 UI 정상 동작 확인.
- 소음 상태(`정숙` / `위험 88`) 실시간 반영 및 다른 HUD(`StatusPanel`, `WeaponPanel`, `Compass`, `Backpack`)와 겹침 없음 확인.
- 클라이언트/서버 콘솔 에러 **0건** 확인.
