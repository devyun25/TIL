# 두 번째 감사: Puppy Raffle (2026-12-20, 근무 중 노트북으로)

> 범위: `src/PuppyRaffle.sol` (216줄, Solidity 0.7.6). 결과: **High 4, Medium 2, Low 2, Info 5, Gas 2**.
> 최종 보고서: [puppy-raffle-findings.md](puppy-raffle-findings.md)

## 정찰 방법: 함수마다 같은 질문 7개
1. 누가 불러도 되나? **언제** 불러도 되나?
2. **돈이 나가는 줄**과 **상태를 바꾸는 줄**의 순서는?
3. 반복문이 도는 배열의 **길이를 누가 늘릴 수 있나**?
4. **형변환**이나 **0.7.6 계산**에서 값이 조용히 바뀌지 않나?
5. 난수의 **재료**는 누구나 알 수 있는 값인가?
6. **잔액(`address(this).balance`)**을 판단 근거로 쓰는 곳은?
7. 주석의 약속과 코드가 **다른 곳**은?

함수 아래에 이 질문의 답을 주석으로 달며 읽었다. 이번 주 Ethernaut의 패턴(재진입, Coin Flip, Token, Force)이 실제 코드에 섞여 있었다.

## 찾은 것과 찾은 방식 (정직하게 기록)
| ID | 내용 | 찾은 방식 |
|---|---|---|
| H-1 | `refund` 재진입 (송금 후 0으로 바꿈, CEI 위반) | 순서는 혼자 적었고, "그게 재진입"이라는 연결은 힌트 질문 후 |
| H-2 | 약한 난수 (`msg.sender`, `timestamp`, `difficulty`) → 당첨자·희귀도 조작 | 힌트(Coin Flip) 후 |
| H-3 | `totalFees` uint64 형변환 + 0.7.6 덧셈 오버플로 → 수수료 손실·잠김 | **혼자** (위험도 계산은 힌트 후) |
| H-4 | 환불 빈칸(`address(0)`)이 `players.length`에 포함 → 상금 과다 계산 | 힌트 질문 후 함수 두 개를 엮어서 |
| M-1 | `enterRaffle` 이중 반복문 → 가스 DoS | 힌트 질문 후 |
| M-2 | `withdrawFees` 잔액 엄격 비교 → selfdestruct로 잠김 | **혼자** |
| L-1 | `getActivePlayerIndex`가 0번 참가자와 비참가자를 구분 못 함 | 힌트 질문 후 |
| I-3 | `_isActivePlayer` 미사용 (dead code) | 처음엔 "internal이라 false만 반환"으로 오해 → 수정 |

**기준점: 혼자 2개, 힌트로 6개.** 다음 감사(First Flight)에서 이 비율을 비교한다.

## PoC 4개에서 배운 것
- **assert 없는 테스트의 PASS는 아무것도 증명하지 않는다.** 처음 재진입 PoC는 assert가 없어서 공격이 실패해도 PASS였다. `Unused local variable` 경고가 힌트였다. 준비 → 실행 → **확인**.
- 재진입 trace(`-vvvv`): `refund(4)` → `receive` → `refund(4)`… 계단 5단. 래플 0, 공격자 5 ETH (내 1 + 남의 4).
- 가스 측정: `gasStart = gasleft()` → 호출 → `gasStart - gasleft()`. 100명 6,559,654 → 다음 100명 19,236,787 (약 2.9배). 비교 횟수는 4,950 → 19,900(4배)이지만 push 같은 고정 비용 때문에 배수가 줄어든다.
- 오버플로 정확한 값: 0.8 + 17.8 = 18.6 ETH − 18.446744073709551616 ETH = **0.153255926290448384 ETH** (로그와 한 자리까지 일치). 그 뒤 `withdrawFees`는 영원히 revert.
- 약한 난수: 공격자가 같은 공식을 미리 계산해 당첨되는 시각에만 `selectWinner` 호출. 실제 체인에선 공격 컨트랙트로 블록마다 시도.
- 이 저장소의 forge-std가 옛날 버전 → `console.log`가 `unknown selector`로 실패 → `emit log_named_uint("이름", 값)`으로 대체.
- 0.7.6 테스트에서 `uint256`과 `address`를 비교하면 타입 에러. 자리 번호는 번호끼리.
- 모르는 문법은 같은 파일의 **기존 테스트**에서 비슷한 줄을 찾는다 (`puppyRaffle.previousWinner()`).

## 보고서 쓰며 배운 것
- 제목 = **원인 + 영향**. 비워 두지 않는다.
- Description에 문제 줄 `@>` 표시. 함수 전체가 아니라 문제 줄만.
- Impact는 **숫자로** (2~3배 → 6.56M → 19.24M gas), 그리고 **연결 피해**까지 (오버플로 → 출금 잠김).
- PoC: 공격 순서 문장 + 실행 명령 + 깨끗한 코드 (연습용 주석 삭제). 순서 설명과 코드가 일치해야 한다.
- Mitigation은 **코드(diff)**로. "이 검사의 **원래 의도**가 뭐였나?"를 생각하면 더 정확해진다 (M-2: 잔액 비교 대신 `players.length == 0`).
- **한 항목 = 원인 하나.**
- 보고서 쓰기는 버그 찾기와 **다른 기술**. H-1은 제목이 비어 있었고, H-3은 원인·영향·연결 피해가 다 들어갔다 (1시간 반 사이).

## 심각도는 어떻게 주장하나
- "개발자 잘못이니 낮춘다"는 근거가 안 된다. 모든 버그는 개발자 잘못. 기준은 **영향 × 가능성**.
- H-4: 공격자 없이 **정상 환불만으로** 발생(가능성 높음) + 수수료가 상금으로 잘못 나가고 `withdrawFees` 잠김(영향 높음) → High.
- 실제 CodeHawks 판정(2023-10 Puppy Raffle): 이 버그는 **High, Valid**. "직접 훔치는 게 아니니 Low"로 낸 제출물은 인정되지 않음. **돈이 잘못 가거나 묶이는 것도 자금 피해.**

## 새로 안 것
- `_safeMint`: ERC721 발행. 받는 쪽이 컨트랙트면 `onERC721Received`를 호출 → **외부 호출**. 당첨자 컨트랙트가 거부하면 추첨이 막힌다 (King과 같은 DoS 패턴).
- 0 주소 당첨: 상금 송금은 되지만 `_safeMint(address(0))`가 revert → 트랜잭션 전체 취소 (돈은 안 사라짐, 추첨 실패).
- immutable vs constant: constant는 **컴파일할 때**, immutable은 **배포할 때** 코드에 새겨진다. constructor 인자로 받는 `raffleDuration`은 immutable.
- 중복 검사를 mapping + `raffleId`로 하면 사람 수와 상관없이 O(1). 그리고 "지갑을 여러 개 만들 수 있으니 중복 검사가 의미 있나?"처럼 **설계 자체를 의심**하는 것도 감사.
