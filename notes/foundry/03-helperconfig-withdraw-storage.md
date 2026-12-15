# Fund Me 마무리: HelperConfig, broadcast와 owner, withdraw 테스트, storage (2026-12-15)

> [흐름 지도](00-flow-map.md)에서 Mock 다음 칸. 앞 단계: [Fund Me 테스트·포크·Mock](02-fundme-test-fork-mock.md)

## HelperConfig = 지점별 거래처 목록
"Sepolia면 진짜 Chainlink, 로컬이면 Mock"을 **`block.chainid`**로 자동 선택한다.
| 체인 | chainid |
|---|---|
| Sepolia | 11155111 |
| 로컬 (Anvil, forge test) | 31337 |

```solidity
// script/HelperConfig.s.sol
contract HelperConfig is Script {
    struct NetworkConfig { address priceFeed; }
    NetworkConfig public activeNetworkConfig;

    constructor() {
        if (block.chainid == 11155111) activeNetworkConfig = getSepoliaEthConfig();
        else activeNetworkConfig = getOrCreateAnvilEthConfig();
    }

    function getSepoliaEthConfig() public pure returns (NetworkConfig memory) {
        return NetworkConfig({priceFeed: 0x694AA1769357215DE4FAC081bf1f309aDC325306});
    }

    function getOrCreateAnvilEthConfig() public returns (NetworkConfig memory) {
        if (activeNetworkConfig.priceFeed != address(0)) return activeNetworkConfig;  // 이미 만들었으면 재사용 (선언만 하면 0 주소)
        vm.startBroadcast();
        MockV3Aggregator mock = new MockV3Aggregator(2000e8);
        vm.stopBroadcast();
        return NetworkConfig({priceFeed: address(mock)});
    }
}

// script/DeployFundMe.s.sol
contract DeployFundMe is Script {
    function run() external returns (FundMe) {
        HelperConfig helperConfig = new HelperConfig();          // broadcast 밖 → 진짜 트랜잭션 아님
        address priceFeed = helperConfig.activeNetworkConfig();
        vm.startBroadcast();
        FundMe fundMe = new FundMe(priceFeed);
        vm.stopBroadcast();
        return fundMe;
    }
}

// test setUp: 테스트와 실제 배포가 같은 스크립트를 거친다
DeployFundMe deployFundMe = new DeployFundMe();
fundMe = deployFundMe.run();
```
- `forge test` → Mock 사용 / `forge test --fork-url <Sepolia RPC>` → 진짜 주소. **같은 테스트가 둘 다 PASS.**
- 가스 비교 (`testFundUpdatesData`): Mock 113,213 / 포크 126,369. 진짜 피드는 프록시 → 집계 컨트랙트로 한 번 더 건너가고 cold SLOAD가 더 많다. 포크는 네트워크라 1ms → 1s.

## broadcast 안에서 배포하면 owner는?
예측: "DeployFundMe가 배포하니까 i_owner = DeployFundMe 주소" → **실제는 0x1804 (Foundry 기본 호출자)**.
```
vm.startBroadcast();
new FundMe(...);   ← broadcast 안: "지갑이 서명해서 보낸 트랜잭션"으로 기록 → 배포자 = 지갑
vm.stopBroadcast();
```
- broadcast가 없으면 배포자 = DeployFundMe 컨트랙트 → owner가 스크립트 컨트랙트 → **아무도 withdraw 못 함** (팩토리 owner 버그와 같은 모양).
- 실제 Sepolia 배포에선 `--account`로 넣은 **내 지갑**이 owner가 된다. 테스트에선 지갑이 없으니 0x1804.
- 그래서 `assertEq(fundMe.i_owner(), msg.sender)`가 다시 정답 (테스트 함수의 msg.sender도 0x1804).

## withdraw 테스트: 준비 → 실행 → 확인
```solidity
function testOnlyOwnerCanWithdraw() public {
    vm.prank(alice);
    vm.expectRevert();          // 다음 호출은 revert돼야 한다
    fundMe.withdraw();
}

function testWithdrawWithSingleFunder() public {
    // 준비
    vm.prank(alice);
    fundMe.fund{value: 1e18}();
    uint256 startingOwnerBalance = fundMe.i_owner().balance;   // 기준점은 사건 "전에"
    uint256 startingFundMeBalance = address(fundMe).balance;
    // 실행
    vm.prank(fundMe.i_owner());
    fundMe.withdraw();
    // 확인
    assertEq(address(fundMe).balance, 0);
    assertEq(fundMe.i_owner().balance, startingOwnerBalance + startingFundMeBalance);
}
```
- 편의점 시재 점검: 정산 **전에** 금고·지갑을 적어 두고, 정산 **후** 비교.
- `address(fundMe).balance;`만 쓰면 읽고 버린다. 변수에 저장하고 assert로 비교해야 검사가 된다.
- starting을 withdraw **뒤에** 적으면: 100 → 101을 starting으로 적고 101 == 102 비교 → FAIL.

## storage 슬롯
```bash
forge inspect FundMe storageLayout
```
| slot | 변수 | 비고 |
|---|---|---|
| 0 | s_priceFeed | interface지만 내용은 주소 (20바이트) |
| 1 | funders | **길이만**. 원소는 `keccak256(1)`번 칸부터 |
| 2 | addressToAmountFunded | **비어 있음**. 값은 `keccak256(키, 2)`번 칸 |
- `MINIMUM_USD`(constant), `i_owner`(immutable)는 **바이트코드에 박혀서** 슬롯이 없다 → SLOAD 안 함 → 싸다.
- 이름 규칙: `s_` = storage(비쌈), `i_` = immutable, 대문자 = constant.
- `private`도 `cast storage <주소> 0`으로 누구나 읽는다. private ≠ 비밀 (Ethernaut Vault).

## 감사 관점
- **Gas:** `s_priceFeed`는 constructor에서 한 번만 쓰고 안 바뀜 → `immutable`로 만들 수 있다. 지금은 `fund()`마다 cold SLOAD 2,100 gas.
- 배포 스크립트가 broadcast 없이 배포하면 owner가 스크립트 컨트랙트가 된다.
