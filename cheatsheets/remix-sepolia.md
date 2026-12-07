# Remix + Sepolia 사용법

## 배포
1. Compile 탭에서 컴파일 (초록 체크)
2. Deploy 탭 → Environment: **Browser Extension → Sepolia Testnet - MetaMask**
3. CONTRACT 드롭다운에서 배포할 컨트랙트 선택 → **Deploy** → MetaMask 확인
4. Deployed Contracts에 카드가 생김

## 함수 종류 구분 (함수 이름 옆 점이나 버튼 색)
| 표시 | 뜻 | MetaMask 창 |
|---|---|---|
| 파란색, **Call** | view/pure, 읽기 | 안 뜸, 무료 |
| 주황색, **Transact** | 상태 변경 | 뜸, 가스비 |
| 빨간색, **Transact** | payable | 뜸, ETH 같이 보낼 수 있음 |

## ETH 같이 보내기 (Value 칸)
- **정수만** 들어간다. 소수점 X
- 0.01 ETH → 단위 `finney` + `10`, 또는 `gwei` + `10000000`
- 보낸 뒤 **Value를 0으로 되돌린다.** 다른 호출에 실수로 ETH가 실리지 않게

## "Gas estimation failed" 창
- 거래가 실패할 거라는 예고. 메시지에 `require`의 문구가 보인다 (예: `Not enough ETH`)
- **Cancel.** 억지로 Send 하면 실패하면서 가스비만 낸다

## 이미 있는 컨트랙트 불러오기 (At Address)
1. 그 컨트랙트의 인터페이스(또는 코드) 파일을 컴파일
2. Deploy 탭 → **Deployed Contracts** → **+ Add Contract**
3. 주소 입력 (예: Chainlink Sepolia ETH/USD `0x694AA1769357215DE4FAC081bf1f309aDC325306`)
4. 거래 없이 버튼이 생긴다 = 코드의 `타입(주소)`와 같은 일

## 콘솔 읽기
- `data: 0x...` → calldata. 앞 4바이트가 함수 선택자
- `hash:`가 비어 있으면 Call(거래 아님)
- `logs: 1` → 이벤트가 없는데도 찍히면 EIP-7708 ETH Transfer 로그
- `[Routescan] Polling timed out` → 자동 검증 플러그인 메시지, 배포와 무관

## 컨트랙트 검증 (Verify)
- Sourcify, Blockscout, Etherscan에서 소스 코드를 공개하면 탐색기에서 코드와 함수를 볼 수 있다

## Sepolia ETH 받기
- Google Cloud Web3 faucet이 쉽다
- Alchemy faucet은 메인넷 잔액과 활동 기록이 필요하다
