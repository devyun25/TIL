# 다른 컨트랙트 부르기: import, new, 인터페이스, 상속

> 한 줄 요약: 컨트랙트 타입 변수 = 주소 + 메뉴판(ABI). `new`는 새 컨트랙트를 낳고, `타입(주소)`는 이미 있는 컨트랙트에 메뉴판을 씌운다. 그 뒤 `.함수()`는 둘 다 똑같이 calldata를 보낸다.

## new: 새로 배포하기 (Storage Factory)
```solidity
import {SimpleStorage} from "./SimpleStorage.sol";   // 전체 코드(레시피)가 필요

contract StorageFactory {
    SimpleStorage[] public listOfSimpleStorageContracts;

    function createSimpleStorageContract() public {
        SimpleStorage newContract = new SimpleStorage();   // 이 순간 새 컨트랙트가 태어나고 새 주소가 생김
        listOfSimpleStorageContracts.push(newContract);    // 주소를 배열에 저장
    }

    function sfStore(uint256 _index, uint256 _number) public {
        listOfSimpleStorageContracts[_index].store(_number);   // 그 주소로 store calldata 전송
    }
}
```
- `SimpleStorage[]`는 **SimpleStorage 주소들의 배열**이다. 각 칸은 주소 + 메뉴판.
- 새로 지으려면 **레시피 전체**(바이트코드)가 필요해서 `import`로 전체 코드를 가져온다.
- 비유: 프랜차이즈 본사가 레시피 북을 들고 **새 지점을 차리는 것**

## 타입(주소): 이미 있는 컨트랙트 부르기 (FundMe)
```solidity
interface AggregatorV3Interface {
    function decimals() external view returns (uint8);
    function latestRoundData() external view returns (uint80, int256, uint256, uint256, uint80);
}

AggregatorV3Interface priceFeed = AggregatorV3Interface(0x694AA1769357215DE4FAC081bf1f309aDC325306);
(, int256 answer, , , ) = priceFeed.latestRoundData();
```
- 이 줄은 `uint256 price = uint256(answer)`와 같은 모양이다.
  ```
  AggregatorV3Interface   priceFeed   =   AggregatorV3Interface(0x694A...)
  ① 타입(메뉴판 종류)      ② 변수 이름      ③ 주소를 그 타입으로 바꾼 값
  ```
- **아무것도 배포되지 않는다.** 이미 있는 주소에 메뉴판을 씌울 뿐.
- 비유: 이미 영업 중인 **남의 가게 메뉴판**만 보고 배달 주문하기

## 인터페이스의 정체
- 함수 **이름, 입력 타입, 반환 타입**만 있다. 몸통(`{ }`)도, 데이터도 없다.
- 실제 함수 코드는 **그 주소의 컨트랙트**에 있다. 우리가 만든 게 아니다.
- 컴파일러는 인터페이스로
  1. 선택자를 계산해 calldata를 만들고 (`latestRoundData()` → `0xfeaf968c`)
  2. 돌아온 바이트를 5개 값으로 나누고
  3. 타입 실수를 컴파일 단계에서 잡는다
- **쓸 함수만** 적어도 된다.
- 함수 이름을 틀리게 적으면 컴파일은 되지만, 선택자가 달라서 **실행 때 실패**한다.
- 주소에 코드가 없으면(일반 지갑 주소 등) 반환값이 안 와서 **revert**한다.
- 보통은 직접 쓰지 않고 공식 인터페이스 파일을 `import`한다.

### 실험 (2026-12-07)
인터페이스 두 줄만 있는 파일을 컴파일 → Remix Deployed Contracts의 **Add Contract**에 `0x694A...5306` 입력
→ 거래 없이 `decimals`, `latestRoundData` 버튼이 생기고 실제 Chainlink 값이 나왔다.
→ Remix의 **Deploy = `new`**, **Add Contract(At Address) = `타입(주소)`**

## 비교표
| | `new X()` | `X(주소)` / 인터페이스 |
|---|---|---|
| 새 컨트랙트 생성 | O | X |
| 필요한 것 | 전체 코드 (import) | 메뉴판만 (인터페이스로 충분) |
| 주소 | 배포하면서 새로 생김 | 이미 알고 있는 주소 |
| 상태 | 빈 상태에서 시작 | 이미 쌓인 데이터 그대로 |
| 호출 방식 | `.함수()` → calldata 전송 | 똑같음 |

## 상속
```solidity
contract SimpleStorage {
    uint256 public myFavoriteNumber;
    function store(uint256 _n) public virtual { myFavoriteNumber = _n; }   // virtual: 덮어써도 됨
}

contract AddFiveStorage is SimpleStorage {
    function store(uint256 _n) public override { myFavoriteNumber = _n + 5; }   // override: 덮어씀
}
```
- `is`로 부모의 변수와 함수를 물려받는다.
- 부모 함수에 `virtual`, 자식 함수에 `override`가 있어야 덮어쓸 수 있다.
- **감사 포인트:** 상속이 깊으면 실제로 실행되는 코드가 어느 파일에 있는지 헷갈린다. 부모 쪽 함수가 접근 제어 없이 열려 있지 않은지 확인.

## msg.sender는 "바로 앞에서 부른 쪽"
- 지갑 → StorageFactory → SimpleStorage 순서로 불렀다면, SimpleStorage 안의 `msg.sender`는 **StorageFactory 주소**다.
- `tx.origin`은 맨 처음 거래를 시작한 지갑. **인증에 tx.origin을 쓰면 위험하다** (중간에 낀 악성 컨트랙트가 그대로 통과).
