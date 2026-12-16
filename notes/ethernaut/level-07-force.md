# Ethernaut Level 7: Force

> 한 줄 요약: **receive/fallback/payable이 없어도 `selfdestruct`로 ETH를 강제로 밀어 넣을 수 있다. 잔액(`address(this).balance`)을 믿는 로직은 깨진다.**

## 목표
아무 코드도 없는 컨트랙트의 잔액을 0보다 크게

## 생각 순서
1. Force에는 receive도, fallback도, payable 함수도 없다 → 평범하게 보내면 revert.
2. 처음 보는 기능: `selfdestruct(주소)` = 자기 잔액 전부를 지정 주소로 보내며 폐기. **받는 쪽 코드를 실행하지 않는다** (문을 두드리지 않고 벽 너머로 던짐).
3. 다른 강제 입금: 배포 **전에** 주소로 미리 송금(주소는 배포자 + nonce로 계산 가능), 블록 보상 주소 지정.
4. Force에는 출금 함수가 없으니 밀어 넣은 돈은 **영원히 잠김**(locked ether).

## 풀이
```solidity
contract ForceAttack {
    constructor() payable {}
    function attack(address payable target) external { selfdestruct(target); }
}
```
```bash
forge create src/ForceAttack.sol:ForceAttack --value 0.001ether --rpc-url http://127.0.0.1:8545 --unlocked --from 0xf39F...2266 --broadcast
cast send <ForceAttack> "attack(address)" <인스턴스> --rpc-url http://127.0.0.1:8545 --unlocked --from 0xf39F...2266
```
- 실수: `"attack(0x1F70...)"`처럼 따옴표 안에 값을 넣음 → 따옴표 안은 **함수 시그니처(타입)**, 값은 뒤에 따로.
- `selfdestruct`는 deprecated 경고가 뜨지만 **ETH 강제 송금은 여전히 동작**.

## 내가 떠올린 것 → 실제 공격 유형
"돈을 희생해서라도 조건을 부수는 게 이득이면 하는 해커가 있겠다"
- **Griefing(방해):** 공격자는 못 벌어도 남에게 큰 피해. 예: "잔액이 정확히 10 ETH면 지급" 게임에 1 wei → 영원히 안 맞음 → 전원 자금 잠김. 보통 Medium.
- **Donation(기부) 공격:** 밀어 넣은 것보다 더 벌어 감. 예: 볼트 지분 가격 = 잔액 ÷ 지분 → 첫 예금자가 기부로 가격을 올려 다음 예금자 지분을 반올림 0으로 (ERC4626 인플레이션 공격).
- 감사 질문: **공격자 비용 vs 피해자 손실.**

## 감사 체크
- `address(this).balance`를 판단 근거로 쓰지 않나 → 내부 장부 변수(`totalDeposits`)로
- receive가 없다고 "우리가 받은 돈 = 잔액"이라 가정하지 않나
