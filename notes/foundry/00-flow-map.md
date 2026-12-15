# 흐름 지도: Remix에서 Foundry 테스트까지

> 디테일을 외우기 전에 **왜 이 순서로 배웠나**를 먼저 잡는 페이지. 폰으로 읽기만 해도 된다.
> 한 줄 요약: **브라우저에서 손으로 하던 일을, 내 컴퓨터에서 명령어와 코드로 자동화하고, 그걸 증명(테스트)할 수 있게 만드는 과정.**

## 큰 그림
```
[Remix] 손으로 배포·버튼 클릭
   │  "매번 손으로 하기 힘들고, 기록이 안 남는다"
   ▼
[Foundry Simple Storage] 내 컴퓨터에서 빌드·배포·호출         (12/11)
   │  forge build → forge create → forge script → cast call / send
   │  "배포는 되는데, 코드가 맞는지는 어떻게 증명하지?"
   ▼
[Foundry Fund Me ①②] 테스트 작성                              (12/13)
   │  forge test, setUp, assertEq
   │  함정: owner가 내가 아니다 → 배포한 자 vs 호출한 자
   ▼
[Fund Me ③] 가격피드 주소를 constructor로 받게 리팩터링
   │  "Sepolia 주소가 코드에 박혀 있으면 로컬에서 테스트를 못 한다"
   ▼
[포크 테스트] --fork-url로 Sepolia 상태를 빌려와서 테스트
   │  "되긴 하는데 인터넷이 필요하고 느리다"
   ▼
[remappings + Chainlink 설치] 진짜 interface 규격 가져오기
   ▼
[Mock] 로컬에 가짜 가격 피드를 직접 배포 → 인터넷 없이 테스트
   ▼
[HelperConfig] 체인마다 진짜/Mock 주소를 자동으로 고르기          (12/15)
   │  테스트와 배포가 같은 스크립트 → broadcast 안의 배포자 = 지갑
   ▼
[Lottery] 약한 난수 → VRF 요청/콜백, event, 언제 vs 누가 막기
   ▼
[다음] Smart Contract Security: 감사 프로세스, PasswordStore, Puppy Raffle
```

## 각 단계가 앞 단계의 어떤 불편을 해결했나
| 단계 | 앞에서 불편했던 것 | 해결 | 자세히 |
|---|---|---|---|
| Foundry Simple Storage | Remix는 손으로 클릭, 기록 없음 | 명령어로 빌드·배포·호출, 스크립트로 반복 | [Simple Storage](01-simple-storage.md) |
| 테스트 | 배포해도 맞는지 증명 못 함 | `forge test`로 자동 검사 | [Fund Me 테스트](02-fundme-test-fork-mock.md) |
| 리팩터링 | 주소가 하드코딩 → 로컬에선 빈 집 | constructor로 주소를 받음 | 〃 |
| 포크 | 로컬엔 Chainlink가 없음 | Sepolia 상태를 빌려옴 | 〃 |
| Mock | 포크는 인터넷 필요, 느림 | 가짜 가격 피드를 로컬에 배포 | 〃 |
| HelperConfig | 테스트는 Mock, 배포는 진짜… 코드를 두 벌 관리 | chainid로 자동 선택, 테스트가 배포 스크립트를 거침 | [HelperConfig](03-helperconfig-withdraw-storage.md) |
| Lottery | 블록 값 난수는 예측 가능 | VRF 요청 → 콜백, 콜백 보내는 사람 검사 | [Lottery](04-lottery-vrf.md) |

## 오늘 꼭 남길 개념 3개
1. **msg.sender = 지금 실행 중인 함수를 바로 앞에서 부른 자.** 그 줄이 **어느 컨트랙트 코드 안에 적혀 있나**를 보면 답이 나온다.
   - 배포(`new FundMe()`) → 생성자에서 정해짐 → `i_owner` (고정)
   - 호출(`fundMe.fund()`) → 호출할 때마다 새로 정해짐 → 장부의 키
2. **로컬 체인은 빈 동네.** Sepolia 주소를 불러도 그 자리에 코드가 없다 → revert. 해결은 포크(빌려오기) 또는 Mock(직접 짓기).
3. **remappings = import 주소의 별명표.** `@chainlink/contracts/` 같은 별명을 `lib/...` 실제 경로로 바꿔 준다. 없으면 `File not found`.

## 명령어 지도
| 하고 싶은 것 | 명령어 |
|---|---|
| 새 프로젝트 | `forge init 이름` |
| 컴파일 | `forge build` |
| 테스트 전부 | `forge test -vv` |
| 테스트 하나 | `forge test --mt 테스트이름 -vv` |
| 포크 테스트 | `forge test --fork-url <RPC 주소>` |
| 라이브러리 받기 | `forge install 깃허브주인/저장소@버전` |
| 배포 (한 번) | `forge create 파일:컨트랙트 --rpc-url ... --account ... --broadcast` |
| 배포 (스크립트) | `forge script 파일 --rpc-url ... --account ... --sender ... --broadcast` |
| 읽기 (무료) | `cast call 주소 "함수()"` |
| 쓰기 (트랜잭션) | `cast send 주소 "함수(타입)" 값 --account ...` |
