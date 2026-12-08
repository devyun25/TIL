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
