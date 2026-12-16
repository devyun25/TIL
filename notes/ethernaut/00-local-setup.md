# Ethernaut 로컬 실행 (Anvil + localhost:3000)

> 한 줄 요약: **가스비 0원으로 Ethernaut를 내 컴퓨터에서 돌린다.** 터미널 2개 + 메타마스크 Localhost.

## 왜 로컬인가 (2026-12-10 사건)
Sepolia에서 `Get new instance`가 실패(status 0)하고 **0.006 ETH만 날아갔다.**
- Etherscan: Gas Limit 2,700,000 중 2,436,490(90%) 사용 후 `execution reverted`
- Ethernaut 본체 주소의 최근 트랜잭션: **다른 사람들의 `Create Level Instance`도 거의 전부 실패**
- 유일하게 성공한 건은 가스 약 446만 사용 → 새 컨트랙트 생성 비용이 사이트가 잡은 가스 한도보다 커진 것으로 추정 (확정 아님)
- 교훈: 실패 트랜잭션 → 가스 사용량 → **같은 컨트랙트의 다른 트랜잭션 패턴**으로 "내 문제인지 공통 문제인지" 가른다. 같은 걸 계속 재시도하지 않는다.

## 처음 설치 (WSL, 한 번만)
```bash
# nvm (sudo 불필요). yarn이 없다고 sudo apt install cmdtest 하면 안 됨: 이름만 같은 다른 프로그램
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
source ~/.bashrc

cd ~/web3
git clone https://github.com/OpenZeppelin/ethernaut.git
cd ethernaut
nvm install && nvm use        # .nvmrc 버전에 맞춤
npm install -g yarn
yarn install
```
`client/src/constants.js`에서 **딱 한 줄만** 주석 해제:
```js
export const ACTIVE_NETWORK = NETWORKS.LOCAL;
```
(전부 주석이면 undefined, 두 줄이면 중복 선언 에러)

## 매번 켤 때
```bash
# 터미널 1 (켜 둔 채로)
cd ~/web3/ethernaut && nvm use
yarn network                  # Anvil, chain id 31337, 127.0.0.1:8545

# 터미널 2
cd ~/web3/ethernaut && nvm use
yarn deploy:contracts         # 질문에 y. 체인을 새로 켰으면 매번 다시!
yarn start:ethernaut          # http://localhost:3000
```

## 메타마스크
| 항목 | 값 |
|---|---|
| 네트워크 | Localhost, RPC `http://127.0.0.1:8545`, Chain ID `31337` |
| 계정 | Anvil 0번 `0xf39F…2266` (니모닉 `test test … junk`) |

⚠️ Anvil 키는 **전 세계에 공개된 테스트 키.** 로컬 전용. 실제 네트워크에서 절대 사용 금지.

## 함정과 해결
| 증상 | 원인 | 해결 |
|---|---|---|
| `Game not deployed` 창 | 메타마스크 **사이트별 네트워크**가 메인넷. 지갑 위쪽은 Localhost여도 사이트는 따로 기억함 | 메타마스크 맨 아래 `localhost:3000` 줄의 네트워크 아이콘 → Localhost |
| Deploy game 누르니 "You are on a mainnet" | 사이트가 받은 chainId가 1/137/10/42161/56 (소스 `deploycontract.js`의 조건) | **취소.** 위와 같은 원인 |
| `Unable to retrieve level instance… not mined within 50 blocks` | 체인을 새로 켰는데 MetaMask가 **옛날 nonce**를 기억 → 체인이 앞 번호를 기다리며 처리 안 함 | MetaMask 설정 → Developer tools(또는 Advanced) → **Clear activity / Reset account** → 새로고침. 체인을 껐다 켤 때마다 |
| `cast`로 보낸 뒤 Submit이 멈춤 | `cast`가 같은 계정 nonce를 MetaMask 몰래 올림 | 위와 같이 활동 데이터 지우기 |
| 새 터미널에서 `nvm: command not found` | 시작 파일의 깨진 줄(`source/Users/...`, 띄어쓰기 없음) 때문에 `~/.bashrc`가 안 읽힘 | 임시: `source ~/.bashrc` / 근본: `grep -n "Users/chaey" ~/.bash_profile ~/.profile ~/.bashrc`로 그 줄 찾아 고치기 |

## 확인 명령
```bash
# 배포 결과 파일의 본체 주소
grep -o '"ethernaut": *"[^"]*"' client/src/gamedata/deploy.local.json
# 그 주소에 코드가 실제로 있나 (0x만 나오면 없음 = 체인 재시작됨 → 재배포)
cast code 0x5FbDB2315678afecb367f032d93F642f64180aa3 --rpc-url http://127.0.0.1:8545 | head -c 40
```
```js
// 브라우저 콘솔: 사이트가 보는 체인
await ethereum.request({ method: "eth_chainId" })   // '0x7a69' = 31337이면 정상
```

## 공격 컨트랙트 배포·호출 (로컬 anvil)
> 명령어 전체 정리: [forge · cast · anvil](../../cheatsheets/foundry-cast.md)
```bash
# --unlocked --from: anvil 기본 계정을 키 없이 사용 (로컬 전용)
forge create src/공격.sol:공격 --rpc-url http://127.0.0.1:8545 --unlocked --from 0xf39F...2266 --broadcast   # ETH 같이: --value 0.001ether
cast send <공격 주소> "함수(타입,타입)" 값1 값2 --rpc-url http://127.0.0.1:8545 --unlocked --from 0xf39F...2266
cast storage <주소> <슬롯> --rpc-url http://127.0.0.1:8545
```
```js
contract.address            // 인스턴스 주소 (레벨마다, 새로 받을 때마다 다름)
```
- Foundry 테스트(PoC)로 먼저 풀고, 게임 화면은 확인용. 테스트의 `vm.prank`는 콘솔에선 필요 없음(MetaMask 계정이 보냄).

## 레벨 코드만 필요할 때
웹 화면 없이 `~/web3/ethernaut/contracts/src/levels/`의 원본을 Foundry 프로젝트로 가져와 **공격을 테스트로** 쓴다. (= 감사 PoC 방식)
