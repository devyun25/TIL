# Fund Me 중반: owner, onlyOwner, withdraw, 재진입, library

> 한 줄 요약: 돈이 나가는 함수는 **누가 부를 수 있나(onlyOwner)**, **장부와 금고가 맞나(상태 일치)**, **외부로 보내기 전에 상태를 정리했나(순서)** 세 가지를 본다.

## 핵심 개념 한 장 요약

| 조각 | 한 줄 |
|---|---|
| constructor | 배포할 때 **딱 한 번** 실행. 그때의 `msg.sender`(배포자)를 `owner`로 적는다 |
| modifier | 함수 앞에 세우는 **경비원**. `_;` = "통과하면 여기서 원래 함수 실행" |
| onlyOwner | `require(msg.sender == owner)`. 빠지면 **아무나** 돈을 빼 간다 |
| withdraw | ① 장부 0 → ② 명단 비우기 → ③ 돈 보내기 (`call`) |
| call | 실패해도 자동 취소 없이 `false`만 준다 → `require(callSuccess)` 필수 |
| 순서 (CEI) | 상태 먼저, 외부로 보내기는 마지막. 반대면 **재진입 공격** |
| library | 상태 없는 함수 모음. `using Lib for uint256;` → `x.f()` = `Lib.f(x)` |
| locked ether | 출금 함수 없이 배포된 컨트랙트의 돈은 **영원히** 못 꺼낸다 |

## 전체 코드

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.18;

interface AggregatorV3Interface {
    function latestRoundData() external view returns (uint80, int256, uint256, uint256, uint80);
}

library PriceConverter {
    function getPrice() internal view returns (uint256) {
        AggregatorV3Interface priceFeed = AggregatorV3Interface(0x694AA1769357215DE4FAC081bf1f309aDC325306);
        (, int256 answer, , , ) = priceFeed.latestRoundData();
        return uint256(answer) * 1e10;
    }

    function getConversionRate(uint256 ethAmount) internal view returns (uint256) {
        uint256 ethPrice = getPrice();
        return (ethPrice * ethAmount) / 1e18;
    }
}

contract FundMe {
    using PriceConverter for uint256;

    uint256 public minimumUsd = 5e18;
    address[] public funders;
    mapping(address => uint256) public addressToAmountFunded;
    address public owner;

    constructor() {
        owner = msg.sender;
    }

    function fund() public payable {
        require(msg.value.getConversionRate() >= minimumUsd, "Not enough ETH");
        funders.push(msg.sender);
        addressToAmountFunded[msg.sender] += msg.value;
    }

    function withdraw() public onlyOwner {
        for (uint256 i = 0; i < funders.length; i++) {      // ① 장부 비우기
            address funder = funders[i];
            addressToAmountFunded[funder] = 0;
        }
        funders = new address[](0);                           // ② 명단 비우기
        (bool callSuccess, ) = payable(msg.sender).call{value: address(this).balance}("");   // ③ 돈 보내기
        require(callSuccess, "Call failed");
    }

    modifier onlyOwner() {
        require(msg.sender == owner, "Not owner");
        _;
    }
}
```

---

## 1. constructor와 owner

```solidity
address public owner;
constructor() {
    owner = msg.sender;
}
```
- 배포하는 순간 **딱 한 번** 실행되고, 그 뒤로는 아무도 다시 부를 수 없다.
- 비유: 가게를 처음 열 때 사업자등록증에 대표 이름을 한 번 적는 것.

### `owner`와 `msg.sender`는 다르다 (헷갈렸던 것)
| | 값 | 언제 정해지나 |
|---|---|---|
| `owner` | 배포자 | constructor가 **한 번** 적음. 그 뒤 고정 |
| `msg.sender` | **지금 이 함수를 부른 사람** | 호출할 때마다 새로 |

경비원이 하는 비교 = "지금 부른 사람 == 적어 둔 주인?"

## 2. modifier와 onlyOwner

```solidity
modifier onlyOwner() {
    require(msg.sender == owner, "Not owner");
    _;
}

function setNumber(uint256 n) public onlyOwner { secretNumber = n; }
```
실제로는 이렇게 합쳐져 실행된다.
```solidity
function setNumber(uint256 n) public {
    require(msg.sender == owner, "Not owner");   // 경비원
    secretNumber = n;                            // ← _; 자리
}
```

### 실험: OwnerTest (Remix VM)
- 계정 1로 배포 → `owner` = 계정 1
- 계정 1로 `setNumber(7)` → 성공
- 계정 2로 `setNumber(9)` → **`Not owner`로 revert**, 값은 7 그대로
- `onlyOwner`를 지우고 다시 배포 → 계정 2가 `setNumber(9)` **성공** (도둑 실험)

> **감사 포인트:** 돈이 나가는 함수에 접근 제어가 없으면 Critical/High. withdraw는 돈을 `msg.sender`(부른 사람)에게 보내니, onlyOwner가 빠지면 **부른 사람이 잔액 전부를 가져간다.** "owner 변수가 있으니 괜찮다"는 착각. 확인하는 코드가 없으면 변수는 의미 없다.
>
> 웹의 **인가 검사**(너 이거 해도 돼?)와 같은 개념이다. CSRF/IDOR에서 본 "로그인만 보고 소유자는 안 봄"과 같은 구멍.

## 3. withdraw 세 단계

### ① 장부 비우기: for 반복문
```solidity
for (uint256 i = 0; i < funders.length; i++) {
    address funder = funders[i];
    addressToAmountFunded[funder] = 0;
}
```
- mapping은 **키 목록이 없고 "전체 지우기"도 없다.** 그래서 명단(배열)을 보며 한 명씩 0으로.
- 이게 배열과 mapping을 같이 들고 다니는 이유.

### ② 명단 비우기
```solidity
funders = new address[](0);   // 길이 0짜리 새 배열로 통째로 교체
```
이후 `funders(0)` → revert (0번 칸이 없음).

### ③ 돈 보내기: call
```solidity
(bool callSuccess, ) = payable(msg.sender).call{value: address(this).balance}("");
require(callSuccess, "Call failed");
```
| 조각 | 뜻 |
|---|---|
| `address(this).balance` | 이 컨트랙트가 가진 ETH 전부 |
| `payable(msg.sender)` | 받는 사람. ETH를 받으려면 payable 주소 |
| `.call{value: 금액}("")` | 그 주소로 ETH를 실어 **빈 메시지** 전송 |
| `(bool callSuccess, )` | 결과 두 개 중 성공 여부만 받음 (`latestRoundData`처럼 쉼표로 비움) |

### 실험: PiggyBank (Remix VM, 가격 확인 없는 저금통)
- 계정 2가 5 ETH, 계정 3이 3 ETH 입금 → Balance **8 ETH**
- 계정 2가 withdraw → `Not owner`
- 계정 1이 withdraw → 계정 1 잔액 100 → **107.999 ETH** (8 들어오고 가스 약 0.001)
- Balance 0, `funders(0)` revert, `addressToAmountFunded(계정2)` 0

### 실험: FundMe2 (Sepolia)
- deploy(블록 12299583) → fund 0.01 ETH(12299586) → withdraw(12299589), Balance 0
- withdraw에도 `logs: 1` → 우리 코드엔 이벤트가 없지만 ETH 이동이라 **EIP-7708 Transfer 로그**가 자동 생성
- Sourcify, Blockscout, Routescan 검증 성공

---

## 4. 돈을 받는 쪽이 "코드"일 수 있다 (6, 7, 8번의 뿌리)

- **일반 지갑(EOA):** 받기만 한다.
- **컨트랙트:** 받는 순간 자기 코드(`receive`)를 실행할 수 있다. 받기 거부, 시간이 걸리는 일, **다시 주문하기**까지 가능.
- 비유: 사람 집에 온 택배 vs 받자마자 프로그램을 돌리는 로봇 창고.

### call 결과를 확인 안 하면 (상태 불일치)
`require(callSuccess)`가 없을 때 송금이 실패하면:
1. 장부와 명단은 이미 0
2. 송금 실패 → `false`
3. 아무도 확인 안 함 → 거래는 "성공"
4. **기록은 다 지워졌는데 돈은 금고에 그대로**

`require`가 있으면 `false`일 때 전부 되돌린다.

### transfer / send / call
| | 받는 쪽에 주는 가스 | 실패하면 | 권장 |
|---|---|---|---|
| `transfer` | 2300 고정 | 자동 revert | X |
| `send` | 2300 고정 | `false` | X |
| `call` | 넉넉하게 | `false` → **require로 직접 확인** | O |

- 2300 = 택배기사가 2.3초만 기다려 주는 것. 받는 쪽이 컨트랙트라 일을 좀 하면 시간 초과로 실패.
- 업그레이드로 연산 비용이 바뀌면 예전엔 되던 게 갑자기 실패할 수 있다. (Sepolia 송금 가스가 21,000 → 204,600이 된 것처럼, **가스 규칙은 바뀐다**)

### 장부 두 개 (헷갈렸던 것)
| | 코드 | 담고 있는 것 |
|---|---|---|
| 명단 | `funders` (배열) | 넣은 사람 **주소** |
| 금액 장부 | `addressToAmountFunded` (mapping) | 각자 **얼마** |

### ①(금액 장부 비우기)을 빼먹으면: 상태 불일치
| 시점 | 금고 | 장부: 계정 2 | 장부: 계정 3 |
|---|---|---|---|
| 입금 후 | 8 ETH | 5 | 3 |
| withdraw (① 빠짐) | **0** | **5** (그대로) | **3** (그대로) |

- 다음 회차 기록이 틀어진다 (`+=`라 계정 2가 1 넣으면 6으로 기록).
- 장부를 믿는 다른 기능(예: refund)이 있으면 **이번에 안 넣은 사람이 예전 장부만큼 다른 사람 돈을 받아 간다.**
- 원칙: **돈을 옮기면 장부도 같이 맞춘다.**

---

## 5. 재진입 공격 (Reentrancy)과 순서

```solidity
// 위험: 돈 먼저, 장부는 나중에
function refund() public {
    uint256 amount = ledger[msg.sender];
    payable(msg.sender).call{value: amount}("");   // ① 여기서 공격자 코드가 끼어듦
    ledger[msg.sender] = 0;                         // ② 이 줄은 아직 실행 전
}
```
은행 금고 10 ETH, 공격자는 1 ETH만 넣음. 공격자는 **돈을 받으면 refund를 다시 부르는 컨트랙트**.
1. refund → 장부 1 → 1 ETH 전송
2. 받는 순간 공격자 코드가 refund를 **다시** 부름
3. 장부를 0으로 만드는 줄은 **아직 실행 전** → 장부 여전히 1 → 또 1 ETH
4. 금고가 빌 때까지 반복 → **10 ETH 전부** 가져감

```solidity
// 안전: 장부 먼저, 돈은 마지막
function refund() public {
    uint256 amount = ledger[msg.sender];
    ledger[msg.sender] = 0;                         // ① 상태 먼저
    payable(msg.sender).call{value: amount}("");   // ② 외부 호출 마지막
}
```
다시 들어와도 장부가 이미 0 → 줄 돈 없음.

- **재진입 = 내 함수가 끝나기 전에 상대가 내 함수에 다시 들어오는 것.**
- 원인은 장부를 안 지운 게 아니라 **너무 늦게** 지운 것.
- 원칙 **Checks-Effects-Interactions (CEI):** 확인(require) → 상태 변경 → 외부 호출
- 추가 방어: OpenZeppelin `ReentrancyGuard`(`nonReentrant`) — Security 과정에서 자세히.

---

## 6. library

```solidity
library MathLib {
    function double(uint256 x) internal pure returns (uint256) { return x * 2; }
}

contract LibTest {
    using MathLib for uint256;
    function withDot(uint256 n) public pure returns (uint256) { return n.double(); }
    function withName(uint256 n) public pure returns (uint256) { return MathLib.double(n); }
}
```
- `library` = **상태 변수 없는** 함수 모음. 도구 상자.
- `internal` 함수는 쓰는 컨트랙트 안으로 **코드가 복사**된다 → 실험에서 배포 기록이 LibTest 하나뿐이었다.
- `using MathLib for uint256;` → uint256 값 뒤에 점을 찍어 쓸 수 있게.
- **점 앞의 값이 첫 번째 인자:** `n.double()` = `MathLib.double(n)` → 실험에서 둘 다 21 → 42.
- FundMe: `msg.value.getConversionRate()` = `PriceConverter.getConversionRate(msg.value)`
- 실험 덤: calldata 끝 `...00015` = 16진수 0x15 = **21**. 인자가 32바이트 칸에 들어간 모습.

## 7. locked ether (실제로 겪음)
- 12/7에 배포한 첫 FundMe에는 withdraw가 없었다. 넣은 0.01 ETH는 **영원히 못 꺼낸다.**
- 배포된 코드는 고칠 수 없다. 다시 컴파일해서 배포하면 **새 주소의 새 컨트랙트**가 생길 뿐.
- 컨트랙트의 돈은 **그 컨트랙트 코드가 보내 줄 때만** 나간다.

---

## 감사 체크 (이 단원에서 나온 것)
- [ ] 돈이 나가는 함수에 접근 제어(onlyOwner 등)가 있나
- [ ] 받는 사람이 누구인가 (`msg.sender`? 고정 주소?)
- [ ] `call` 결과를 `require`로 확인하나
- [ ] 외부 호출(송금)이 **상태 변경 뒤**에 있나 (CEI)
- [ ] 돈을 옮길 때 관련 장부도 같이 맞추나 (상태 불일치)
- [ ] `transfer`/`send`(2300 가스 고정)를 쓰지 않나
- [ ] 받은 돈을 꺼낼 방법이 있나 (locked ether)
- [ ] 누구나 늘릴 수 있는 배열을 반복문으로 도나 (funders가 아주 길어지면 withdraw가 가스 한도를 넘어 영원히 실패할 수 있음 → DoS)
