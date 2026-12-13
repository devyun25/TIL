# Foundry Simple Storage (2026-12-11)

> Remix에서 하던 빌드 → 배포 → 호출을 내 컴퓨터에서 명령어로. 로컬 체인은 Anvil(`http://127.0.0.1:8545`, chainId 31337).
> [흐름 지도](00-flow-map.md)에서 첫 칸.

## 조각 1: 프로젝트와 빌드
```
foundry-simple-storage/
├── src/       ← 내 컨트랙트 (SimpleStorage.sol)
├── test/      ← 테스트
├── script/    ← 배포 스크립트
├── lib/       ← 받아 온 라이브러리 (forge-std 등)
├── out/       ← 빌드 결과 (abi, bytecode)
└── foundry.toml
```
- `forge build` → `out/`에 결과가 생긴다.
- **abi = 메뉴판** (어떤 함수가 있고 인자가 뭔지). **bytecode = 기계어** (EVM이 실제로 실행하는 것).
  - creation code(배포용, 생성자 포함)와 runtime code(배포 후 체인에 남는 것)가 따로 있다. 둘 다 `0x6080604052`로 시작한다.

```bash
forge inspect SimpleStorage methodIdentifiers   # 함수 이름 → 4바이트 selector 표
cast calldata "store(uint256)" 42
# 0x6057361d 000…002a   ← selector + 42(0x2a)를 32바이트로 채운 것
```
- methodIdentifiers는 **calldata의 앞 4바이트**만 보여 준다. 실제 calldata = selector + 인자.

## 조각 2: 키를 안전하게 (keystore)
```bash
cast wallet import anvil0 --interactive   # 개인키 붙여넣기 → 비밀번호로 암호화해서 저장
cast wallet list
```
- `--private-key 0x...`를 명령어에 직접 쓰면 **bash 기록(history)에 남는다.** 그래서 keystore를 쓴다.
- Anvil 0번 키는 **전 세계에 공개된 테스트 키**다. 로컬 체인 전용. 진짜 돈과 절대 같이 쓰지 않는다.
- anvil0 주소: `0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`

## 조각 3: 배포 두 가지
```bash
# (1) 한 번 배포
forge create src/SimpleStorage.sol:SimpleStorage --rpc-url http://127.0.0.1:8545 --account anvil0 --broadcast

# (2) 스크립트로 배포 (반복·자동화용)
forge script script/DeploySimpleStorage.s.sol --rpc-url http://127.0.0.1:8545 --account anvil0 --sender 0xf39F...2266 --broadcast
```
- 스크립트는 `vm.startBroadcast()` ~ `vm.stopBroadcast()` 사이의 일을 **진짜 트랜잭션으로** 보낸다.
- `--broadcast`를 빼면 **시뮬레이션만** 한다 (돈 안 씀, 체인 안 바뀜).
- 조각 2와 3이 처음엔 안 이어졌던 이유: 조각 3의 `--account anvil0`이 **조각 2에서 저장한 keystore 이름**이다.

### 컨트랙트 주소는 "배포한 계정 + 그 계정의 nonce"로 정해진다
| anvil0의 nonce | 생긴 컨트랙트 주소 |
|---|---|
| 0 | `0x5FbDB2315678afecb367f032d93F642f64180aa3` |
| 1 | `0xe7f1725E7734CE288F8367e1Bb143E90bb3F0512` |
| 2 | `0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0` |
- 코드 내용과 상관없다. Anvil을 다시 켜면 nonce가 0부터라 **같은 주소가 다시** 나온다.
- 스크립트 안의 `new SimpleStorage()`도 broadcast 중이라 **anvil0이 보낸 트랜잭션**으로 기록된다 → anvil0의 다음 nonce 주소가 된다.

## 조각 4: 읽기 vs 쓰기
```bash
cast call 0x5FbD...0aa3 "retrieve()" --rpc-url http://127.0.0.1:8545          # 읽기
cast send 0x5FbD...0aa3 "store(uint256)" 42 --rpc-url http://127.0.0.1:8545 --account anvil0   # 쓰기
```
| | `cast call` | `cast send` |
|---|---|---|
| 체인 상태 | 안 바뀜 | 바뀜 (블록에 기록) |
| 서명 | 필요 없음 | 필요 → keystore 비밀번호를 묻는다 |
| 비용 | 무료 | 가스 (store 43,762 / addPerson 112,442) |
| Remix로 치면 | 파란 버튼 | 주황 버튼 |

## 감사 관점
- `store`에 접근 제어가 없다 → **누구나** 값을 바꾼다 ([감사 체크리스트](../../cheatsheets/smart-contract-audit.md) 1번).
- 테스트 키·개인키 취급은 그 자체가 보안 습관. 명령어 기록, 화면 캡처, `.env` 커밋 주의.
