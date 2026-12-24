# 세 번째 감사: One Shot (진행 중)

> CodeHawks First Flight #10 (2024-02, 201줄). 새 First Flight가 없고 사이트가 점검 중이라, 지난 대회 코드로 **힌트를 줄여서** 연습한다. 끝날 때까지 남의 보고서는 보지 않는다.

래퍼 NFT를 만들고(OneShot) → 맡겨서 Cred와 능력치를 얻고(Streets) → Cred를 걸고 배틀한다(RapBattle).

## 방법
1. README에서 **깨지면 안 되는 약속**을 "예/아니오"로 답할 수 있게 뽑기
   - 새 래퍼는 약점을 모두 가진다 / 능력치는 Streets로만 오른다 / 승자가 양쪽 돈을 모두 갖는다 / 유저는 **자기** 래퍼를 쓴다 / 하루 1 Cred, 최대 4
2. 함수마다 읽기 노트: 누가 부를 수 있나, 돈·NFT가 **누구 → 누구**로 가나
3. 떠오르길 기다리지 말고 **입력값 괴롭히기**: 0 / 엄청 큰 수 / 내 것이 아닌 것 / 두 번 / 순서 바꾸기 → 막는 줄을 손가락으로 짚는다. 있으면 `@ok`, 없으면 `@audit`
4. 의심되면 PoC

## 찾은 것 (PoC까지)
| 내용 | PoC | 찾은 방식 |
|---|---|---|
| `mintRapper` 재진입: 능력치 저장 전에 `_safeMint`가 제어권을 넘김 | PASS | 공격은 직접, `_safeMint` 동작은 힌트 |
| 도전자의 Cred를 미리 받지 않음 → Cred 0개로 이길 때까지 도전 | PASS | **혼자** |
| 도전자가 래퍼 주인인지 확인하지 않음 | PASS | **혼자** |
| 무대에 오른 방어자가 내려올 함수가 없음 | 아직 | **혼자** |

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

## 안전하다고 확인한 것 (@ok)
- `stake`에 남의 래퍼 → `transferFrom`이 주인을 확인해 revert, 장부 기록도 함께 취소
- `unstake` 두 번·재진입 → 지급 전에 `stakes`를 지워서 두 번째는 `require`에 걸림
- 100일 맡기기 → `mint(…, 1)`이 네 번뿐이라 최대 4 Cred
- 무대에 오를 때 남의 래퍼·없는 Cred → 두 `transferFrom`이 막음

## 배운 것
- 재진입 = "돈을 다시 꺼내기"가 아니라 **남의 코드가 실행되는 틈에, 정리가 덜 된 상태를 이용하기**.
- CEI의 뜻: **제어권을 넘겨주더라도 할 게 없게 만든다.**
- `transferFrom(A, B, …)`은 A의 지갑에서, `transfer(B, …)`는 **이 컨트랙트**에서 나간다. 이 차이가 버그였다.
- 안전장치는 `require`로만 있지 않다. `transferFrom` 안에 숨어 있기도 하다. 한쪽 분기에만 있으면 다른 쪽을 의심한다.
- 확률이 끼는 공격의 PoC는 승패가 아니라 **항상 깨지는 약속**(실력 65)을 assert한다.

## 비교
| | 혼자 | 힌트 |
|---|---|---|
| Puppy Raffle | 2 | 6 |
| One Shot (진행 중) | 3 | 1 |

"혼자"도 부품 설명과 질문 순서는 도움을 받았다. 심각도는 정찰을 마친 뒤 확정한다.
