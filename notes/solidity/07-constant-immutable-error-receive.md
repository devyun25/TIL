# Fund Me 완료: constant, immutable, custom error, receive/fallback

> 한 줄 요약: **바뀌지 않는 값은 코드에 박고(constant/immutable), 에러는 4바이트로 돌려주고(custom error), 함수를 안 부르고 들어온 돈도 받아 준다(receive/fallback).**

## 핵심 개념 한 장 요약

| 조각 | 한 줄 |
|---|---|
| `constant` | **코드 쓸 때** 값을 정함. 바이트코드에 박혀서 storage를 안 씀 |
| `immutable` | **배포할 때**(constructor) 값을 정함. 그 뒤로 못 바꿈. 역시 바이트코드에 박힘 |
| storage 읽기 | 트랜잭션에서 처음 읽으면 약 **2100 가스** (cold SLOAD). constant 읽기는 사실상 공짜 |
| custom error | 실패하면 문자열 대신 **4바이트 선택자**만 돌려줌. 배포도, 실패도 더 쌈 |
| `require` → `if-revert` | 괄호 안 조건이 **반대**가 된다. 뒤집기 실수 = 보안 검사가 거꾸로 동작 |
| `receive()` | data(편지)가 **비어 있는** 트랜잭션을 받는 곳. 돈이 0이어도 data가 비면 실행 |
| `fallback()` | **맞는 함수가 없는** data가 오면 실행. receive가 없으면 빈 data도 여기로 |
| 둘 다 없음 | 함수 없이 보낸 ETH는 **반송(revert)** |

---

## 1. constant와 immutable

```solidity
uint256 public constant MINIMUM_USD = 5e18;   // 코드 쓸 때 정함
address public immutable i_owner;             // 배포할 때 정함

constructor() {
    i_owner = msg.sender;
}
```

| | 일반 변수 | `constant` | `immutable` |
|---|---|---|---|
| 값 정하는 때 | 언제든 | 코드 작성 시 | 배포 시 (constructor) |
| 나중에 변경 | 가능 | 불가 (컴파일 에러) | 불가 (컴파일 에러) |
| 저장 위치 | storage (창고) | 바이트코드 | 바이트코드 |
| 이름 관례 | `minimumUsd` | `MINIMUM_USD` | `i_owner` |

> 비유: 일반 변수는 **창고에 넣어 둔 메모**(볼 때마다 창고에 다녀옴). constant/immutable은 **손등에 적은 메모**(바로 보임).

owner가 constant가 될 수 없는 이유: 코드를 쓸 때는 **누가 배포할지 모른다.** 그래서 배포 순간에 정해지는 immutable.

### 실험 (GasTest, Remix VM)
```solidity
contract GasTest {
    uint256 public normal = 5e18;
    uint256 public constant CONST = 5e18;
    address public immutable i_owner;

    constructor() { i_owner = msg.sender; }

    function readNormal() public returns (uint256) { return normal; }  // 일부러 view 안 붙임
    function readConst() public returns (uint256) { return CONST; }    // → 트랜잭션으로 가스 측정
}
```

| 함수 | transaction cost | execution cost |
|---|---|---|
| readNormal | 23,539 | 2,475 |
| readConst | 21,374 | 310 |
| **차이** | **2,165** | **2,165** |

- 차이는 **두 칸 모두 똑같이 2,165**. transaction cost에서 작아 보인 건 모든 트랜잭션이 내는 **기본료 21,000**이 섞여 있어서 비율이 작아 보인 착시.
- 2,165 중 약 2,100이 cold SLOAD(이번 트랜잭션에서 처음 창고에 가는 비용) = "창고에 다녀왔다"의 숫자 증거.
- 함수 안에서 `CONST = 1;` → 컴파일 에러. 배포 전에 막힌다.

---

## 2. custom error

```solidity
error FundMe__NotOwner();      // 컨트랙트 밖, 파일 위쪽에 선언

modifier onlyOwner() {
    if (msg.sender != i_owner) revert FundMe__NotOwner();
    _;
}
```
- 이름 관례 `컨트랙트명__에러명`: 여러 컨트랙트가 서로 부를 때 **어디서 터졌는지** 바로 안다.
- 값도 실어 보낼 수 있다: `error FundMe__NotEnough(uint256 sent, uint256 required);`
- 반환하는 건 `keccak256("FundMe__NotOwner()")`의 앞 4바이트 = **함수 선택자와 같은 원리**.

### 실험 (ErrTest, 계정 2로 호출해서 일부러 실패)

| 방식 | transaction cost | execution cost | output (돌려준 데이터) |
|---|---|---|---|
| `require(..., "Sender is not owner")` | 21,547 | 483 | `0x08c379a0` + 위치 + 길이(0x13=19) + 문자열 바이트 ≈ 100바이트 |
| `revert ErrTest__NotOwner()` | 21,254 | 190 | `0x686f6f83` (4바이트) |

```
string: 0x08c379a0                         ← Error(string) 선택자
        000...0020                         ← "문자열은 여기부터"
        000...0013                         ← "길이 19"
        53656e646572206973206e6f74206f776e6572  ← "Sender is not owner"
custom: 0x686f6f83                         ← 끝
```
비용이 드는 곳 두 군데: ① **배포할 때** 문자열이 바이트코드에 저장 ② **실패할 때** 문자열을 메모리에 복사·포장해서 반환. custom error는 둘 다 없다.

### require → if-revert: 조건이 반대가 된다 ⚠️
| | 괄호 안에 쓰는 것 | 동작 |
|---|---|---|
| `require(조건, "메시지")` | **통과 조건** ("이래야 돼") | 조건이 **거짓**이면 revert |
| `if (조건) revert 에러();` | **실패 조건** ("이러면 안 돼") | 조건이 **참**이면 revert |

쉼표 뒤 문자열은 **실행되는 문장이 아니라 에러 메시지**다.

```solidity
// 의도: 5달러 이상만 통과
require(msg.value.getConversionRate() >= MINIMUM_USD, "didn't send enough ETH");
// ↓ 올바른 변환 (>= 의 반대는 <)
if (msg.value.getConversionRate() < MINIMUM_USD) revert FundMe__NotEnoughETH();
```

뒤집기 실수의 결과:
```solidity
// 의도: owner만 통과. 그런데 안 뒤집음
if (msg.sender == i_owner) revert FundMe__NotOwner();
// → owner만 막히고 나머지 전부 통과 → 아무나 withdraw 💀
```
| 원래 | 올바른 반대 | 흔한 실수 |
|---|---|---|
| `a >= b` | `a < b` | `a <= b` (경계값 b에서 틀림) |
| `a == b` | `a != b` | 안 뒤집음 |
| `a && b` | `!a \|\| !b` | `!a && !b` |
| `a \|\| b` | `!a && !b` | `!a \|\| !b` |

0.8.26부터는 `require(조건, 커스텀에러())`도 가능하다. 이 경우 조건을 **뒤집지 않는다.**

---

## 3. receive와 fallback

### 트랜잭션 = 봉투
```
봉투 = { 받는 주소, 돈(value), 편지(data) }
편지의 첫 4바이트 = 함수 선택자 → "어느 부서(함수)로 보낼까?"
```

| 봉투 | 예시 | 처리 |
|---|---|---|
| 편지 있음, 부서 있음 | `fund()` 호출 | 그 함수 |
| ① 편지 없음 | 메타마스크 "보내기", `call{value: x}("")` | **receive** (현금함) |
| ② 없는 부서로 보낸 편지 | 존재하지 않는 선택자 | **fallback** (안내 데스크) |

```
트랜잭션 도착
 └ data가 비었나?
     ├ 예 → receive() 있나? ── 예 → receive()
     │                        └ 아니오 → fallback()
     └ 아니오 → 맞는 함수 있나? ── 예 → 그 함수
                                  └ 아니오 → fallback()
 (받을 곳이 없으면 revert. 돈을 받으려면 payable 필수)
```

문법: `function` 안 씀 / 반드시 `external` / 돈 받으려면 `payable`.

### FundMe에 넣는 이유
```solidity
receive() external payable { fund(); }
fallback() external payable { fund(); }
```
없으면: 메타마스크로 그냥 보낸 사람은 **반송**된다. 있으면: fund()를 대신 불러 **장부에 기록**된다. (`fund`는 `public`이어야 안에서 부를 수 있다. `external`이면 안 됨)

### 실험 (FallbackTest, Low level interaction)
```solidity
contract FallbackTest {
    uint256 public result;
    receive() external payable { result = 1; }
    fallback() external payable { result = 2; }
}
```
| 실험 | Value | CALLDATA | 실행된 것 |
|---|---|---|---|
| A | 1 wei | (비움) | receive |
| B | 0 | `0x01` | fallback |
| C | 0 | (비움) | **receive** ← 기준은 "돈이 있나"가 아니라 "data가 비었나" |

### 재진입과의 연결 ⭐
withdraw의 `msg.sender.call{value: ...}("")`에서 `("")`는 **빈 편지** = 실험 A와 같은 봉투. 받는 쪽이 컨트랙트면 그쪽 **receive()**가 실행된다. 재진입 공격 코드는 바로 거기에 있다.
```solidity
// 공격자 컨트랙트
receive() external payable {
    if (address(target).balance > 0) target.withdraw();   // 장부 지우기 전에 다시 호출
}
```

---

## 헷갈리면 안 되는 것
| 헷갈리는 생각 | 실제 |
|---|---|
| transaction cost 차이가 작으니 별 차이 없다 | 기본료 21,000이 섞인 착시. **빼서 절댓값**으로 비교 |
| constant와 immutable은 같은 것 | 값을 정하는 **때**가 다르다 (작성 시 vs 배포 시) |
| require의 쉼표 뒤는 실패하면 실행되는 문장 | **에러 메시지**일 뿐 |
| require를 if로 바꿀 때 조건은 그대로 | **반대로 뒤집는다.** `>=` → `<` |
| receive는 돈이 올 때만 실행 | **data가 비면** 0원이어도 실행 |
| `call{value: x}("")`를 받으면 fallback | data가 비었으니 **receive** (receive가 없을 때만 fallback) |

## 실전 체크 (감사할 때)
- [ ] 바뀌지 않는 state 변수가 constant/immutable이 아닌가? → **Gas** 지적
- [ ] owner가 immutable이면 소유권 이전이 불가능. **의도한 설계인가?**
- [ ] `require` → `if-revert` 리팩토링에서 **조건이 정확히 반대로** 뒤집혔나? (부등호 경계, `&&`/`||`)
- [ ] receive/fallback이 **숨은 입구**가 되지 않나? 안에서 무엇을 하나?
- [ ] 돈을 받아야 하는 컨트랙트에 receive/fallback이 있나? (없으면 송금이 revert → 환불 루프 DoS 가능)
- [ ] `call`로 보내는 순간 **받는 쪽 receive가 아무 코드나 실행**할 수 있다 → 상태는 그 전에 정리됐나? (CEI)

## 최종 FundMe (constant, immutable, custom error, receive/fallback 반영)
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.18;

import {PriceConverter} from "./PriceConverter.sol";

error FundMe__NotOwner();
error FundMe__NotEnoughETH();
error FundMe__CallFailed();

contract FundMe {
    using PriceConverter for uint256;

    uint256 public constant MINIMUM_USD = 5e18;
    address public immutable i_owner;

    address[] public funders;
    mapping(address => uint256) public addressToAmountFunded;

    constructor() {
        i_owner = msg.sender;
    }

    function fund() public payable {
        if (msg.value.getConversionRate() < MINIMUM_USD) revert FundMe__NotEnoughETH();
        funders.push(msg.sender);
        addressToAmountFunded[msg.sender] += msg.value;
    }

    function withdraw() public onlyOwner {
        for (uint256 i = 0; i < funders.length; i++) {
            addressToAmountFunded[funders[i]] = 0;
        }
        funders = new address[](0);
        (bool callSuccess, ) = payable(msg.sender).call{value: address(this).balance}("");
        if (!callSuccess) revert FundMe__CallFailed();
    }

    modifier onlyOwner() {
        if (msg.sender != i_owner) revert FundMe__NotOwner();
        _;
    }

    receive() external payable { fund(); }
    fallback() external payable { fund(); }
}
```
> 내일 아침 과제: **이 파일을 보지 않고** 처음부터 직접 짜 보기 → 다 짠 뒤에 비교.

이전: [Fund Me 중반](06-owner-withdraw-reentrancy.md)
