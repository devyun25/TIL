# 헷갈렸던 것, 틀렸던 것 모음

> 퀴즈에서 틀리거나 설명을 듣고도 헷갈렸던 것만 모았다. 시험 전, 실전 전에 이것만 훑는다.
> 형식: ❌ 내가 생각한 것 → ✅ 실제

## 리눅스
| ❌ | ✅ | 자세히 |
|---|---|---|
| 하드 링크 = 원본의 백업 | 같은 데이터에 붙은 **이름 하나 더**. 원본을 고치면 같이 바뀐다 | [링크](notes/linux/01-files-links.md) |
| `rm`은 데이터를 지운다 | **이름표**를 뗀다. 링크 수가 0이 돼야 데이터가 지워진다 | [링크](notes/linux/01-files-links.md) |
| `>`와 `1>`은 다르다 | `>` = `1>` (정상 출력만) | [리다이렉션](notes/linux/04-fd-redirection-pipe.md) |
| `2>&1`은 2를 1에 영구 연결 | 2를 **지금 1이 가는 곳**으로 복사. 순서가 중요 (`> f 2>&1` ≠ `2>&1 > f`) | [리다이렉션](notes/linux/04-fd-redirection-pipe.md) |
| 권한 없으면 chmod부터 | `id`로 내 그룹부터 확인. chmod는 소유자만 가능 | [권한](notes/linux/03-permissions-users.md) |
| 화면에 보이는 게 파일 내용 전부 | `\r` 같은 제어 문자가 숨어 있을 수 있다. `cat -A`로 확인 | [리다이렉션](notes/linux/04-fd-redirection-pipe.md) |

## 솔리디티
| ❌ | ✅ | 자세히 |
|---|---|---|
| `msg.value`는 내가 입력한 단위(finney 등) | **항상 wei**. Remix 단위는 입력 편의용 | [payable](notes/solidity/04-payable-require-state.md) |
| `+=`나 `=`나 비슷 | `+=` 입금(누적), `=` 고쳐 쓰기(덮어씀) | [payable](notes/solidity/04-payable-require-state.md) |
| 0.8은 안전하니 음수 형변환하면 revert | 산술(+ - *)만 검사. **형변환은 검사 없이** `uint256(-1)` = 최댓값 | [payable](notes/solidity/04-payable-require-state.md) |
| public이면 누구나 값을 바꿀 수 있다 | public은 **읽기(게터)만** 만든다. 바꾸려면 바꾸는 함수가 필요 | [기본](notes/solidity/01-basics.md) |
| 게터는 `getX()`, pure, 값 고정 | 변수와 **같은 이름**, **view**, 저장된 변수를 반환 | [기본](notes/solidity/01-basics.md) |
| mapping에 없는 키를 넣으면 revert | **0(기본값)**. revert는 배열 범위 밖일 때 | [기본](notes/solidity/01-basics.md) |
| 빈 배열의 `arr(0)`은 0을 준다 | **revert**. 0번 칸 자체가 없다 | [기본](notes/solidity/01-basics.md) |
| 인터페이스 = Chainlink 데이터 복사본 | **부르는 방법(메뉴판)**만 있다. 데이터와 코드는 그 주소에 | [호출](notes/solidity/03-calling-contracts.md) |
| 인터페이스 함수는 우리가 만든 것 | Chainlink가 만든 함수의 **이름과 타입만 적어 둔 것** | [호출](notes/solidity/03-calling-contracts.md) |
| `타입(주소)`는 새 컨트랙트를 만든다 | 새로 만드는 건 `new`. `타입(주소)`는 이미 있는 주소에 메뉴판 씌우기 | [호출](notes/solidity/03-calling-contracts.md) |
| require에 걸려도 위 줄까지는 반영 | **전부 되돌림**. 가스비만 소모 | [payable](notes/solidity/04-payable-require-state.md) |
| `/1e18`은 wei를 ETH로 바꾸는 것 | 1e18 × 1e18 = 1e36이 된 걸 **한 겹 벗기는 것** | [오라클](notes/solidity/05-oracle-decimals.md) |
| modifier 안의 `msg.sender`는 constructor 때문에 배포자다 | 배포자로 **고정**된 건 `owner`. `msg.sender`는 **지금 부른 사람**(매번 바뀜) | [owner/withdraw](notes/solidity/06-owner-withdraw-reentrancy.md) |
| owner 변수가 있으면 주인만 출금할 수 있다 | 확인하는 코드(`onlyOwner`)가 없으면 **아무나** 출금. 돈은 `msg.sender`에게 감 | [owner/withdraw](notes/solidity/06-owner-withdraw-reentrancy.md) |
| 장부는 하나 | **명단**(`funders`, 주소 배열)과 **금액 장부**(`addressToAmountFunded`, mapping) 두 개 | [owner/withdraw](notes/solidity/06-owner-withdraw-reentrancy.md) |
| `call`은 실패하면 알아서 되돌린다 | `false`만 준다. **`require(callSuccess)`**로 직접 확인. 안 하면 장부만 지워지고 돈은 남음 | [owner/withdraw](notes/solidity/06-owner-withdraw-reentrancy.md) |
| `transfer`가 더 안전하다 | 2300 가스 고정이라 받는 쪽이 컨트랙트이거나 가스 규칙이 바뀌면 실패. `call` + 결과 확인 | [owner/withdraw](notes/solidity/06-owner-withdraw-reentrancy.md) |
| 재진입은 장부를 안 지워서 생긴다 | **너무 늦게** 지워서. 외부 호출 전에 상태를 바꾼다 (Checks-Effects-Interactions) | [owner/withdraw](notes/solidity/06-owner-withdraw-reentrancy.md) |
| 배포한 컨트랙트에 출금 함수를 나중에 추가할 수 있다 | 배포된 코드는 못 고친다. 새로 배포하면 새 주소의 새 컨트랙트. 예전 돈은 갇힘 (locked ether) | [owner/withdraw](notes/solidity/06-owner-withdraw-reentrancy.md) |
| transaction cost 차이가 작으면 별 차이 없다 | 모든 트랜잭션에 기본료 21,000이 섞인 착시. **빼서 절댓값**으로 비교 (GasTest: 둘 다 2,165) | [Fund Me 완료](notes/solidity/07-constant-immutable-error-receive.md) |
| constant와 immutable은 같다 | 값을 정하는 **때**가 다르다. constant = 코드 작성 시, immutable = 배포 시(constructor) | [Fund Me 완료](notes/solidity/07-constant-immutable-error-receive.md) |
| require의 쉼표 뒤는 실패하면 실행되는 문장 | **에러 메시지**일 뿐 | [Fund Me 완료](notes/solidity/07-constant-immutable-error-receive.md) |
| require를 if-revert로 바꿀 때 조건은 그대로 | **반대로 뒤집는다.** `>=` → `<`, `==` → `!=`, `a && b` → `!a \|\| !b` | [Fund Me 완료](notes/solidity/07-constant-immutable-error-receive.md) |
| receive는 돈이 올 때만 실행 | **data가 비면** 0원이어도 실행 (실험 C) | [Fund Me 완료](notes/solidity/07-constant-immutable-error-receive.md) |
| `call{value: x}("")`를 받으면 fallback | data가 비었으니 **receive**. receive가 없을 때만 fallback. 재진입 공격 코드는 receive에 | [Fund Me 완료](notes/solidity/07-constant-immutable-error-receive.md) |
| 선택자는 맞고 인자가 틀려도 fallback으로 간다 | 선택자가 맞으면 **그 함수로** 간 뒤 인자 해독 실패로 revert. fallback은 선택자가 없을 때만 | [Fund Me 완료](notes/solidity/07-constant-immutable-error-receive.md) |
| receive/fallback은 withdraw 같은 함수 안에 넣는다 | **컨트랙트 바로 안**, 다른 함수 옆. `function` 키워드 없이 `external payable` | [Fund Me 완료](notes/solidity/07-constant-immutable-error-receive.md) |
| 콘솔에서 `authenticate(ethernaut0)` | 문자열은 **따옴표**. 없으면 변수 이름으로 읽어 ReferenceError | [Ethernaut 0](notes/ethernaut/level-00-hello-ethernaut.md) |
| Fallback은 그냥 돈 보내면 owner가 된다 | receive의 require에 **contributions > 0** 조건. contribute로 먼저 기여금을 만들어야 함 | [Ethernaut 1](notes/ethernaut/level-01-fallback.md) |
| 메타마스크 지갑 화면이 Localhost면 사이트도 Localhost | 최신 메타마스크는 **사이트별로 네트워크를 따로** 기억. 맨 아래 사이트 줄에서 확인 | [Ethernaut 로컬](notes/ethernaut/00-local-setup.md) |
| 트랜잭션이 실패하면 가스 한도를 올려서 다시 | 먼저 **같은 컨트랙트의 다른 트랜잭션**도 실패하는지 본다. 공통 문제면 재시도는 돈 낭비 | [Ethernaut 로컬](notes/ethernaut/00-local-setup.md) |
| constructor가 아래에 있으면 위 선언에 적용 안 된다 | Solidity는 위에서 아래로 실행하지 않는다. 배포 시 초기값 → constructor 순서 | [Fund Me 완료](notes/solidity/07-constant-immutable-error-receive.md) |
| 테스트에서 `msg.sender`는 배포한 사람 | **그 함수를 바로 앞에서 부른 자.** 테스트 함수 안은 Foundry 기본 호출자(0x1804), FundMe 안은 테스트 컨트랙트(0x7FA9) | [Fund Me 테스트](notes/foundry/02-fundme-test-fork-mock.md) |
| 장부 키가 0x7FA9인 건 "테스트 컨트랙트가 배포해서" | **fund()를 부른 게** 테스트 컨트랙트라서. 배포(i_owner)와 호출(장부 키)은 별개 사건 | [Fund Me 테스트](notes/foundry/02-fundme-test-fork-mock.md) |
| 로컬 테스트에서 Sepolia 가격피드를 부르면 된다 | 로컬 체인의 그 주소는 **코드 없는 빈 집** → revert. 포크나 Mock 필요 | [Fund Me 테스트](notes/foundry/02-fundme-test-fork-mock.md) |
| `makeAddr`로 만든 유저는 바로 송금 가능 | 지갑이 **0 ETH**. `vm.deal`로 잔액을 넣어야 함 | [Fund Me 테스트](notes/foundry/02-fundme-test-fork-mock.md) |
| `@chainlink/...`는 설치만 하면 import된다 | `@chainlink`는 별명. **remappings**로 `lib/` 실제 경로에 연결해야 함 | [Fund Me 테스트](notes/foundry/02-fundme-test-fork-mock.md) |
| Mock 가격은 18자리로 넣는다 | 진짜 Chainlink처럼 **8자리**(`2000e8`). 형식이 다르면 틀린 코드도 PASS | [Fund Me 테스트](notes/foundry/02-fundme-test-fork-mock.md) |
| `public`이면 안전하게 공개된 함수 | `public`은 **가시성**(밖에서 부를 수 있음). 누가 부를지(권한)는 `onlyOwner` 같은 걸 따로 걸어야 함 | [12/13 기록](daily/2026-12/13.md) |
| 컨트랙트 주소는 코드로 정해진다 | **배포 계정 + nonce**로 정해진다 | [Simple Storage](notes/foundry/01-simple-storage.md) |
| require→if에서 비교만 뒤집으면 된다 | **`&&` ↔ `||`도 바꾼다** (드모르간). `require(a && b)` → `if (!a || !b) revert`. 그대로 두면 owner 검사가 사라짐 | [12/15 기록](daily/2026-12/15.md) |
| 컨트랙트 몸통에 `if`를 써도 된다 | 실행 문장(`if`, 대입, `emit`)은 **함수 안**에만. 몸통엔 선언만 (선언+초기값은 OK) | [Lottery](notes/foundry/04-lottery-vrf.md) |
| 배포 스크립트가 배포하면 owner = 스크립트 컨트랙트 | **broadcast 안**이면 배포자 = 지갑 (테스트에선 0x1804) | [HelperConfig](notes/foundry/03-helperconfig-withdraw-storage.md) |
| 잔액 비교 기준은 아무 때나 적어도 된다 | 기준점은 사건 **전에**. 후에 적으면 이미 바뀐 값이 기준이 됨 | [HelperConfig](notes/foundry/03-helperconfig-withdraw-storage.md) |
| interface 타입 상태 변수는 storage에 없다 | 내용은 주소 하나 → 일반 상태 변수, 슬롯 차지 (constant/immutable만 빠짐) | [HelperConfig](notes/foundry/03-helperconfig-withdraw-storage.md) |
| Mock 파일도 `.t.sol` | `.t.sol` = 테스트 파일. Mock은 소품이라 `test/mocks/이름.sol` | [Lottery](notes/foundry/04-lottery-vrf.md) |
| 함수를 `private`으로 바꾸면 남이 못 부른다 = 권한 | `private`은 **이 컨트랙트 안에서만**. owner도 밖에서 못 불러 기능이 망가짐. 권한은 `onlyOwner` | [PasswordStore](notes/security/01-passwordstore-audit.md) |
| getter에 owner 검사가 있으면 아무도 못 읽는다 | 검사는 **함수를 거칠 때만**. `cast storage`/`vm.load`는 함수를 안 부르고 칸을 직접 읽음 | [PasswordStore](notes/security/01-passwordstore-audit.md) |
| 보고서 한 항목에 관련 버그를 같이 써도 된다 | **한 항목 = 원인 하나.** 섞으면 하나만 고치고 끝낼 수 있음 | [PasswordStore](notes/security/01-passwordstore-audit.md) |
| `설계도이름.함수()`로 부른다 | **배포된 인스턴스**(소문자 변수)에 대고 부른다. `returns` 없는 함수는 결과를 변수에 못 받음 | [PasswordStore](notes/security/01-passwordstore-audit.md) |
| `/* constructor */` 주석이 달린 함수는 constructor | 이름이 컨트랙트와 다르면(`Fal1out`) **평범한 public 함수**. 지금은 `constructor` 키워드만 인정 | [Ethernaut 2](notes/ethernaut/level-02-fallout.md) |
| `payable` 함수는 돈을 내야 실행된다 | `payable` = 받을 **수 있다**. 0 ETH로도 실행됨 | [Ethernaut 2](notes/ethernaut/level-02-fallout.md) |
| 지갑이 직접 부르면 `tx.origin != msg.sender`가 참 | 직접 부르면 둘은 **항상 같다**. 중간에 컨트랙트를 끼워야 달라짐 | [Ethernaut 4](notes/ethernaut/level-04-telephone.md) |
| Coin Flip은 운에 맡기는 문제 | 같은 tx에서 같은 공식을 계산하면 **100%** | [Ethernaut 3](notes/ethernaut/level-03-coin-flip.md) |
| tx.origin은 항상 피해자 | **트랜잭션을 처음 시작한 지갑**. 내가 시작하면 나, 피싱이면 피해자 | [Ethernaut 4](notes/ethernaut/level-04-telephone.md) |
| delegatecall 안의 msg.sender = delegatecall한 컨트랙트 | **원래 호출자 그대로**. storage도 호출한 쪽 것 | [Ethernaut 6](notes/ethernaut/level-06-delegation.md) |
| receive가 없으면 ETH를 못 받는다 | `selfdestruct`, 배포 전 송금으로 **강제 입금** 가능 | [Ethernaut 7](notes/ethernaut/level-07-force.md) |
| `cast send 주소 "attack(0x값)"` | 따옴표 안은 **시그니처(타입)**: `"attack(address)" 0x값` | [Ethernaut 7](notes/ethernaut/level-07-force.md) |
| 테스트가 PASS면 공격이 증명된 것 | **assert가 있어야** 증명. assert 없으면 revert만 안 나도 PASS | [Puppy Raffle](notes/security/02-puppy-raffle-audit.md) |
| `internal` 함수는 제대로 동작 안 한다 | `internal` = 이 컨트랙트 안에서만 부를 수 있음. 동작은 정상. 문제는 **아무도 안 부른다**(dead code) | [Puppy Raffle](notes/security/02-puppy-raffle-audit.md) |
| uint64 오버플로는 가능성이 희박 | 최댓값 ≈ 18.4 ETH. 참가비 1 ETH·수수료 20%면 **약 93명**에 넘친다. 직접 계산하기 | [Puppy Raffle](notes/security/02-puppy-raffle-audit.md) |
| 개발자 잘못이니 심각도를 낮춘다 | 심각도는 **영향 × 가능성**만. 모든 버그는 개발자 잘못 | [Puppy Raffle](notes/security/02-puppy-raffle-audit.md) |
| 직접 훔치는 게 아니면 Low | 돈이 **잘못 가거나 묶여도** 자금 피해. Puppy Raffle 환불 빈칸 = High | [Puppy Raffle](notes/security/02-puppy-raffle-audit.md) |
| 0 주소가 당첨되면 상금이 영영 사라진다 | `_safeMint(address(0))`가 revert → 트랜잭션 전체 취소 (추첨 실패) | [Puppy Raffle](notes/security/02-puppy-raffle-audit.md) |

## 웹
| ❌ | ✅ | 자세히 |
|---|---|---|
| POST 폼 데이터는 응답 헤더에 | **요청 바디**. 방향부터: 내가 보내는 건 요청 | [HTTP](notes/web/01-http-basics.md) |
| `get('name', 'guest')`에 값이 없으면 빈 값 | 두 번째 칸 **기본값 'guest'** | [Flask](notes/web/02-flask-code-reading.md) |
| SQL에 입력을 이어 붙여도 문제없다 | 입력이 **코드가 된다** (SQL Injection). `?` 자리표시자 사용 | [취약점](notes/web/04-vuln-patterns.md) |
| render_template이 f-string보다 위험 | 반대. 템플릿은 **자동 이스케이프**, f-string HTML이 XSS | [취약점](notes/web/04-vuln-patterns.md) |
| 세션은 항상 서버에 저장 | **Flask 기본 session은 서명된 쿠키**(브라우저 저장). 보이지만 못 고침 | [쿠키/세션](notes/web/03-cookie-session.md) |
| 로그인 검사가 있으면 안전 | 로그인(인증)과 **내 것인지(인가)**는 다르다 | [취약점](notes/web/04-vuln-patterns.md) |
| `<script>`는 어디서나 실행된다 | `innerHTML`로 넣으면 **실행 안 됨** → `<img src=x onerror=...>` | [XSS/CSRF](notes/web/05-xss-csrf.md) |
| 워게임에서 "good"이 뜨면 성공 | 봇이 페이지를 열었다는 뜻뿐. `/memo`나 로그인으로 **직접 확인** | [XSS/CSRF](notes/web/05-xss-csrf.md) |
| 주소창에 페이로드를 쳐도 똑같다 | 쿼리의 `+`는 **공백**. 직접 테스트할 땐 `%2B` | [XSS/CSRF](notes/web/05-xss-csrf.md) |
| CSRF는 응답을 읽어야 한다 | 요청이 **가기만 하면** 된다. `<img>`가 깨져도 상관없음 | [XSS/CSRF](notes/web/05-xss-csrf.md) |
| HttpOnly면 XSS가 막힌다 | 쿠키 **읽기만** 막는다. 스크립트는 여전히 돈다 | [XSS/CSRF](notes/web/05-xss-csrf.md) |
| 이스케이프는 `<script>` 같은 명령어를 지우는 것 | `<` `>` `"` `'` `&` **특수 문자를** 글자 표기로 바꾸는 것 | [XSS/CSRF](notes/web/05-xss-csrf.md) |
| 특수한 이스케이프 문자를 넣으면 뚫린다 | 이스케이프 자체는 안 뚫린다. **들어간 자리**(따옴표 없는 속성, `href`, JS)가 다르면 뚫린다 | [XSS/CSRF](notes/web/05-xss-csrf.md) |
| DOM XSS 입력은 서버가 준 값에서 온다 | **주소창(URL)** → 페이지 JS → `innerHTML`. 서버를 안 거친다 | [XSS/CSRF](notes/web/05-xss-csrf.md) |
| xss-2에서 script가 안 되는 건 "innerHTML 때문" | 반쪽. innerHTML로 넣은 **script 태그만** 실행 안 하는 규칙. **이벤트 핸들러는** 실행됨 | [XSS/CSRF](notes/web/05-xss-csrf.md) |
| 상태 변경을 POST로 바꾸면 CSRF가 막힌다 | 폼 자동 제출로 똑같이 보낸다. 방어는 **공격자가 모르는 값**(토큰, 현재 비번) | [XSS/CSRF](notes/web/05-xss-csrf.md) |
| GET이냐 POST냐가 취약점이다 | 값을 어디에 넣느냐(주소/바디)의 차이. 취약점은 **확인 없이 중요한 곳에 닿는 것** | [XSS/CSRF](notes/web/05-xss-csrf.md) |
| `127.0.0.1`은 정해진 한 컴퓨터 | **요청하는 쪽 자신**. 내 브라우저면 내 PC, 서버가 요청하면 서버 | [SSRF](notes/web/06-ssrf.md) |
| `127.0.0.1` 글자를 막으면 SSRF가 막힌다 | `127.1`, `0.0.0.0`, `LOCALHOST`, `2130706433` 등 **다른 표기**로 뚫림. 풀린 IP로 검사해야 함 | [SSRF](notes/web/06-ssrf.md) |
| 밖에서 못 들어가는 내부 서버는 안전 | **서버 자신을 시키면** 들어가진다 (SSRF, csrf-1의 봇) | [SSRF](notes/web/06-ssrf.md) |
| 화면에 버튼이 없으면 그 기능은 못 쓴다 | 요청을 **직접** 보내면 된다. 숨김 ≠ 보안 | [Access Control](notes/web/07-access-control.md) |
| Burp에서 요청이 안 가면 서버 문제 | 헤더 끝 **빈 줄**(엔터 두 번)이 없으면 서버가 계속 기다린다 → timeout | [Access Control](notes/web/07-access-control.md) |
| 커맨드 인젝션의 `#`은 특별한 공격 기호 | 셸 **주석**. 서버가 붙여 둔 남은 `"`를 지우려고 쓴다 | [Command Injection](notes/web/08-command-injection.md) |
| 입력칸 `pattern` 검사가 있으면 안전 | 브라우저 쪽 검사. 요청을 직접 보내면 무시 | [Command Injection](notes/web/08-command-injection.md) |
| 악성 업로드 = 웹 셸(RCE)뿐 | `.html`/`.svg`만 올라가도 저장형 XSS → 쿠키 탈취, CSRF | [파일 취약점](notes/web/09-file-vulnerability.md) |
| 업로드 필터가 `.php`를 막으면 안전 | `.phtml`, `.php5`, `.pht`도 PHP로 실행될 수 있다 (Apache `FilesMatch`) | [파일 취약점](notes/web/09-file-vulnerability.md) |
| `../`는 정확한 개수만큼 | 루트에서 `..`는 루트에 머문다. 넉넉히 넣어도 된다 | [파일 취약점](notes/web/09-file-vulnerability.md) |
| SQLi 서브쿼리는 아무 데나 붙이면 된다 | INSERT의 VALUES 안에서는 **값이 들어갈 자리**에만. `', (SELECT ...))#` | [SQL Injection](notes/web/10-sql-injection.md) |
| 파일 업로드 취약점 = 경로를 따라가 트리 유추 | 그건 **다운로드**(Path Traversal, 읽기). 업로드는 실행될 파일을 **쓰기** (웹 셸 RCE, html/svg XSS) | [파일 취약점](notes/web/09-file-vulnerability.md) |
| 재진입은 돈(ETH)을 받을 때만 된다 | `_safeMint` 같은 **남의 코드를 부르는 곳**이면 어디든. 다른 컨트랙트의 함수도 부를 수 있다 | [One Shot](notes/security/03-one-shot-audit.md) |
| `_safeMint`는 이름대로 안전하다 | 받는 쪽의 `onERC721Received`를 부른다 → 제어권이 넘어간다 | [One Shot](notes/security/03-one-shot-audit.md) |
| revert돼도 앞에서 바꾼 상태(`defender = 0`)는 남는다 | 트랜잭션 전체가 없던 일. 방어자는 그대로 무대 위 | [One Shot](notes/security/03-one-shot-audit.md) |
| 토큰 `transfer(B, 양)`도 A가 B에게 보내는 것 | 보내는 쪽은 **이 줄을 실행하는 컨트랙트** | [One Shot](notes/security/03-one-shot-audit.md) |
| 재진입 `receive`에서 `attack()`을 다시 부른다 | 입금은 한 번, **출금만** 반복 | [Re-entrancy](notes/ethernaut/level-10-reentrancy.md) |
| 변수에 담아 둔 `elevator.top()`은 자동으로 갱신된다 | 그 순간의 복사본. 다시 읽어야 한다 | [Elevator](notes/ethernaut/level-11-elevator.md) |
| `bytes32`를 줄이면 뒤쪽이 남는다 | `bytes`는 **앞**이 남고, `uint`는 **뒤**가 남는다 | [Privacy](notes/ethernaut/level-12-privacy.md) |
| XSS도 Prepared Statement로 막는다 | 그건 SQL 전용. XSS는 **출력할 때 이스케이프** | [JWT 노트의 비교표](notes/web/12-jwt.md) |
| JWT 내용은 암호화돼 있다 | 누구나 읽는다. 못 하는 건 **위조** | [JWT](notes/web/12-jwt.md) |
| 컨트랙트의 난수 식을 공격 컨트랙트에 그대로 복사하면 된다 | 저쪽의 `msg.sender`는 **나(공격 컨트랙트)** 다 → 내 코드에서는 `address(this)` | [One Shot](notes/security/03-one-shot-audit.md) |
| `msg.sender`는 부른 함수의 주소 | 함수는 주소가 없다. **나를 부른 쪽**의 주소 | [One Shot](notes/security/03-one-shot-audit.md) |
| 배틀에서 이기는 조건은 `random > 내 실력` | 코드가 비교하는 건 **방어자 실력**. 승패를 정하는 줄을 그대로 뒤집는다 | [One Shot](notes/security/03-one-shot-audit.md) |
| 약한 난수 = 난수를 조작할 수 있다 | 값을 바꾸는 게 아니라 **미리 계산**한다 = 예측 | [One Shot](notes/security/03-one-shot-audit.md) |
| 내려올 함수가 없으면 돈이 영원히 묶인다 | 다른 길로 나올 수 있는지 끝까지 따라간다 (자기 자신에게 도전). 그다음 심각도 | [One Shot](notes/security/03-one-shot-audit.md) |
| 없는 번호의 mapping 값은 쓰레기값 | 기본값이다 (`0`, `false`) | [One Shot](notes/security/03-one-shot-audit.md) |
