# payable, msg.value, require, 상태 변경

## ETH 받기
```solidity
function fund() public payable {
    require(getConversionRate(msg.value) >= minimumUsd, "Not enough ETH");
    funders.push(msg.sender);
    addressToAmountFunded[msg.sender] += msg.value;
}
```
- **`payable`**: 이게 있어야 ETH를 받는다. 없는 함수에 ETH를 보내면 revert.
- **`msg.value`**: 같이 보낸 ETH. **항상 wei.** Remix에서 `10 finney`로 넣어도 컨트랙트는 `10000000000000000`(1e16)으로 받는다.
- **`msg.sender`**: 바로 앞에서 부른 주소.

## require와 revert
- `require(조건, "메시지")`: 조건이 거짓이면 **그 자리에서 멈추고 이번 호출 전체를 되돌린다.**
  - 아래 줄은 실행되지 않는다.
  - 보낸 ETH와 상태 변경은 원래대로.
  - **그때까지 쓴 가스비는 돌아오지 않는다.**
- Remix/MetaMask가 "Gas estimation failed"를 띄우면 실패할 거래라는 뜻. 억지로 보내지 말고 취소한다.

## `=` vs `+=`
| | 뜻 | A가 0.01, 0.02 넣은 뒤 |
|---|---|---|
| `m[a] = msg.value` | 잔액을 이 값으로 **고쳐 쓰기** | 0.02 (앞 기록 사라짐) |
| `m[a] += msg.value` | 기존 값에 **입금** | 0.03 |
- 한 글자 차이로 장부가 틀려진다. 감사할 때 이런 한 글자를 찾는다.

## 배열 push와 중복
- `funders.push(msg.sender)`는 이미 있는지 확인하지 않는다. 같은 사람이 두 번 넣으면 **두 번** 들어간다.
- 나중에 이 배열을 반복문으로 돌면 가스가 계속 늘어난다 → 너무 길어지면 함수가 가스 한도를 넘어 아예 실행되지 않을 수 있다 (DoS).

## 산술 검사와 형변환
- 0.8 버전부터 `+ - *`에서 오버플로/언더플로가 나면 **자동 revert**.
  - `uint256 x = 0; x - 1;` → revert
- **명시적 형변환은 검사하지 않는다.**
  - `uint256(int256(-1))` → revert 없이 **uint256 최댓값**(약 1.16e77)
  - 같은 비트를 다른 안경으로 다시 읽는 것. 시계가 0시에서 한 칸 뒤로 가면 11시가 되는 것과 같다.
- `unchecked { }` 블록 안에서는 산술 검사도 꺼진다.
