# forge · cast · anvil 손에 익히기

> 외우는 게 아니라 **"무엇을 하고 싶다 → 어떤 명령"**으로 찾는 표. 모르면 `cast <명령> --help`.
> 지금까지 쓴 명령은 전부 여기 있다. 맨 아래 **연습 과제**를 노트 없이 해 보면 손에 붙는다.

## 0. 먼저 이것만: 반복되는 옵션
| 옵션 | 뜻 | 언제 |
|---|---|---|
| `--rpc-url http://127.0.0.1:8545` | **어느 체인**에 말 걸지 | 체인에 닿는 모든 명령 |
| `--account anvil0` | keystore에 저장한 키로 **서명** | send, create, script (진짜 키 안전하게) |
| `--unlocked --from 0xf39F...2266` | anvil 기본 계정을 **키 없이** 사용 | **로컬 anvil 전용** 편의 |
| `--value 0.001ether` | 트랜잭션에 ETH **같이 보내기** | payable 함수, payable constructor |
| `--broadcast` | 시뮬레이션이 아니라 **진짜 전송** | forge create, forge script |

타이핑 줄이기:
```bash
export RPC=http://127.0.0.1:8545
export ME=0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266
cast balance $ME --rpc-url $RPC --ether
```

## 1. 명령어 모양 하나만 기억
```
cast send  <주소>  "함수이름(타입,타입)"  값1  값2  [옵션들]
           ─────   ────────────────────   ─────────
           누구에게   무엇을(시그니처)       무엇으로(인자)
```
- 따옴표 안은 **타입만**. 값은 뒤에 따로. (`"attack(0x...)"` ❌ → `"attack(address)" 0x...` ✅)
- 시그니처는 공백 없이: `"transfer(address,uint256)"`
- `uint`는 `uint256`으로 쓴다 (selector가 달라짐)

## 2. 읽기 vs 쓰기
| 하고 싶은 것 | 명령 | 서명/가스 |
|---|---|---|
| 함수 결과 읽기 (view) | `cast call <주소> "owner()(address)" --rpc-url $RPC` | 없음, 무료 |
| 상태 바꾸기 | `cast send <주소> "setPassword(string)" "hi" --rpc-url $RPC --account anvil0` | 필요 |
| ETH와 같이 함수 호출 | `cast send <주소> "fund()" --value 0.1ether ...` | 필요 |
| 함수 없이 ETH만 (receive) | `cast send <주소> --value 0.1ether ...` | 필요 |
| 함수 없이 데이터만 (fallback) | `cast send <주소> 0x<calldata> ...` | 필요 |

- `cast call`에서 **두 번째 괄호 = 돌려받을 타입**. 쓰면 사람이 읽는 값으로 풀어 준다: `"balanceOf(address)(uint256)"`
- 안 쓰면 32바이트 16진수가 그대로 나온다.

## 3. 배포
```bash
# 한 번 배포 (생성자 인자 있으면 맨 끝에 --constructor-args)
forge create src/Foo.sol:Foo --rpc-url $RPC --account anvil0 --broadcast
forge create src/Foo.sol:Foo --rpc-url $RPC --account anvil0 --broadcast --constructor-args 0x694A... 42

# ETH를 넣으며 배포 (payable constructor)
forge create src/ForceAttack.sol:ForceAttack --value 0.001ether --rpc-url $RPC --unlocked --from $ME --broadcast

# 스크립트로 배포 (반복·자동화)
forge script script/DeployFoo.s.sol --rpc-url $RPC --account anvil0 --sender $ME --broadcast
```
- 결과의 **`Deployed to: 0x...`**를 복사해 둔다.
- 컨트랙트 주소 = 배포자 + nonce. anvil을 새로 켜면 anvil0의 첫 배포는 항상 `0x5FbD...0aa3`.

## 4. 들여다보기 (private도)
| 하고 싶은 것 | 명령 |
|---|---|
| storage 슬롯 읽기 | `cast storage <주소> <슬롯번호> --rpc-url $RPC` |
| 변수가 몇 번 슬롯인지 | `forge inspect Foo storageLayout` |
| 슬롯 값 → 짧은 문자열 | `cast parse-bytes32-string 0x...` |
| 문자열 → bytes32 | `cast format-bytes32-string "hello"` |
| 슬롯 값 → 주소 | 뒤 40자리(20바이트)가 주소 |
| 슬롯 값 → 숫자 | `cast to-dec 0x...` |
| 잔액 | `cast balance <주소> --rpc-url $RPC --ether` |
| 코드가 있나 (EOA/빈 집 구분) | `cast code <주소> --rpc-url $RPC` → `0x`면 코드 없음 |

## 5. calldata, selector, 해시
| 하고 싶은 것 | 명령 |
|---|---|
| 4바이트 selector | `cast sig "pwn()"` |
| selector + 인자 = calldata | `cast calldata "store(uint256)" 42` |
| calldata 풀어 보기 | `cast calldata-decode "store(uint256)" 0x6057361d...` |
| 돌려받은 값 풀기 | `cast abi-decode "f()(uint256,address)" 0x...` |
| keccak 해시 | `cast keccak "pwn()"` (앞 4바이트 = selector) |
| 함수 목록과 selector | `forge inspect Foo methodIdentifiers` |

## 6. 단위
| 하고 싶은 것 | 명령 |
|---|---|
| ETH → wei | `cast to-wei 1 ether` → `1000000000000000000` |
| wei → ETH | `cast from-wei 1000000000000000000` |
| 10진 ↔ 16진 | `cast to-hex 42`, `cast to-dec 0x2a` |

## 7. 트랜잭션·블록 추적
| 하고 싶은 것 | 명령 |
|---|---|
| 트랜잭션 내용 (보낸 calldata 포함) | `cast tx <tx해시> --rpc-url $RPC` |
| 영수증 (성공 여부, 가스, 로그) | `cast receipt <tx해시> --rpc-url $RPC` |
| 지금 블록 번호 | `cast block-number --rpc-url $RPC` |
| 계정 nonce | `cast nonce <주소> --rpc-url $RPC` |

- `status 1 (success)` / `0 (failed)` 먼저 본다.
- PasswordStore 교훈: `cast tx`로 보면 `setPassword("myPassword")`의 **calldata에 비밀번호가 그대로** 있다.

## 8. 지갑 (keystore)
```bash
cast wallet import anvil0 --interactive    # 키를 비밀번호로 암호화해 저장 (명령어 기록에 키 안 남음)
cast wallet list
cast wallet address --account anvil0       # 저장한 계정의 주소
```
⚠️ `--private-key 0x...`를 명령어에 직접 쓰지 않는다 (bash 기록에 남음). anvil 키는 공개된 테스트 키, 로컬 전용.

## 9. forge test
| 하고 싶은 것 | 명령 |
|---|---|
| 전부 | `forge test` |
| 로그(console.log)까지 | `forge test -vv` |
| 실패한 테스트 trace | `forge test -vvv` |
| 모든 trace (emit 포함) | `forge test -vvvv` |
| 테스트 하나만 | `forge test --mt testName -vv` |
| 실패한 것만 다시 | `forge test --rerun` |
| 포크 위에서 | `forge test --fork-url <RPC>` |

## 10. 막혔을 때 순서
1. 에러 **첫 줄**을 읽는다 (`File not found`, `not implicitly convertible`, `revert`…)
2. 주소가 맞나: `cast code <주소>`로 코드가 있는지
3. 체인이 맞나: `--rpc-url`, anvil이 켜져 있는지
4. 시그니처가 맞나: 따옴표 안은 타입만, 공백 없이, `uint256`
5. 돈이 있나: `cast balance`
6. 그래도 모르면 `cast <명령> --help`

---

## 연습 과제 (노트 보지 말고)
`anvil`을 켜고, 새 터미널에서 `~/web3/foundry-simple-storage`로 간다.

1. SimpleStorage를 `forge create`로 배포하고 주소를 `export SS=...`로 저장하기
2. `cast call`로 `retrieve()` 값을 **10진수로** 읽기
3. `cast send`로 `store(uint256)`에 77 넣기
4. 2번을 다시 해서 77인지 확인
5. `forge inspect`로 `favoriteNumber`(또는 첫 변수)의 슬롯을 찾고, `cast storage`로 직접 읽어 `cast to-dec`으로 77 확인
6. 3번 트랜잭션의 해시로 `cast tx`를 해서 input(calldata)이 `cast calldata "store(uint256)" 77`과 같은지 비교
7. `cast sig "store(uint256)"`가 6번 input의 앞 4바이트와 같은지 확인

<details>
<summary>정답 보기</summary>

```bash
forge create src/SimpleStorage.sol:SimpleStorage --rpc-url $RPC --account anvil0 --broadcast
export SS=0x5FbDB2315678afecb367f032d93F642f64180aa3
cast call $SS "retrieve()(uint256)" --rpc-url $RPC
cast send $SS "store(uint256)" 77 --rpc-url $RPC --account anvil0
cast call $SS "retrieve()(uint256)" --rpc-url $RPC
forge inspect SimpleStorage storageLayout
cast storage $SS 0 --rpc-url $RPC
cast to-dec 0x000000000000000000000000000000000000000000000000000000000000004d
cast tx <3번 tx해시> input --rpc-url $RPC
cast calldata "store(uint256)" 77
cast sig "store(uint256)"
```
</details>
