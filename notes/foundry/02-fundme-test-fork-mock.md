# Foundry Fund Me: 테스트, msg.sender, 포크, remappings, Mock (2026-12-13)

> Remix에서 완성한 FundMe([최종 코드](../solidity/07-constant-immutable-error-receive.md))를 Foundry로 옮겨서 테스트로 증명하기.
> [흐름 지도](00-flow-map.md)의 둘째 칸부터.

## ① 프로젝트로 옮기기
```bash
forge init foundry-fund-me && cd foundry-fund-me
rm src/Counter.sol test/Counter.t.sol script/Counter.s.sol
# src/FundMe.sol, src/PriceConverter.sol 붙여넣기
forge build
```
- 처음 PriceConverter는 interface를 **파일 안에 직접** 써 둬서 Chainlink 설치 없이 빌드됐다.
- 빌드 경고 `unsafe-typecast` (`uint256(answer)`): `int256` 가격이 음수면 **엄청 큰 수**로 바뀐다. 감사 포인트.

## ② 첫 테스트와 owner 함정
```solidity
contract FundMeTest is Test {
    FundMe fundMe;

    function setUp() external {            // 테스트 하나하나 직전마다 실행 → 매번 새 FundMe
        fundMe = new FundMe(/* 가격피드 주소 */);
    }

    function testMinimumDollarIsFive() public view {
        assertEq(fundMe.MINIMUM_USD(), 5e18);
    }

    function testOwnerIsMsgSender() public view {
        assertEq(fundMe.i_owner(), address(this));   // msg.sender로 쓰면 FAIL
    }
}
```
처음엔 `assertEq(fundMe.i_owner(), msg.sender)`로 써서 FAIL:
```
0x7FA9385b...1496 != 0x1804c8AB...1f38
```

### msg.sender 호출 사슬
```
0x1804 (Foundry가 테스트를 돌릴 때 쓰는 기본 호출자)
  │ setUp(), test함수() 를 부른다
  ▼
0x7FA9 (FundMeTest 컨트랙트 자신 = address(this))
  │ new FundMe()        → FundMe 생성자 안: msg.sender = 0x7FA9 → i_owner
  │ fundMe.fund()       → fund() 안: msg.sender = 0x7FA9 → 장부의 키
  ▼
FundMe
```
- **규칙 하나:** msg.sender = 지금 실행 중인 함수를 **바로 앞에서 부른 자**.
- 그 줄이 **어느 컨트랙트 코드 안에 적혀 있나** = 누가 실행하나.
- **배포한 자**(i_owner, 한 번 정해지고 고정)와 **호출한 자**(fund를 부를 때마다 새로)는 별개의 사건. 테스트에서는 둘 다 테스트 컨트랙트가 해서 주소가 같았을 뿐.
- 확인 습관: `console.log(msg.sender); console.log(address(this));` + `forge test -vv`

## ③ 가격피드 주소를 constructor로 받기 (리팩터링)
"전화번호 릴레이": 번호를 코드에 박지 않고, 배포할 때 받아서 끝까지 넘겨준다.
```
new FundMe(번호) → constructor → s_priceFeed
  → fund(): msg.value.getConversionRate(s_priceFeed)
    → getPrice(priceFeed) → priceFeed.latestRoundData()
```
```solidity
// PriceConverter
function getPrice(AggregatorV3Interface priceFeed) internal view returns (uint256) {
    (, int256 answer, , , ) = priceFeed.latestRoundData();
    return uint256(answer) * 1e10;
}
function getConversionRate(uint256 ethAmount, AggregatorV3Interface priceFeed) internal view returns (uint256) {
    uint256 ethPrice = getPrice(priceFeed);      // 받은 걸 그대로 넘기기 (처음에 빠뜨림)
    return (ethPrice * ethAmount) / 1e18;
}

// FundMe
AggregatorV3Interface private s_priceFeed;
constructor(address priceFeed) {
    i_owner = msg.sender;
    s_priceFeed = AggregatorV3Interface(priceFeed);
}
```
- `using for`: `msg.value.getConversionRate(s_priceFeed)` → 첫 인자 `msg.value`, 둘째 인자 `s_priceFeed`.

## ④ 로컬 vs 포크 실험
```solidity
function testFundUpdatesData() public {
    fundMe.fund{value: 1e18}();
    assertEq(fundMe.addressToAmountFunded(address(this)), 1e18);   // fund를 부른 건 테스트 컨트랙트
}
```
| 실행 | 결과 | 이유 |
|---|---|---|
| `forge test --mt testFundUpdatesData` | FAIL | 로컬 체인의 0x694A 자리는 **코드 없는 빈 집** → latestRoundData 대답 없음 → revert |
| `... --fork-url https://ethereum-sepolia-rpc.publicnode.com` | PASS | Sepolia 상태를 빌려와서 그 주소에 **진짜 Chainlink 코드가 있음** |

## ⑤ 치트코드 3개: 가짜 유저 만들기
```solidity
address alice = makeAddr("alice");        // 이름표 붙은 가짜 주소

function setUp() external {
    ...
    vm.deal(alice, 10e18);                 // alice 잔액을 10 ETH로 "덮어쓰기"
}

function testFundUpdatesDataForAlice() public {
    vm.prank(alice);                       // 다음 호출 한 번만 msg.sender = alice
    fundMe.fund{value: 1e18}();
    assertEq(fundMe.addressToAmountFunded(alice), 1e18);
}
```
| 치트코드 | 조작하는 것 |
|---|---|
| `makeAddr("alice")` | 주소 (이름으로 만든 가짜 주소, 지갑은 비어 있음) |
| `vm.deal(addr, amt)` | 잔액 (보내 주는 게 아니라 **설정**. 3 ETH 있어도 10이 됨) |
| `vm.prank(addr)` | **다음 호출 한 번**의 msg.sender (여러 번이면 `startPrank`/`stopPrank`) |
- deal 없이 돌리면 `EvmError: Revert`: 0 ETH 지갑으로 1 ETH를 보낼 수 없다.
- prank를 해도 `i_owner`는 안 바뀐다. 배포는 이미 끝난 사건.

## ⑥ remappings: import 주소의 별명표
```bash
forge install smartcontractkit/chainlink-brownie-contracts@1.1.1
```
```solidity
import {AggregatorV3Interface} from "@chainlink/contracts/src/v0.8/shared/interfaces/AggregatorV3Interface.sol";
```
```toml
# foundry.toml [profile.default]
remappings = ["@chainlink/contracts/=lib/chainlink-brownie-contracts/contracts/"]
```
- `@chainlink`는 **실제 폴더 이름이 아니다.** 별명표가 없으면 컴파일러가 프로젝트 폴더에서 `@chainlink/...`를 글자 그대로 찾다가 `Error (6275): File not found`.
- Foundry는 `lib/` 안 폴더 이름으로 별명을 **자동**으로 만든다 (`forge-std/` → `lib/forge-std/src/`). 그래서 `import "forge-std/Test.sol"`은 처음부터 됐다.
- Chainlink는 자동 별명이 `chainlink-brownie-contracts/`라서 코드의 `@chainlink/contracts/`와 이름이 안 맞음 → 직접 한 줄 추가.
- Remix는 `@chainlink`를 보면 npm에서 알아서 받아 와서 이 단계가 없었다.

## ⑦ Mock: 가짜 가격 피드
```solidity
// test/mocks/MockV3Aggregator.sol
contract MockV3Aggregator {
    int256 public answer;
    constructor(int256 _answer) { answer = _answer; }

    function latestRoundData() external view returns (uint80, int256, uint256, uint256, uint80) {
        return (0, answer, 0, block.timestamp, 0);   // FundMe는 2번째 값만 쓴다
    }
}
```
```solidity
// setUp
MockV3Aggregator mock = new MockV3Aggregator(2000e8);   // ETH = 2000달러, Chainlink처럼 소수점 8자리
fundMe = new FundMe(address(mock));
```
- `forge test -vv` (포크 없이) → 4개 전부 PASS.
- **왜 `2000e8`?** 진짜 ETH/USD 피드가 8자리로 주고, PriceConverter가 `* 1e10`으로 18자리를 맞추기 때문. Mock은 진짜와 **같은 형식**이어야 한다.
  - `2000e18`로 넣으면 가격이 100억 배로 부풀어서 아주 적은 ETH도 5달러 기준을 통과 → **틀린 코드인데 PASS**.
- **FundMe는 왜 가짜인지 모르나?** 호출은 `latestRoundData()`의 **4바이트 selector**로 간다. 받는 쪽에 그 함수만 있으면 대답한다. interface는 "이 함수가 있다고 믿겠다"는 약속일 뿐.

## 다음
- [HelperConfig, withdraw 테스트, storage](03-helperconfig-withdraw-storage.md)

## 감사 관점
- 외부 가격 형변환 줄(`uint256(answer)`) = 의심할 자리. `answer > 0`, `updatedAt`(오래된 가격) 확인이 있나.
- 피드마다 decimals가 다를 수 있다(8, 18). 하나로 가정한 계산은 버그.
- 팩토리 컨트랙트가 배포하면 owner = 팩토리 주소 → 아무도 withdraw를 못 하는 버그 가능.
- Mock 테스트가 PASS해도, Mock 형식이 진짜와 다르면 의미 없는 PASS.
