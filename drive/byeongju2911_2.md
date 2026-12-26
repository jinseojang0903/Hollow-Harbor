# #2 작업 완료 기록

- 작성자: byeongju2911
- 완료일: 2026-12-26

## 1. 작업 요약
- Roblox Open Cloud (`홀로 하버`, Universe ID `10778815952`)로 정의된 Developer Products 7종 생성 및 판매 활성화(`isForSale: true`)
  - `tokens_100` (항구 토큰 100): `3752610720` (80 R$)
  - `tokens_550` (항구 토큰 550): `3752610793` (400 R$)
  - `tokens_1200` (항구 토큰 1,200): `3752610801` (800 R$)
  - `crate_pistol` (보급 상자: 권총 세트): `3752610815` (99 R$)
  - `crate_melee` (보급 상자: 근접 세트): `3752610832` (49 R$)
  - `police_vest` (방어구: 경찰 조끼): `3752610835` (79 R$)
  - `title_ticket` (칭호 변경권): `3752610843` (49 R$)
- 수정 스크립트:
  - `ReplicatedStorage.Shared.Definitions.Monetization`: 7종 `productId` 실 ID 반영 (`productId = 0` 잔여 0건)
  - `ServerScriptService.Server.Services.MonetizationService`: `grant(...)` 예외 시 `NotProcessedYet` 반환하도록 `pcall` 방어 보강 및 테스트 검증용 `ProcessReceipt` 노출

## 2. 완료 기준 검증 결과
- [x] Developer Products 7종 `MarketplaceService:GetProductInfo(..., Enum.InfoType.Product)` 정상 조회(이름·가격 일치) 확인
- [x] 동일 `PurchaseId` 재전송 시 멱등성 확인: 1회차 `PurchaseGranted` (`tokens 0 → 100`, `waitForSave` 통과), 2회차 재전송 `PurchaseGranted` (`tokens 100 → 100`, 중복 지급 없음)
- [x] 실패 분기 확인: 알 수 없는 `ProductId` → `NotProcessedYet`, 미접속 `PlayerId` → `NotProcessedYet`
- [x] 구매 내역이 `TelemetryService:Economy("Source", "Robux", 80, 0, "IAP", "tokens_100")`으로 1회만 정상 기록됨 확인 (재전송 시 중복 기록 없음)
- [x] 작업 시작 전 Assignees(`byeongju2911`) 등록 및 완료 기록 파일(`drive/byeongju2911_2.md`) `main` 업로드

## 3. 참고 및 후속 사항
- 테스트에 사용한 임시 영수증/토큰 변동은 테스트 직후 원래 값으로 원복 완료.
- 이제 #1(게임패스)과 #2(Developer Products) 실 ID 연동이 모두 완료되어 #3(상점 UI 실시간 Robux 가격·아이콘 동기화 및 구매 피드백) 진행 가능.
