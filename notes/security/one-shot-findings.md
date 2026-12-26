# One Shot 감사 보고서 (초안)

- 대상: [Cyfrin/2024-02-one-shot](https://github.com/Cyfrin/2024-02-one-shot) `src/` 전체 (CodeHawks First Flight #10, 연습용)
- Solidity `^0.8.20` · Ethereum, Arbitrum
- 상태: **초안.** 심각도는 내 판단이고, 최종본에서 PoC 코드를 모두 붙인다.

| 심각도 | 개수 |
|---|---|
| High | 4 |
| Low | 6 |
| Info | 1 |

| ID | 제목 |
|---|---|
| [H-1](#h-1) | 도전자의 베팅 금액을 미리 받지 않음 |
| [H-2](#h-2) | 도전자가 래퍼의 주인인지 확인하지 않음 |
| [H-3](#h-3) | `mintRapper` 재진입으로 약점 없는 래퍼 사용 |
| [H-4](#h-4) | 배틀의 난수를 미리 계산할 수 있음 |
| [L-1 ~ L-6](#low) | 아래 표 |

## High

<a id="h-1"></a>
### [H-1] 도전자의 베팅 금액을 미리 받지 않아, Cred가 없는 공격자가 방어자의 돈을 가져갈 수 있다

**설명:** `goOnStageOrBattle`은 도전자에게서 베팅 금액을 받지 않고 배틀을 시작한다. 지면 `transferFrom`이 잔액 부족으로 revert되어 배틀이 없던 일이 되고, 이기면 컨트랙트에 있던 방어자의 돈을 받는다.

```solidity
} else {
@>  // credToken.transferFrom(msg.sender, address(this), _credBet);
    _battle(_tokenId, _credBet);
}
```

**영향:** 무대에 오른 방어자는 베팅한 Cred를 전부 잃는다. PoC에서 Cred가 0인 공격자가 3번 만에 4 Cred를 모두 가져갔다.

**공격 순서:**
1. 방어자가 Cred를 걸고 무대에 오른다.
2. 공격자가 Cred 0인 상태로 방어자와 같은 금액을 적어 도전한다.
3. 지면 revert되어 아무것도 잃지 않는다. 다음 블록에 2번을 반복한다.
4. 이기면 방어자가 건 Cred를 받는다.

**PoC:** `testChallengeWithoutCred` PASS

**수정:** 배틀 전에 도전자의 베팅 금액을 먼저 받고, 승자에게 합계를 한 번에 보낸다.

<a id="h-2"></a>
### [H-2] 도전자가 래퍼의 주인인지 확인하지 않아, 래퍼가 없는 사람도 남의 래퍼로 배틀할 수 있다

**설명:** `goOnStageOrBattle`은 도전자가 넣은 `_tokenId`의 주인이 호출자인지 확인하지 않는다. 그래서 남의 래퍼 번호는 물론, 존재하지 않는 번호(예: 999, 실력 65로 계산됨)로도 배틀할 수 있다.

**영향:** 공격자는 스테이킹을 한 번도 하지 않고 가장 강한 래퍼의 실력을 쓴다. 새 래퍼를 상대로 승률이 49%에서 약 59%로 오른다(없는 번호는 약 56%). "능력치는 스테이킹으로만 오른다", "자기 래퍼로 배틀한다"는 약속이 깨진다.

**공격 순서:**
1. 방어자가 자기 래퍼로 무대에 오른다.
2. 래퍼가 없는 공격자가 남의 래퍼 번호를 넣어 도전한다.
3. 주인 확인 없이 그 래퍼의 실력으로 승패가 정해진다.

**PoC:** `testChallengeWithStolenRapper` PASS

**수정:** 배틀 전에 주인을 확인한다.
```solidity
require(oneShotNft.ownerOf(_tokenId) == msg.sender, "Not your rapper");
```

<a id="h-3"></a>
### [H-3] `mintRapper`가 능력치를 저장하기 전에 `_safeMint`를 호출해, 약점 없는 새 래퍼로 배틀할 수 있다

> Medium으로 볼 수도 있다. 최종본에서 정한다.

**설명:** `_safeMint`는 받는 쪽이 컨트랙트면 `onERC721Received`를 부른다. 이때 능력치는 아직 저장되지 않아 약점이 모두 기본값 `false`다. CEI를 지키지 않아 생기는 재진입이다.

```solidity
    uint256 tokenId = _nextTokenId++;
@>  _safeMint(msg.sender, tokenId);
@>  rapperStats[tokenId] = RapperStats({weakKnees: true, heavyArms: true, ...});
```

**영향:** 공격자는 이 틈에 `goOnStageOrBattle`을 불러 스테이킹 없이 실력 65로 배틀한다(정상 새 래퍼는 50). 새 래퍼를 상대로 승률이 49%에서 약 56%로 오르고, 민팅이 무료라 새 래퍼로 계속 반복할 수 있다.

**공격 순서:**
1. 방어자가 무대에 오른다.
2. 공격자의 컨트랙트가 `mintRapper`를 부른다.
3. `onERC721Received` 안에서 방금 받은 래퍼로 도전한다.
4. 배틀이 끝난 뒤에야 약점이 저장된다.

**PoC:** `testMintReentrancySkill` PASS (민팅 도중 실력 65, 끝난 뒤 50)

**수정:** 능력치를 먼저 저장하고 `_safeMint`를 마지막에 호출한다.

<a id="h-4"></a>
### [H-4] 배틀의 난수를 미리 계산할 수 있어, 공격자가 이길 때만 도전해 방어자의 돈을 가져갈 수 있다

**설명:** `_battle`은 `block.timestamp`, `block.prevrandao`, `msg.sender`로 만든 난수로 승자를 정한다. 세 값은 모두 같은 트랜잭션 안에서 읽을 수 있어, 공격 컨트랙트가 배틀 전에 결과를 똑같이 계산할 수 있다.

**영향:** 무대에 오른 방어자는 베팅한 Cred를 전부 잃는다. PoC에서 실력 50인 공격자가 실력 75인 방어자를 상대로, 시작 시간을 바꾼 256번의 실행에서 모두 이겼다.

**공격 순서:**
1. 방어자가 Cred를 걸고 무대에 오른다.
2. 공격 컨트랙트가 배틀과 같은 식으로 난수를 계산한다.
3. 지는 값이면 도전하지 않고 다음 블록을 기다린다.
4. 이기는 값이면 같은 트랜잭션에서 도전해 돈을 가져간다.

**PoC:** `testPredictRandom` PASS (runs: 256)

<details><summary>공격 컨트랙트의 핵심</summary>

```solidity
function attack(uint256 myTokenId) external returns (bool) {
    uint256 defenderSkill = rapBattle.getRapperSkill(rapBattle.defenderTokenId());
    uint256 mySkill = rapBattle.getRapperSkill(myTokenId);

    uint256 total = defenderSkill + mySkill;
    uint256 random =
        uint256(keccak256(abi.encodePacked(block.timestamp, block.prevrandao, address(this)))) % total;

    if (random > defenderSkill) {
        rapBattle.goOnStageOrBattle(myTokenId, 4);
        return true;
    }
    return false; // 질 것 같으면 안 들어간다
}
```
</details>

**수정:** 블록 값 대신 Chainlink VRF처럼 미리 알 수 없는 난수를 쓴다. 도전자의 돈을 먼저 받아 두고, 난수가 나온 뒤에는 취소할 수 없게 한다.

<a id="low"></a>
## Low

| ID | 문제 | 영향 | 수정 |
|---|---|---|---|
| L-1 | `Streets`에 NFT를 `safeTransferFrom`으로 직접 보내면 받아 주지만 장부(`stakes`)에 주인이 없다 | 그 NFT를 꺼낼 방법이 없다 (Medium으로 볼 수도 있음) | `onERC721Received` 제거. 장부에 없는 NFT만 돌려주는 구조 함수 추가 |
| L-2 | 무대에 오른 방어자가 내려오는 함수가 없다 | 도전자가 없으면 NFT와 Cred가 묶인다. 지금은 자기 자신에게 도전하면 꺼낼 수 있지만, H-2를 고치면 같은 래퍼로는 그 길도 막힌다 | 취소 함수 추가 |
| L-3 | `battlesWon`을 올리는 코드가 없다 | 이겨도 기록이 0으로 남는다 | RapBattle만 부를 수 있는 증가 함수 추가 |
| L-4 | `mint(…, 1)`은 18자리 토큰에서 1e-18 Cred다 | "하루 1 Cred" 약속과 다르다 | `1e18`을 쓰거나 `decimals`를 0으로 |
| L-5 | 돈은 `random <=`, 이벤트는 `random <`로 승자를 정한다 | random이 방어자 실력과 같으면 이벤트에 진 사람이 승자로 남는다 | 둘 다 `<`로 통일 |
| L-6 | owner가 `CredToken`과 `OneShot`의 Streets 주소를 언제든 바꿀 수 있다 | owner 키가 털리면 Cred 무한 발행과 능력치 변경이 가능하다 (중앙화) | 한 번만 설정하게 하거나 multisig·timelock 사용 |

## Info
- I-1: `_battle`의 `totalPrize`는 계산만 하고 쓰지 않는다.
