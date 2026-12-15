# Lottery 압축: 약한 난수, VRF 흐름, event, checkUpkeep, 테스트 기법 (2026-12-15)

> 배포 스크립트·VRF 구독은 건너뛰고, **감사에 필요한 것**만: 왜 VRF인가, 요청 → 콜백 구조, 테스트 기법.
> 진짜 Chainlink VRF 대신 흐름이 같은 **직접 만든 Mock 코디네이터** 사용.

## 블록체인에서 공정한 추첨이 어려운 이유
```solidity
uint256 winner = uint256(keccak256(abi.encode(block.timestamp, block.prevrandao, msg.sender))) % players.length;
```
- 재료가 전부 **미리 알 수 있거나 조작 가능**하다.
- 공격: **공격 컨트랙트**가 같은 트랜잭션 안에서 같은 공식으로 먼저 계산 → 내가 당첨일 때만 호출, 아니면 revert. 같은 tx 안에서 `block.timestamp`는 모두 같은 값.
- 검증자는 timestamp를 조금 조작할 수도 있다.
- Puppy Raffle의 대표 High, Ethernaut Coin Flip.

## VRF: 요청 → (나중에) 콜백
```
① performUpkeep()       → 코디네이터에 난수 요청 → requestId, 상태 CALCULATING
      ... 블록이 지남 ...
② 코디네이터           → raffle.rawFulfillRandomWords(requestId, 난수)
③ 콜백                 → 난수 % 참가자 수 = 당첨자 → 상금 송금 → 다시 OPEN
```
요청하는 순간에는 결과를 아무도 모른다 → 미리 계산 불가.

## event / emit = 영수증 양식 / 영수증 출력
```solidity
event RaffleEntered(address indexed player);   // 양식 (선언만, 아무 일 안 함)
emit RaffleEntered(msg.sender);                // 출력 (실제 기록)
```
- storage가 아니라 **트랜잭션 로그**에 남는다. 컨트랙트는 못 읽고 바깥(프론트, 이더스캔, 감사자)이 읽는다. storage보다 훨씬 싸다.
- `indexed` → 검색 가능 (topics에 들어감).
- emit을 지우면: 참가는 되고 `getPlayer`로 확인도 되지만, 바깥이 알아채지 못한다. 감사에선 **Missing events (Low/Info)**.

## 언제 막기 vs 누가 막기
```solidity
function checkUpkeep() public view returns (bool upkeepNeeded) {
    bool timeHasPassed = (block.timestamp - s_lastTimeStamp) >= i_interval;
    bool isOpen = s_raffleState == RaffleState.OPEN;
    bool hasPlayers = s_players.length > 0;
    upkeepNeeded = timeHasPassed && isOpen && hasPlayers;
}

function performUpkeep() external {                        // 아무나 불러도 됨
    if (!checkUpkeep()) revert Raffle__UpkeepNotNeeded();   // "언제"를 막음
    s_raffleState = RaffleState.CALCULATING;
    uint256 requestId = i_vrfCoordinator.requestRandomWords();
    emit RequestedRaffleWinner(requestId);
}

function rawFulfillRandomWords(uint256, uint256 randomWord) external {
    if (msg.sender != address(i_vrfCoordinator)) revert Raffle__OnlyCoordinatorCanFulfill();   // "누가"를 막음
    uint256 indexOfWinner = randomWord % s_players.length;
    address payable winner = s_players[indexOfWinner];
    s_recentWinner = winner;                          // Effects 먼저
    s_players = new address payable[](0);
    s_raffleState = RaffleState.OPEN;
    s_lastTimeStamp = block.timestamp;
    emit WinnerPicked(winner);
    (bool success, ) = winner.call{value: address(this).balance}("");   // Interaction 마지막 (CEI)
    if (!success) revert Raffle__TransferFailed();
}
```
| 막는 방식 | 예 | 기준 |
|---|---|---|
| 누가 | `onlyOwner`, `msg.sender != 코디네이터` | 호출자 |
| 언제 | `if (!checkUpkeep()) revert` | 시간, 상태, 참가자 |
- 시간 조건이 없으면: 혼자 참가 후 바로 추첨 → 무조건 당첨, 또는 계속 추첨 걸어 참가 방해.
- 콜백 검사가 없으면: 공격자가 **원하는 난수를 직접 넣어** 당첨. VRF가 무의미해진다.
- Automation 비유: checkUpkeep = 시계 보기(무료), performUpkeep = 마감 정산 시작(트랜잭션).

## 상태(enum)
- OPEN → (performUpkeep) CALCULATING → (콜백) OPEN.
- CALCULATING 동안: 추첨 두 번 걸기, 결과 보고 참가하기를 막는다.
- enum은 숫자: OPEN = 0, CALCULATING = 1. **선언만 하면 첫 값**. 감사: 첫 값이 위험한 상태면 초기화 누락 시 그 상태로 시작.

## 당첨자 = 난수 % 참가자 수
- `%` = 나머지. 어떤 난수든 `% 3`은 0, 1, 2 중 하나 → 항상 있는 자리 번호.
- 7 % 3 = 1 → `players[1]`, 9 % 3 = 0 → `players[0]`.
- 공식이 단순하니 **난수만 알면 당첨자를 안다** → 난수를 미리 못 알게 하는 게 VRF.

## 테스트 기법 4개
```solidity
// 1. 정확히 이 에러로 revert
vm.expectRevert(Raffle.Raffle__SendMoreToEnterRaffle.selector);

// 2. 이벤트 확인: 견본을 먼저 보여 주고 진짜 호출
vm.expectEmit(true, false, false, false, address(raffle));
emit RaffleEntered(PLAYER);          // 견본 (테스트 컨트랙트에도 같은 event 선언 필요)
raffle.enterRaffle{value: FEE}();    // 진짜 영수증

// 3. 시간·블록 건너뛰기 (세트로)
vm.warp(block.timestamp + INTERVAL + 1);
vm.roll(block.number + 1);

// 4. 이벤트에서 값 꺼내기 (return 안 하는 값)
vm.recordLogs();
raffle.performUpkeep();
Vm.Log[] memory entries = vm.getRecordedLogs();
uint256 requestId = uint256(entries[0].topics[1]);   // [0] = 이벤트 이름, [1] = 첫 indexed 값
```
- "막히는지" 테스트는 항상 3줄: ① `vm.prank(누가)` ② `vm.expectRevert(에러.selector)` ③ 호출.
- `-vvvv`로 trace를 보면 견본 emit과 진짜 emit 두 줄이 보인다.
- `assertTrue(x)` = `assertEq(x, true)`, `assertFalse(x)` = `assertEq(x, false)`.
- `hoax(addr, amt)` = deal + prank.
- `vm.roll`은 checkUpkeep에는 필요 없지만, 시간이 흐르면 블록도 쌓이는 현실에 맞추는 습관.

## 감사 관점
- 난수를 블록 값으로 만들면 → 약한 난수 (High).
- 콜백/오라클 응답 함수에 **보내는 사람 검사**가 있나.
- 상태 머신: 기다리는 구간(CALCULATING)에 막아야 할 함수가 다 막혀 있나.
- 상금 송금 전 상태 정리(CEI), 송금 실패 처리.
- 중요한 상태 변화에 event가 있나.
