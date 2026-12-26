# #3 작업 완료 기록

- 작성자: byeongju2911
- 완료일: 2026-12-26

## 1. 작업 요약
- `StarterPlayer.StarterPlayerScripts.Client.UI.UI`:
  - `UI.row`의 `RowSpec`에 선택적 `iconImage: string?` 추가 (`rbxassetid://...` 상품 아이콘을 목록 행 왼쪽에 렌더링)
- `StarterPlayer.StarterPlayerScripts.Client.UI.Screens.Shop`:
  - `MarketplaceService:GetProductInfo` 결과를 TTL 캐시(성공 30초 / 실패 재시도 10초, 중복 요청 방지)로 관리해 게임패스 5종 · 보급 상품 7종의 실시간 Robux 가격(`PriceInRobux`)과 아이콘(`IconImageAssetId`)을 목록 행 및 상세 패널에 동기화 표시
  - 이미 보유한 게임패스는 목록에 `"보유 중"` 태그 + 흐림(`dim`) 처리하고 상세 패널 하단에 비활성화된 `"보유 중"` 버튼 표시
  - `PromptGamePassPurchaseFinished` 수신 시 낙관적 보유 상태를 즉시 반영해 서버 Attribute 복제 대기 없이 `'보유 중'`으로 즉시 갱신
  - 결제 성공/취소(`PromptGamePassPurchaseFinished`, `PromptProductPurchaseFinished`) 및 결제창 호출 실패(`pcall`) 시 `HUDController:Notify` 토스트 메시지(`loot` / `info` / `error`)와 `SoundService` 2D 효과음 연결

## 2. 완료 기준 검증 결과
- [x] Creator Dashboard 가격 변경 시 코드 수정 없이 상점 UI에 변경 가격이 반영됨 (Open Cloud로 `tokens_100` 가격을 `80 → 85` 임시 변경 후 상점 목록/구매 버튼 모두 `85`로 실시간 반영 확인, 테스트 후 `80`으로 원복 완료)
- [x] 게임패스 5종 및 보급 상품 7종 실시간 상품 아이콘(`IconImage` / `ProductIcon`) 렌더링 확인
- [x] 게임패스 보유 전환 시 목록 태그 및 상세 하단 버튼이 `"보유 중"` 비활성화(`enabled=false`) 상태로 즉시 갱신됨 확인
- [x] Studio Play 테스트 클라이언트 콘솔 에러 0건 확인
- [x] 작업 시작 전 Assignees(`byeongju2911`) 등록 및 완료 기록 파일(`drive/byeongju2911_3.md`) `main` 업로드

## 3. 참고 및 후속 사항
- #1(게임패스 실 ID), #2(Developer Products 실 ID 및 `ProcessReceipt` 멱등성), #3(상점 UI 실시간 동기화·피드백) 수익화 기본 파이프라인 3건 모두 완료.
