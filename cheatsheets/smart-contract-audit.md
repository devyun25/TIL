# 스마트 컨트랙트 감사 체크리스트

> 코드를 열면 이 순서로 본다. 배운 만큼 계속 추가한다.

## 0. 기본 질문 세 개
1. 사용자 입력(인자, `msg.value`, `msg.sender`)이 **어디로** 가나?
2. **무엇을 확인하고, 무엇을 확인 안 하나?**
3. 확인 안 한 곳에 **뭘 넣으면** 조건이 깨지나?

## 1. 접근 제어
- [ ] 상태를 바꾸는 함수(특히 출금, 설정 변경, mint)를 **아무나** 부를 수 있지 않나?
- [ ] `onlyOwner` 같은 modifier가 빠진 함수는 없나?
- [ ] 인증에 `tx.origin`을 쓰지 않나? (`msg.sender`여야 함)
- [ ] 상속받은 부모 컨트랙트의 public 함수가 열려 있지 않나?
- [ ] `public`/`external`을 **권한**으로 착각하지 않았나? 가시성 ≠ 접근 제어
- [ ] 인자로 받은 `tokenId`가 **호출자의 것인지** 확인하나? `if`/`else` 양쪽 모두? (One Shot)
- [ ] 오라클/VRF **콜백 함수**가 보내는 사람(코디네이터)을 확인하나?
- [ ] 아무나 부를 수 있는 함수라면, **언제** 불러도 안전한가? (시간·상태 조건)
- [ ] owner를 `msg.sender`로 정할 때, 배포를 **팩토리 컨트랙트**가 하면 owner가 팩토리가 되지 않나?

## 2. 돈 흐름
- [ ] 받은 ETH를 **꺼낼 방법**이 있나? (없으면 locked ether)
- [ ] `address(this).balance`를 판단 근거로 쓰지 않나? (selfdestruct 강제 입금 → griefing/donation 공격) → 내부 장부 변수로
- [ ] `payable`이 붙어야 할 곳에 있고, 붙으면 안 될 곳엔 없나?
- [ ] 장부 업데이트가 `=`가 아니라 `+=`/`-=`로 맞게 돼 있나?
- [ ] 외부로 돈을 보내기 **전에** 상태를 먼저 바꾸나? (재진입, Checks-Effects-Interactions)
- [ ] `call` 결과를 `require`로 확인하나? (안 하면 장부만 지워지고 돈은 남음)
- [ ] `transfer`/`send`(2300 가스 고정)를 쓰지 않나?
- [ ] 돈을 옮길 때 관련 장부도 같이 맞추나? (상태 불일치 → 장부를 믿는 다른 함수가 돈을 잘못 내줌)
- [ ] 내기·경매에서 **양쪽 돈을 미리** 받나? 지면 revert, 이기면 지급이면 이길 때까지 공짜로 반복된다 (One Shot)
- [ ] 특정 주소로 송금이 실패하면 함수 전체가 막히나? → pull payment (King)
- [ ] 돈·NFT를 맡긴 사람이 **스스로 빼낼 방법**이 있나?
- [ ] 자산이 들어오는 **입구가 몇 개**인가? 전부 장부에 기록되나? (직접 `safeTransferFrom`한 NFT가 갇힘, One Shot)

## 3. 외부 호출과 오라클
- [ ] 외부 컨트랙트 주소가 하드코딩돼 있지 않나? 누가 바꿀 수 있나?
- [ ] 외부 호출 결과를 그대로 믿지 않나?
- [ ] 같은 외부 호출을 두 번 하고 같은 대답을 가정하지 않나? (Elevator)
- [ ] 사용자 입력(`msg.data`)을 그대로 `delegatecall`하지 않나? 대상과 **storage 배치가 같은가**? 반환값을 확인하나?
- [ ] 오라클 가격: `updatedAt`으로 **오래된 가격(stale)** 확인을 하나?
- [ ] 오라클 가격: `answer > 0` 확인 후 `uint256()` 변환을 하나?
- [ ] `decimals`를 하드코딩하지 않나?
- [ ] 난수를 `block.timestamp`, `prevrandao`, `msg.sender` 등으로 만들지 않나? (약한 난수, 같은 tx에서 미리 계산 가능)
- [ ] 테스트의 Mock 가격이 진짜 피드와 **같은 형식**(소수점 자리)인가? 다르면 틀린 코드도 PASS

## 4. 숫자
- [ ] **나누기 전에 곱하나?** (정밀도 손실)
- [ ] 단위(wei, 1e8, 1e18)가 맞나? 숫자가 그냥 `1`이면 의심한다 (18자리 토큰의 1 = 1e-18개)
- [ ] 형변환(`uint256(int)`, 작은 타입으로 줄이기)에서 값이 조용히 바뀌지 않나?
- [ ] `unchecked` 블록 안에서 오버플로가 가능하지 않나?
- [ ] 0.8 미만인데 SafeMath 없이 계산하지 않나? 항상 참인 조건(`uint >= 0`)은 없나?
- [ ] 경계값: `>` vs `>=`, 배열 인덱스 0과 마지막 (off-by-one)
- [ ] 같은 것을 두 곳에서 검사하면 기호가 서로 같은가? (돈은 `<=`, 이벤트는 `<`)

## 4-1. 리팩토링, 에러
- [ ] `require` → `if-revert`로 바뀐 곳: 조건이 **정확히 반대**인가? (`>=`↔`<`, `&&`↔`||` 드모르간)
- [ ] 바뀌지 않는 state 변수가 constant/immutable이 아닌가? → Gas
- [ ] 문자열 revert 대신 custom error? → Gas (Informational)
- [ ] owner가 immutable이면 소유권 이전 불가. 의도한 설계인가?
- [ ] 중요한 상태 변화에 event가 있나? (Missing events, Low/Info)
- [ ] enum의 첫 값(기본값)이 위험한 상태가 아닌가?

## 4-2. receive / fallback
- [ ] receive/fallback이 **숨은 입구**가 되지 않나? 안에서 무엇을 호출하나?
- [ ] ETH를 받아야 하는 컨트랙트에 receive/fallback이 있나? 없으면 송금이 revert → 환불 반복문 DoS 가능
- [ ] `call`로 보내는 순간 받는 쪽 receive가 **아무 코드나** 실행할 수 있다 → 상태는 그 전에 정리했나 (CEI)
- [ ] 받는 주소가 EOA라고 가정하지 않나? (컨트랙트일 수 있다)
- [ ] receive/fallback 안에서 **권한(owner, role)을 바꾸지 않나?** (Ethernaut 1 Fallback)
- [ ] `_safeMint`(ERC721), ERC777 등 **숨은 외부 호출**이 있나? 받는 쪽이 거부하면 DoS, 받는 쪽이 재진입하면?
- [ ] 남의 코드를 부르는 순간, **아직 안 끝난 상태 변경**은 무엇인가? 그때 다른 함수·컨트랙트는 어떤 값을 읽나?
- [ ] 권한을 바꾸는 경로가 여러 개면 **가장 싼 경로**의 조건이 충분히 강한가?

## 5. 배열, 반복문
- [ ] 삭제 대신 `address(0)`로만 바꾼 칸이 `length`에 계속 세지지 않나? (Puppy Raffle 환불 빈칸)
- [ ] 이중 반복문(n²)이 사용자가 늘릴 수 있는 배열을 돌지 않나? → mapping으로 O(1)
- [ ] 누구나 길이를 늘릴 수 있는 배열을 반복문으로 돌지 않나? (가스 한도 DoS)
- [ ] 중복 항목이 쌓이지 않나?

## 6. 서명
- [ ] `ecrecover` 결과가 `address(0)`이 아닌지 확인하나?
- [ ] nonce, chainId, deadline이 서명 내용에 들어가 있나? (재사용 방지)

## 7. 정보 노출
- [ ] `private` 변수에 비밀(비밀번호, 정답)을 넣지 않았나? **블록체인은 전부 공개다.** (storage 직접 읽기, calldata에도 남음)

## 8. 문서와 코드
- [ ] NatSpec/README의 약속(누가, 무엇을)과 코드가 일치하나? 다르면 거기가 버그
- [ ] 이 변수는 **누가 쓰고 누가 읽나?** 쓰는 곳이 없으면 약속이 안 지켜진다 (`battlesWon`)
- [ ] 주석이 코드와 안 맞나? (없는 `@param` 등) → Informational
- [ ] (구버전) constructor 역할 함수 이름이 컨트랙트 이름과 정확히 같은가?

## 지금까지 본 예시
| 코드 | 문제 |
|---|---|
| FundMe (전반) | stale price 미확인, 음수 가격 미확인, 주소 하드코딩, funders 중복, 출금 함수 없음 |
| SimpleStorage | `store`에 접근 제어 없음 (누구나 값 변경) |
| FundMe (중반) | withdraw에 onlyOwner, CEI 순서, call 확인 모두 있음. 남은 문제: 주소 하드코딩, stale price, funders 배열이 길어지면 withdraw 반복문 가스 DoS |
| OwnerTest 도둑 실험 | onlyOwner를 지우자 계정 2가 값을 바꿈 |
| Ethernaut 0 Hello | 비밀번호가 public 변수 → 누구나 읽음 (private여도 storage는 공개) |
| Ethernaut 1 Fallback | receive가 기여금 > 0만 보고 owner 변경 → 탈취 후 withdraw |
| 내가 짠 FundMe3 (12/10) | 로직·CEI 정확. stale price·음수 가격 미확인, 피드 주소 하드코딩, 에러 이름 `Err__` |

자세히: [Fund Me 중반](../notes/solidity/06-owner-withdraw-reentrancy.md) · [Fund Me 완료](../notes/solidity/07-constant-immutable-error-receive.md)
| Foundry FundMe | 가격피드 주소를 constructor로 받게 리팩터링 (하드코딩 해결). 남은 것: stale price, 음수 가격 |
| Basics.sol (연습) | `Basic()`이 public, 권한 없음 → 누구나 주인 자리 기록을 덮어씀 |
| Foundry FundMe (storage) | `s_priceFeed`는 한 번만 쓰고 안 바뀜 → immutable 가능 (Gas) |
| Lottery (Raffle) | VRF 콜백에 코디네이터 검사, performUpkeep에 checkUpkeep 재확인, CEI 있음. 없으면 각각 난수 주입 / 조기 추첨 |
| PasswordStore (첫 감사) | High: setPassword 접근 제어 없음, 비밀번호 체인 저장. Info: 없는 @param. Gas: s_owner immutable |
| Ethernaut 2 Fallout | constructor 이름 오타 → 아무나 owner |
| Ethernaut 4 Telephone | tx.origin 인증 → 중간 컨트랙트로 우회 |
| Ethernaut 3 Coin Flip | blockhash 난수 → 같은 tx에서 미리 계산 |
| Ethernaut 5 Token | 0.6 언더플로 + 항상 참인 require |
| Ethernaut 6 Delegation | msg.data 그대로 delegatecall → owner 탈취 |
| Ethernaut 7 Force | selfdestruct 강제 입금 |
| Ethernaut 8 Vault | private bytes32 storage 직접 읽기 |
| Puppy Raffle (두 번째 감사) | H: refund 재진입, 약한 난수, totalFees uint64 오버플로, 환불 빈칸 과다 계산 / M: 이중 반복문 DoS, 잔액 엄격 비교 / L: 0번 인덱스 혼동, feeAddress 0 주소 |
| Ethernaut 9 King | 이전 왕이 송금을 거부 → 왕 교체 불가 (DoS) |
| Ethernaut 10 Re-entrancy | 송금 후 장부 차감 → 재진입으로 전액 인출 |
| Ethernaut 11 Elevator | 호출자의 대답을 두 번 믿음 |
| Ethernaut 12 Privacy | private 배열을 슬롯 계산으로 읽음 |
| One Shot (세 번째 감사) | H: 돈 없이 도전, 남의 래퍼로 도전, `_safeMint` 재진입, 난수 예측 / L: 직접 보낸 NFT 갇힘, 무대 취소 없음, `battlesWon` 미기록, 단위 `1`, `<=`와 `<` 불일치, owner 권한 |

## 심각도 주장하기
- 기준은 **영향 × 가능성**. "누구 잘못"은 근거가 아니다.
- 공격자 없이 **정상 사용만으로** 발생하면 가능성 높음.
- 돈이 **도둑맞는** 것뿐 아니라 **잘못 가거나 묶이는** 것도 자금 피해.
- 다른 함수의 작동까지 망가뜨리면(연결 피해) 영향을 올려 주장할 근거.
- Mitigation: "이 검사의 원래 의도는?"부터.
