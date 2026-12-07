# 솔리디티 기본

## 파일 첫 줄
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.18;   // ^ : 0.8.18 이상, 0.9.0 미만
```

## 타입과 기본값
| 타입 | 예 | 기본값 |
|---|---|---|
| `uint256` | 양의 정수 | 0 |
| `int256` | 음수 포함 정수 | 0 |
| `bool` | true / false | false |
| `address` | 20바이트 주소 | `0x000...0` |
| `string` | 문자열 | `""` |
| `bytes32` | 고정 32바이트 | 0으로 채움 |

- 솔리디티엔 **null이 없다.** 모든 변수엔 기본값이 있다.
- **소수점이 없다.** 그래서 금액은 "실제 값 × 10¹⁸" 정수로 다룬다. ([05-oracle-decimals](05-oracle-decimals.md))

## 가시성 (visibility)
| | 외부에서 호출 | 이 컨트랙트 안 | 상속받은 컨트랙트 |
|---|---|---|---|
| `public` | O | O | O |
| `external` | O | X (this.f() 로만) | X |
| `internal` | X | O | O |
| `private` | X | O | X |

- 상태 변수의 기본값은 **internal**.
- **`private` ≠ 비밀.** 블록체인 저장소는 누구나 읽을 수 있다. 비밀번호를 private 변수에 넣어도 다 보인다.

## view / pure
| | 상태 읽기 | 상태 쓰기 | 비유 |
|---|---|---|---|
| (없음) | O | O | 수정 가능 |
| `view` | O | X | 열람실 |
| `pure` | X | X | 계산기 |
- Chainlink처럼 **다른 컨트랙트에 저장된 값을 읽는 것도 view**다.

## 게터 (getter)
`public` 상태 변수에는 컴파일러가 **같은 이름의 view 함수**를 자동으로 만든다.
```solidity
uint256 public minimumUsd = 5e18;
// = function minimumUsd() public view returns (uint256) { return minimumUsd; }
```
| 변수 | 게터 | 특징 |
|---|---|---|
| `uint256 public x` | `x()` | 입력 없음 |
| `address[] public arr` | `arr(uint256 i)` | **한 칸만** 준다. 범위 밖이면 revert |
| `mapping(K => V) public m` | `m(K key)` | 넣은 적 없는 키는 **기본값(0)** |
- 게터는 **읽기 전용**이다. public이라고 아무나 바꿀 수 있는 게 아니다. 바꾸려면 바꾸는 함수가 따로 있어야 한다.

## 데이터 위치
| | 수명 | 수정 | 주로 쓰는 곳 |
|---|---|---|---|
| `storage` | 영구 (블록체인) | O | 상태 변수 |
| `memory` | 함수 실행 동안 | O | 함수 안 임시 값 |
| `calldata` | 함수 실행 동안 | **X** | 외부에서 들어온 입력 |
- `string`, 배열, struct를 함수 인자나 지역 변수로 쓸 때 위치를 적어야 한다. `uint256` 같은 값 타입은 안 적는다.

## struct, 배열, mapping
```solidity
struct Person { uint256 favoriteNumber; string name; }
Person[] public listOfPeople;
mapping(string => uint256) public nameToFavoriteNumber;

listOfPeople.push(Person(7, "kim"));     // 배열 끝에 추가
nameToFavoriteNumber["kim"] = 7;
```
| | 배열 | mapping |
|---|---|---|
| 인덱스 | 0부터 | 키 |
| 없는 칸 | **revert** (범위 밖) | **기본값 0** (모든 키에 칸이 이미 있음) |
| 전체 순회 | 가능 (길이 있음) | 불가 (키 목록이 없음) |
| 비유 | 실제로 n칸뿐인 사물함 | 세상 모든 이름마다 칸이 있는 우편함 |
