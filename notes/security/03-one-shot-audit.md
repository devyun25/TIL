# 세 번째 감사: One Shot

> CodeHawks First Flight #10 (2024-02, 201줄). 새 First Flight가 없고 사이트가 점검 중이라, 지난 대회 코드로 **힌트를 줄여서** 연습했다. 남의 보고서는 보지 않았다.
> 정찰 완료, High 4개 PoC 완료 → [보고서 초안](one-shot-findings.md)

래퍼 NFT를 만들고(OneShot) → 맡겨서 Cred와 능력치를 얻고(Streets) → Cred를 걸고 배틀한다(RapBattle).

## 방법
1. README에서 **깨지면 안 되는 약속**을 "예/아니오"로 답할 수 있게 뽑기
   - 새 래퍼는 약점을 모두 가진다 / 능력치는 Streets로만 오른다 / 승자가 양쪽 돈을 모두 갖는다 / 유저는 **자기** 래퍼를 쓴다 / 하루 1 Cred, 최대 4
2. 함수마다 읽기 노트: 누가 부를 수 있나, 돈·NFT가 **누구 → 누구**로 가나
3. 떠오르길 기다리지 말고 **입력값 괴롭히기**: 0 / 엄청 큰 수 / 내 것이 아닌 것 / 두 번 / 순서 바꾸기 → 막는 줄을 손가락으로 짚는다. 있으면 `@ok`, 없으면 `@audit`
4. 의심되면 PoC

## 찾은 것
심각도는 내 판단이다. 대회 공식 결과와는 아직 비교하지 못했다.

| 내용 | 심각도 | 찾은 방식 | PoC |
|---|---|---|---|
| 도전자의 Cred를 미리 받지 않음 → Cred 0개로 이길 때까지 도전 | High | **혼자** | PASS |
| 도전자가 래퍼 주인인지 확인하지 않음 (없는 번호도 됨) | High | **혼자** | PASS |
| `mintRapper` 재진입: 능력치 저장 전에 `_safeMint` | High~Medium | 힌트 | PASS |
| 난수를 미리 계산할 수 있음 | High | 힌트 | PASS (256번) |
| 무대에서 내려오는 함수가 없음 | Low | **혼자** | |
| owner가 Streets 주소를 언제든 바꿀 수 있음 | Low | 힌트 | |
| NFT를 Streets로 직접 보내면 영원히 갇힘 | Low~Medium | 놓침 | |
| `battlesWon`이 오르지 않음 | Low | 놓침 | |
| `mint(…, 1)`은 1 Cred가 아니라 1e-18 Cred | Low | 놓침 | |
| 돈은 `<=`, 이벤트는 `<` → random이 딱 같을 때 승자가 다름 | Low | 놓침 | |

### 1. mintRapper 재진입 — 돈이 없어도 재진입은 된다
```solidity
uint256 tokenId = _nextTokenId++;
_safeMint(msg.sender, tokenId);          // 받는 쪽이 컨트랙트면 onERC721Received 실행 = 내 차례
rapperStats[tokenId] = RapperStats({...}) // 아직 저장 전 → 약점이 전부 기본값 false
```
| 상태 | 실력 |
|---|---|
| 정상 새 래퍼 | 50 |
| **내 차례 동안의 새 래퍼** | **65** |
| 4일 맡긴 래퍼 | 75 |

- 그 틈에 `goOnStageOrBattle`을 부르면 스테이킹 없이 유리하게 배틀한다 (cross-contract reentrancy).
- 65 vs 50이면 승률 약 56%. 한 번은 근소해도 반복하면 쌓인다.
- 수정: 능력치를 먼저 저장하고 `_safeMint`를 마지막에 (CEI).

### 2·3. 빈손으로 도전하기
```solidity
} else {
    // credToken.transferFrom(msg.sender, address(this), _credBet);   // 주석 처리돼 있음
    _battle(_tokenId, _credBet);
}
```
- **지면:** `transferFrom`이 잔액 부족으로 revert → 전부 없던 일. 방어자는 여전히 무대 위.
- **이기면:** `transfer`가 컨트랙트에 있는 방어자의 돈을 보냄 → 내 잔액은 아무도 확인하지 않음.
- → 이길 때까지 반복. 도박이 아니라 시간문제.
- `_tokenId`는 실력을 읽을 때만 쓰이고 주인 확인이 없다 → 남의 최고 래퍼 번호를 쓰면 된다.

PoC 결과: 래퍼도 Cred도 없는 공격자가 **앨리스의 래퍼로 앨리스를 이기고** 4 Cred를 전부 가져감.
```solidity
while (cred.balanceOf(attacker) == 0) {
    vm.warp(block.timestamp + 12);
    vm.prank(attacker);
    try rapBattle.goOnStageOrBattle(0, 4) {} catch {}   // 지면 revert → 다시
    tries++;
}
```

수정안: `_battle` 앞에서 **주인 확인 + Cred 먼저 받기**, 승자에게 `totalPrize`를 **한 번에** 전송.
돈을 미리 받게 고치면 `_battle`의 지급 코드도 같이 고쳐야 한다. 안 그러면 진 도전자는 두 번 내고, 이긴 도전자는 자기 돈을 못 돌려받는다.

### 4. 난수 미리 계산하기
```solidity
// RapBattle
keccak256(abi.encodePacked(block.timestamp, block.prevrandao, msg.sender)) % totalBattleSkill
// 공격 컨트랙트 안에서는
keccak256(abi.encodePacked(block.timestamp, block.prevrandao, address(this))) % total
```
- 세 재료 모두 **같은 트랜잭션 안에서** 읽을 수 있다. 먼저 계산해 보고, 질 값이면 안 들어가고 다음 블록을 기다린다.
- 식을 그대로 복사하면 틀린다. `RapBattle`이 보는 `msg.sender`는 **나를 부른 사람이 아니라 나(공격 컨트랙트)** 다.
- 이기는 조건은 `random > defenderSkill`. 내 실력이 아니라 **방어자 실력**이 기준이다.
- 실력 50으로 75를 상대해 시작 시간 256가지에서 전부 이겼다. H-1을 고쳐도 남는 별개의 버그다.
- 조작이 아니라 **예측**이다. 보고서에서는 이 단어를 구분해야 한다.

### 무대에서 내려올 수 없음 → 생각보다 약하다 (Low)
처음에는 방어자의 NFT와 Cred가 갇힌다고 봤다. 그런데 **자기 자신에게 도전**하면 배틀이 끝나면서 둘 다 돌아온다. 불편하지만 잃지는 않는다.
→ 심각도는 실제로 어떻게 되는지 **끝까지 따라가 본 다음** 정한다.

### 놓친 것에서 얻은 질문
1. 이 컨트랙트로 들어오는 **입구가 몇 개**이고, 전부 장부에 기록되나? (직접 보낸 NFT)
2. 이 변수는 **누가 쓰고 누가 읽나?** 쓰는 곳이 없으면 약속이 안 지켜진다 (`battlesWon`)
3. 숫자가 그냥 `1`이면 **단위**가 뭔가? (18자리 토큰의 1은 1e-18개)
4. 비교 기호가 **경계값**에서도 맞나? 같은 것을 두 번 검사하면 서로 일치하나? (`<=`와 `<`)

## 안전하다고 확인한 것 (@ok)
- `stake`에 남의 래퍼 → `transferFrom`이 주인을 확인해 revert, 장부 기록도 함께 취소
- `unstake` 두 번·재진입 → 지급 전에 `stakes`를 지워서 두 번째는 `require`에 걸림
- 100일 맡기기 → `mint(…, 1)`이 네 번뿐이라 최대 4 Cred
- 무대에 오를 때 남의 래퍼·없는 Cred → 두 `transferFrom`이 막음
- `updateRapperStats`, `mint` → Streets만 부를 수 있음
- `getRapperSkill` → 계산 방식은 README와 다르게 적혀 있지만 결과(50~75)는 같음

## 배운 것
- 재진입 = "돈을 다시 꺼내기"가 아니라 **남의 코드가 실행되는 틈에, 정리가 덜 된 상태를 이용하기**.
- CEI의 뜻: **제어권을 넘겨주더라도 할 게 없게 만든다.**
- `transferFrom(A, B, …)`은 A의 지갑에서, `transfer(B, …)`는 **이 컨트랙트**에서 나간다. 이 차이가 버그였다.
- 안전장치는 `require`로만 있지 않다. `transferFrom` 안에 숨어 있기도 하다. 한쪽 분기에만 있으면 다른 쪽을 의심한다.
- 확률이 끼는 공격의 PoC는 승패가 아니라 **항상 깨지는 약속**(실력 65)을 assert한다.

## 비교
| | 혼자 | 힌트로 |
|---|---|---|
| Puppy Raffle | 2 | 6 |
| One Shot | 3 | 3 |

One Shot은 이 밖에 놓친 것이 4개(모두 Low 쪽)다. "혼자"도 부품 설명과 질문 순서는 도움을 받았다.

**같은 버그인지 확인하는 질문:** 이미 찾은 버그를 고쳤다고 치자. 그래도 남아 있나? 남으면 다른 버그다.
