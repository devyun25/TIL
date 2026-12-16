# 첫 감사: PasswordStore (2026-12-16)

> Cyfrin Updraft Smart Contract Security 첫 고객. 범위는 `src/PasswordStore.sol` 하나.
> 감사의 핵심 한 줄: **버그는 "하겠다고 한 것"(문서·주석)과 "코드가 실제로 하는 것"의 차이.**

## 감사 4단계
| 단계 | 하는 일 | 질문 |
|---|---|---|
| 1. Scoping | 범위(파일, 커밋), 프로토콜의 약속, 역할 | 원래 의도가 뭐지? |
| 2. Recon | 위에서부터 읽으며 의심 줄에 `// @audit` 메모 | 약속과 코드가 맞나? |
| 3. 확인 | 의심을 **PoC 테스트**로 증명 | 진짜로 깨지나? |
| 4. 보고서 | 제목, 설명, 영향, PoC, 고치는 법 + 심각도 | 얼마나 위험한가? |

## 고객의 약속
- 비밀번호를 저장하고 **다른 사람은 볼 수 없다**, 언제든 바꿀 수 있다
- Owner만 **설정**과 **읽기**를 할 수 있다

## 찾은 것
| 심각도 | 내용 |
|---|---|
| High | `setPassword`에 접근 제어 없음 → 누구나 비밀번호 변경 |
| High | 비밀번호를 체인에 저장 → `private`이어도 누구나 storage에서 읽음 |
| Informational | `getPassword` NatSpec에 없는 매개변수 `@param newPassword` (setPassword 주석 복붙) |
| Gas | `s_owner`는 constructor에서만 정해짐 → `immutable` 가능 |

## 정찰하면서 틀렸던 것
- `setPassword`를 `private`으로 바꾸자고 함 → owner도 못 부르게 되어 기능이 망가진다. **가시성 ≠ 권한.** 권한은 `onlyOwner`/`if (msg.sender != s_owner) revert`, 가시성은 `external` 그대로.
- `getPassword`에 접근 제어가 없다고 봄 → 이미 owner 검사가 **있다.** 진짜 문제는 검사를 **안 거치고** 읽는 길(storage)이 있다는 것.

## 함수 검사가 있는데 왜 읽히나
| | `cast call ... "getPassword()"` | `cast storage <주소> 1` |
|---|---|---|
| 하는 일 | 컨트랙트 **코드 실행** | 노드에게 1번 칸 값을 **직접** 물어봄 |
| owner 검사 | 실행됨 → revert | 실행될 코드가 없음 |
| 비유 | 직원에게 금고 열어 달라고 부탁 | 투명 유리 금고를 밖에서 봄 |
- 모든 노드가 모든 storage를 복사해 갖고 있다(검증하려고). 코드가 정할 수 있는 건 "함수가 불렸을 때 할 일"뿐.
- `setPassword("myPassword")`를 보낸 트랜잭션 **calldata**에도 비밀번호가 남는다.
- 블록체인에서 비밀은: 서명(개인키는 체인 밖), 체인 밖 암호화 후 암호문만, 해시(짧은 값은 대입 공격 주의), 커밋-리빌.

## 실험: storage에서 꺼내기
```bash
anvil
forge script script/DeployPasswordStore.s.sol --rpc-url http://127.0.0.1:8545 --account anvil0 --sender 0xf39F...2266 --broadcast
cast storage 0x5FbDB2315678afecb367f032d93F642f64180aa3 1 --rpc-url http://127.0.0.1:8545
# 0x6d7950617373776f7264 000…000 14
cast parse-bytes32-string 0x6d79...0014    # myPassword
```
- 슬롯: 선언 순서대로 `s_owner` 0, `s_password` 1.
- 32바이트보다 짧은 문자열은 한 칸에 통째로: 앞에 글자, **맨 끝 1바이트 = 길이 × 2** (0x14 = 20 = 10글자 × 2).
- 주소 0x5FbD…: anvil0의 nonce 0 배포 주소.

## PoC 테스트
```solidity
function setUp() public {
    DeployPasswordStore deployer = new DeployPasswordStore();
    passwordStore = deployer.run();
    owner = msg.sender;
}

function testAnyoneCanSetPassword() public {
    vm.prank(attacker);
    passwordStore.setPassword("hacked");
    vm.prank(owner);
    string memory pw = passwordStore.getPassword();
    assertEq("hacked", pw);
}

function testAnyoneCanReadPassword() public {
    bytes32 slot1 = vm.load(address(passwordStore), bytes32(uint256(1)));   // cast storage의 테스트 버전
    bytes32 expected = 0x6d7950617373776f726400000000000000000000000000000000000000000014;
    assertEq(slot1, expected);
}
```
- **owner = msg.sender인 이유 (두 갈래가 같은 주소):** ⓐ 배포 스크립트의 `new PasswordStore()`는 broadcast 안 → 배포자 = 지갑 = 테스트에선 0x1804 ⓑ setUp을 부른 자도 0x1804. `vm.load`로 슬롯 0을 찍어 보니 둘 다 `0x1804c8AB…1f38`.
- 실수: `DeployPasswordStore.setPassword(...)` → 함수는 **배포된 인스턴스**(`passwordStore`)에 대고 부른다. `setPassword`는 `returns`가 없어서 결과를 변수에 받을 수 없다.
- 이 저장소의 forge-std는 옛날 버전이라 `assertEq`가 view가 아님 → `view` 테스트 안에서 못 부른다. 라이브러리 버전에 따라 같은 코드가 다르게 동작.

## 보고서
심각도 = **영향 × 가능성**. 두 High 모두 "아무나, 언제든(가능성 높음) 핵심 약속을 깸(영향 높음)".

형식: `### [H-1] 제목(원인 + 영향)` → **Description**(약속 vs 코드, 문제 줄에 `@>`) → **Impact** → **Proof of Concept** → **Recommended Mitigation**

- **한 항목에 원인 하나.** H-2 영향에 H-1(setPassword) 얘기를 섞었다가 분리.
- H-2 Mitigation은 코드 한 줄이 아니라 **설계 변경**: 평문 저장 금지, 체인 밖 암호화.

```markdown
### [H-2] Storing the password on-chain makes it visible to anyone, even though `s_password` is `private`
```
