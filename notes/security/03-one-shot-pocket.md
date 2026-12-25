# One Shot 정찰 노트 (폰으로 보기)

> 이 파일 하나로 네 컨트랙트를 모두 볼 수 있다. **힌트는 없다.** 모든 함수를 똑같은 형식으로 적었고, 어디가 이상한지는 표시하지 않았다.
> 코드 출처: [Cyfrin/2024-02-one-shot](https://github.com/Cyfrin/2024-02-one-shot) (CodeHawks First Flight #10)

메모는 [메모장](03-one-shot-memo.md)에. 정찰이 끝날 때까지 남의 보고서는 검색하지 않는다.

**바로 가기:** [약속](#약속) · [질문](#질문) · [보는 순서](#보는-순서) · [1 CredToken](#1-credtoken) · [2 OneShot](#2-oneshot) · [3 Streets](#3-streets) · [4 RapBattle](#4-rapbattle) · [부품 사전](#부품-사전)

## 약속
README에 적힌 내용. 코드가 이것과 다르면 버그 후보다.

1. 새 래퍼: `weakKnees`, `heavyArms`, `spaghettiSweater` = true, `calmAndReady` = false, `battlesWon` = 0
2. 능력치를 올리는 방법은 Streets 스테이킹뿐
3. 맡긴 래퍼는 하루에 1 Cred, 최대 4
4. 하루 지날 때마다 다음 배틀에 도움이 되게 능력치가 바뀐다
5. 모든 래퍼의 기본 실력은 50. 약점이 하나 없어질 때마다 +5, `calmAndReady`가 true면 +10
6. 실력이 높을수록 이길 확률이 높고, 승자는 무작위로 정해진다
7. 승자는 두 베팅의 합계를 받는다
8. 유저는 래퍼를 만들고, 자기 래퍼를 맡기고 되찾고, 무대에 올라 배틀할 수 있어야 한다

배포할 체인: Ethereum, Arbitrum · Solidity `^0.8.20` · 알려진 문제: 없음

## 질문
**함수마다 7개**
1. 누가 불러도 되나? 언제 불러도 되나?
2. 돈이 나가는 줄과 상태를 바꾸는 줄의 순서는?
3. 반복문이 도는 배열의 길이를 누가 늘릴 수 있나?
4. 형변환이나 계산에서 값이 조용히 바뀌지 않나?
5. 난수의 재료는 누구나 알 수 있는 값인가?
6. 잔액을 판단 근거로 쓰는 곳은?
7. 주석·README의 약속과 코드가 다른 곳은?

**입력값 괴롭히기:** 0 / 엄청 큰 수 / 내 것이 아닌 것 / 두 번 / 순서 바꾸기
→ 막는 줄을 손가락으로 짚는다. 있으면 `@ok`, 못 찾으면 `@audit?`

## 보는 순서
의심스러운 순서가 아니라 **짧은 것부터, 부르는 순서대로**. 함수 하나에 5분.

**첫째 날 (12/25)**
- [ ] `CredToken`: [setStreetsContract](#setstreetscontract), [mint](#mint)
- [ ] `OneShot`: [setStreetsContract](#setstreetscontract-1), [updateRapperStats](#updaterapperstats)
- [ ] `OneShot`: [getRapperStats, getNextTokenId](#getrapperstats-getnexttokenid)

**둘째 날 (12/26)**
- [ ] `Streets`: [onERC721Received](#onerc721received)
- [ ] `RapBattle`: [getRapperSkill](#getrapperskill)
- [ ] `RapBattle`: [_battle](#_battle) (제일 길어서 15분)

**시간이 남으면 한 번 더**
- [ ] [stake](#stake), [unstake](#unstake), [mintRapper](#mintrapper), [goOnStageOrBattle](#goonstageorbattle)

**함수마다 네 가지**
1. **누가** 부를 수 있나? 그 사람이 나쁜 마음을 먹으면?
2. **원래 기능**과 코드가 정말 같은가?
3. **약속 8개** 중 관련된 것은? 지켜지나?
4. **이상한 값**(0, 엄청 큰 수, 남의 것)을 넣으면 어느 줄이 막나?

괜찮으면 `@ok`와 이유 한 줄. **5분 안에 답이 안 나오면 `@audit?`나 `@?`로 표시하고 다음으로 간다.**

## 어디까지 봤나
| 함수 | 상태 |
|---|---|
| `stake`, `unstake`, `mintRapper`, `goOnStageOrBattle` | 한 바퀴 봄 (다시 봐도 좋음) |
| `_battle` | 돈 흐름은 봄, 나머지는 아직 |
| 그 외 전부 | 아직 |

---

## 1 CredToken
배틀에 거는 돈(ERC20 토큰). 부모: `ERC20`, `Ownable`

- `_streetsContract` (private): Streets 주소
- constructor: 이름 `Credibility`, 기호 `CRED`, 주인 = 배포한 사람

### setStreetsContract
**원래 기능:** 주인이 Streets 주소를 등록한다
```solidity
function setStreetsContract(address streetsContract) public onlyOwner {
    _streetsContract = Streets(streetsContract);
}
```
- 부를 수 있는 사람: 주인 (`onlyOwner`)

### mint
**원래 기능:** Streets가 스테이킹 보상으로 Cred를 발행한다
```solidity
modifier onlyStreetContract() {
    require(msg.sender == address(_streetsContract), "Not the streets contract");
    _;
}

function mint(address to, uint256 amount) public onlyStreetContract {
    _mint(to, amount);
}
```
- 부를 수 있는 사람: Streets
- `_mint(to, amount)`: 새 토큰을 찍어 `to`에게 준다

---

## 2 OneShot
래퍼 NFT와 능력치 보관. 부모: `IOneShot`, `ERC721URIStorage`, `Ownable`

- `_nextTokenId` (private): 다음 래퍼 번호, 0부터
- `_streetsContract` (private): Streets 주소
- `rapperStats` (public mapping): 번호 → 능력치. 저장 안 한 번호는 기본값(false, 0)
- `RapperStats` 구조체: `bool` 네 개 + `uint256 battlesWon`

### setStreetsContract
**원래 기능:** 주인이 Streets 주소를 등록한다
```solidity
function setStreetsContract(address streetsContract) public onlyOwner {
    _streetsContract = Streets(streetsContract);
}
```
- 부를 수 있는 사람: 주인

### mintRapper
**원래 기능:** 누구나 약점을 모두 가진 새 래퍼를 만든다
```solidity
function mintRapper() public {
    uint256 tokenId = _nextTokenId++;
    _safeMint(msg.sender, tokenId);

    // Initialize metadata for the minted token
    rapperStats[tokenId] =
        RapperStats({weakKnees: true, heavyArms: true, spaghettiSweater: true, calmAndReady: false, battlesWon: 0});
}
```
- 부를 수 있는 사람: 누구나
- `_nextTokenId++`: 지금 값을 주고 나서 1 올린다
- `_safeMint`: NFT를 준 뒤, 받는 쪽이 컨트랙트면 `onERC721Received`를 부른다

### updateRapperStats
**원래 기능:** Streets가 맡긴 결과를 능력치에 반영한다
```solidity
modifier onlyStreetContract() {
    require(msg.sender == address(_streetsContract), "Not the streets contract");
    _;
}

function updateRapperStats(
    uint256 tokenId,
    bool weakKnees,
    bool heavyArms,
    bool spaghettiSweater,
    bool calmAndReady,
    uint256 battlesWon
) public onlyStreetContract {
    RapperStats storage metadata = rapperStats[tokenId];
    metadata.weakKnees = weakKnees;
    metadata.heavyArms = heavyArms;
    metadata.spaghettiSweater = spaghettiSweater;
    metadata.calmAndReady = calmAndReady;
    metadata.battlesWon = battlesWon;
}
```
- 부를 수 있는 사람: Streets
- `storage` 변수에 쓰면 실제 저장된 값이 바뀐다

### getRapperStats, getNextTokenId
**원래 기능:** 능력치와 다음 번호를 보여 준다
```solidity
function getRapperStats(uint256 tokenId) public view returns (RapperStats memory) {
    return rapperStats[tokenId];
}

function getNextTokenId() public view returns (uint256) {
    return _nextTokenId;
}
```
- `view`: 읽기만 한다

---

## 3 Streets
래퍼를 맡겨 성장시키고 Cred를 버는 곳. 부모: `IERC721Receiver`

- `Stake` 구조체: `startTime`(맡긴 시각), `owner`(맡긴 사람)
- `stakes` (public mapping): 번호 → `Stake`
- `oneShotContract`, `credContract` (public): constructor에서 받은 주소

### stake
**원래 기능:** 유저가 자기 래퍼를 맡긴다
```solidity
function stake(uint256 tokenId) external {
    stakes[tokenId] = Stake(block.timestamp, msg.sender);
    emit Staked(msg.sender, tokenId, block.timestamp);
    oneShotContract.transferFrom(msg.sender, address(this), tokenId);
}
```
- 부를 수 있는 사람: 누구나
- `block.timestamp`: 지금 블록의 시각(초)
- NFT `transferFrom(A, B, id)`: A가 주인이 아니거나 허락이 없으면 revert

### unstake
**원래 기능:** 맡긴 사람이 래퍼를 되찾고, 맡긴 날만큼 Cred와 능력치를 받는다
```solidity
function unstake(uint256 tokenId) external {
    require(stakes[tokenId].owner == msg.sender, "Not the token owner");
    uint256 stakedDuration = block.timestamp - stakes[tokenId].startTime;
    uint256 daysStaked = stakedDuration / 1 days;

    // Assuming RapBattle contract has a function to update metadata properties
    IOneShot.RapperStats memory stakedRapperStats = oneShotContract.getRapperStats(tokenId);

    emit Unstaked(msg.sender, tokenId, stakedDuration);
    delete stakes[tokenId]; // Clear staking info

    // Apply changes based on the days staked
    if (daysStaked >= 1) {
        stakedRapperStats.weakKnees = false;
        credContract.mint(msg.sender, 1);
    }
    if (daysStaked >= 2) {
        stakedRapperStats.heavyArms = false;
        credContract.mint(msg.sender, 1);
    }
    if (daysStaked >= 3) {
        stakedRapperStats.spaghettiSweater = false;
        credContract.mint(msg.sender, 1);
    }
    if (daysStaked >= 4) {
        stakedRapperStats.calmAndReady = true;
        credContract.mint(msg.sender, 1);
    }

    // Only call the update function if the token was staked for at least one day
    if (daysStaked >= 1) {
        oneShotContract.updateRapperStats(
            tokenId,
            stakedRapperStats.weakKnees,
            stakedRapperStats.heavyArms,
            stakedRapperStats.spaghettiSweater,
            stakedRapperStats.calmAndReady,
            stakedRapperStats.battlesWon
        );
    }

    // Continue with unstaking logic (e.g., transferring the token back to the owner)
    oneShotContract.transferFrom(address(this), msg.sender, tokenId);
}
```
- 부를 수 있는 사람: `stakes`에 적힌 owner
- 정수 나눗셈은 나머지를 버린다
- `delete`: 그 칸을 기본값(0, 0 주소)으로 되돌린다
- `memory` 변수는 복사본. `updateRapperStats`를 불러야 저장된다

### onERC721Received
**원래 기능:** 이 컨트랙트가 NFT를 받을 수 있다고 답한다
```solidity
function onERC721Received(address, address, uint256, bytes calldata) external pure override returns (bytes4) {
    return IERC721Receiver.onERC721Received.selector;
}
```
- 부를 수 있는 사람: 누구나
- `_safeMint`, `safeTransferFrom`으로 NFT를 받을 때 불린다

---

## 4 RapBattle
Cred를 걸고 래퍼끼리 배틀하는 곳. 부모: 없음

- `oneShotNft`, `credToken` (public): constructor에서 받은 주소
- `defender`, `defenderBet`, `defenderTokenId` (public): 무대에서 기다리는 사람의 주소, 건 금액, 래퍼 번호
- 상수: `BASE_SKILL` = 65, `VICE_DECREMENT` = 5, `VIRTUE_INCREMENT` = 10

```solidity
event OnStage(address indexed defender, uint256 tokenId, uint256 credBet);
event Battle(address indexed challenger, uint256 tokenId, address indexed winner);
```

### goOnStageOrBattle
**원래 기능:** 자기 래퍼로 Cred를 걸고 무대에 오른다. 기다리는 사람이 있으면 배틀한다
```solidity
function goOnStageOrBattle(uint256 _tokenId, uint256 _credBet) external {
    if (defender == address(0)) {
        defender = msg.sender;
        defenderBet = _credBet;
        defenderTokenId = _tokenId;

        emit OnStage(msg.sender, _tokenId, _credBet);

        oneShotNft.transferFrom(msg.sender, address(this), _tokenId);
        credToken.transferFrom(msg.sender, address(this), _credBet);
    } else {
        // credToken.transferFrom(msg.sender, address(this), _credBet);
        _battle(_tokenId, _credBet);
    }
}
```
- 부를 수 있는 사람: 누구나

### _battle
**원래 기능:** 같은 금액을 건 두 래퍼 중 승자를 정하고 상금을 준다
```solidity
function _battle(uint256 _tokenId, uint256 _credBet) internal {
    address _defender = defender;
    require(defenderBet == _credBet, "RapBattle: Bet amounts do not match");
    uint256 defenderRapperSkill = getRapperSkill(defenderTokenId);
    uint256 challengerRapperSkill = getRapperSkill(_tokenId);
    uint256 totalBattleSkill = defenderRapperSkill + challengerRapperSkill;
    uint256 totalPrize = defenderBet + _credBet;

    uint256 random =
        uint256(keccak256(abi.encodePacked(block.timestamp, block.prevrandao, msg.sender))) % totalBattleSkill;

    // Reset the defender
    defender = address(0);
    emit Battle(msg.sender, _tokenId, random < defenderRapperSkill ? _defender : msg.sender);

    // If random <= defenderRapperSkill -> defenderRapperSkill wins, otherwise they lose
    if (random <= defenderRapperSkill) {
        // We give them the money the defender deposited, and the challenger's bet
        credToken.transfer(_defender, defenderBet);
        credToken.transferFrom(msg.sender, _defender, _credBet);
    } else {
        // Otherwise, since the challenger never sent us the money, we just give the money in the contract
        credToken.transfer(msg.sender, _credBet);
    }
    totalPrize = 0;
    // Return the defender's NFT
    oneShotNft.transferFrom(address(this), _defender, defenderTokenId);
}
```
- `internal`: `goOnStageOrBattle`을 통해서만 불린다
- `keccak256(...)`: 재료를 섞어 큰 숫자로 만든다. 재료가 같으면 결과도 같다
- `a % n`: 나머지. 결과는 0부터 n-1까지
- `조건 ? A : B`: 참이면 A, 거짓이면 B
- 토큰 `transfer(B, 양)`: 이 컨트랙트 → B
- 토큰 `transferFrom(A, B, 양)`: A → B. 잔액이나 허락이 모자라면 revert

### getRapperSkill
**원래 기능:** 래퍼의 실력을 계산한다
```solidity
function getRapperSkill(uint256 _tokenId) public view returns (uint256 finalSkill) {
    IOneShot.RapperStats memory stats = oneShotNft.getRapperStats(_tokenId);
    finalSkill = BASE_SKILL;
    if (stats.weakKnees) {
        finalSkill -= VICE_DECREMENT;
    }
    if (stats.heavyArms) {
        finalSkill -= VICE_DECREMENT;
    }
    if (stats.spaghettiSweater) {
        finalSkill -= VICE_DECREMENT;
    }
    if (stats.calmAndReady) {
        finalSkill += VIRTUE_INCREMENT;
    }
}
```
- 부를 수 있는 사람: 누구나 (`view`)

---

## 부품 사전
| 부품 | 하는 일 |
|---|---|
| `ERC20` | 토큰 표준: `name`, `symbol`, `decimals`(따로 정하지 않으면 18), `totalSupply`, `balanceOf`, `transfer`, `approve`, `allowance`, `transferFrom`, 내부용 `_mint`·`_burn` |
| `ERC721` | NFT 표준: `ownerOf`(주인), `balanceOf`(가진 개수), `approve`, `transferFrom`, `safeTransferFrom`, 내부용 `_mint`·`_safeMint` |
| `ERC721URIStorage` | 번호마다 이미지·설명 주소(URI)를 저장하는 기능 추가 |
| `Ownable` | 주인 한 명. `onlyOwner`, `transferOwnership`, `renounceOwnership` |
| `modifier`의 `_;` | 이 자리에 원래 함수 내용이 들어간다 |
| `indexed` | 이벤트를 그 값으로 검색할 수 있게 한다 |
| `block.prevrandao` | 블록에 들어 있는 난수 값 |
| `abi.encodePacked` | 여러 값을 이어 붙여 하나의 bytes로 만든다 |
| revert | 그 트랜잭션에서 한 일이 전부 취소된다 |
