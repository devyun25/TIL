# TIL

Web3 스마트 컨트랙트 감사와 웹 해킹을 공부하며 정리하는 저장소.
**헷갈릴 때 바로 찾아보는 참고서**로 쓰는 게 목적이다.

## 어디부터 볼까
| 상황 | 볼 곳 |
|---|---|
| 시험, 실전 직전 빠르게 복습 | [헷갈렸던 것 모음](mistakes.md) |
| 컨트랙트 코드를 감사할 때 | [스마트 컨트랙트 감사 체크리스트](cheatsheets/smart-contract-audit.md) |
| 웹 버그바운티 할 때 | [웹 버그바운티 체크리스트](cheatsheets/web-bugbounty.md) |
| wei, 1e18, 1e8 계산이 헷갈릴 때 | [단위와 숫자](cheatsheets/units-and-numbers.md) |
| Remix 사용법이 기억 안 날 때 | [Remix + Sepolia](cheatsheets/remix-sepolia.md) |
| forge·cast 명령어가 기억 안 날 때 | [forge · cast · anvil](cheatsheets/foundry-cast.md) |
| Foundry 큰 흐름이 헷갈릴 때 | [흐름 지도](notes/foundry/00-flow-map.md) |
| 로컬 Ethernaut 다시 켤 때 | [Ethernaut 로컬 실행](notes/ethernaut/00-local-setup.md) |
| 개념을 자세히 다시 볼 때 | 아래 주제별 노트 |
| 그날 무엇을 했는지 볼 때 | 아래 날짜별 기록 |

## 주제별 노트
### 리눅스
- [파일, inode, 링크](notes/linux/01-files-links.md)
- [프로세스, 시그널, 환경 변수](notes/linux/02-process-signals.md)
- [권한, 사용자, 그룹](notes/linux/03-permissions-users.md)
- [파일 디스크립터, 리다이렉션, 파이프](notes/linux/04-fd-redirection-pipe.md)
- [SSH, 네트워크, 자주 쓰는 도구](notes/linux/05-ssh-network-tools.md)

### 블록체인
- [블록체인 기초 (해시, 합의, 51%, L2)](notes/blockchain/01-basics.md)
- [키, 서명, 트랜잭션](notes/blockchain/02-keys-signatures-tx.md)
- [가스와 수수료 (+ Sepolia EIP-8037/7708)](notes/blockchain/03-gas-fees.md)
- [지갑 보안과 서명 피싱](notes/blockchain/04-wallet-security.md)

### 솔리디티
- [기본 (타입, 가시성, view/pure, 게터, 배열/mapping)](notes/solidity/01-basics.md)
- [calldata, ABI, 함수 선택자](notes/solidity/02-calldata-abi.md)
- [다른 컨트랙트 부르기 (new, 인터페이스, 상속)](notes/solidity/03-calling-contracts.md)
- [payable, require, 상태 변경, 형변환](notes/solidity/04-payable-require-state.md)
- [Chainlink 오라클과 자릿수 계산](notes/solidity/05-oracle-decimals.md)
- [owner, onlyOwner, withdraw, 재진입, library (Fund Me 중반)](notes/solidity/06-owner-withdraw-reentrancy.md)
- [constant, immutable, custom error, receive/fallback (Fund Me 완료)](notes/solidity/07-constant-immutable-error-receive.md)

### Foundry
- [흐름 지도: Remix에서 Foundry 테스트까지](notes/foundry/00-flow-map.md)
- [Simple Storage: 빌드, keystore, forge create/script, cast call/send](notes/foundry/01-simple-storage.md)
- [Fund Me: 테스트, msg.sender 호출 사슬, 포크, prank/deal, remappings, Mock](notes/foundry/02-fundme-test-fork-mock.md)
- [Fund Me 마무리: HelperConfig, broadcast와 owner, withdraw 테스트, storage 슬롯](notes/foundry/03-helperconfig-withdraw-storage.md)
- [Lottery: 약한 난수, VRF 요청/콜백, event, 언제 vs 누가 막기, 테스트 기법 4개](notes/foundry/04-lottery-vrf.md)

### 감사 (Smart Contract Security)
- [첫 감사: PasswordStore (감사 4단계, storage 직접 읽기, PoC, 보고서)](notes/security/01-passwordstore-audit.md)
- [두 번째 감사: Puppy Raffle (질문 7개 정찰, PoC 4개, 심각도 주장)](notes/security/02-puppy-raffle-audit.md) · [최종 보고서](notes/security/puppy-raffle-findings.md)
- [세 번째 감사: One Shot (`_safeMint` 재진입, 빈손 도전, 난수 예측, PoC 4개)](notes/security/03-one-shot-audit.md) · [보고서 초안](notes/security/one-shot-findings.md) · [폰으로 보는 정찰 노트](notes/security/03-one-shot-pocket.md) · [메모장](notes/security/03-one-shot-memo.md)

### 디파이
- [AMM 첫걸음: 상자 하나로 이해하는 `x * y = k` (폰으로 보기)](notes/defi/01-amm-pocket.md)

### Ethernaut (공격 풀이 = 감사 리포트 연습)
- [로컬 실행 (Anvil + localhost:3000), 함정 해결](notes/ethernaut/00-local-setup.md)
- [Level 0: Hello Ethernaut (public 비밀번호)](notes/ethernaut/level-00-hello-ethernaut.md)
- [Level 1: Fallback (receive가 owner를 바꾼다)](notes/ethernaut/level-01-fallback.md)
- [Level 2: Fallout (constructor 이름 오타) — Foundry PoC](notes/ethernaut/level-02-fallout.md)
- [Level 3: Coin Flip (블록 값 난수) — Foundry PoC](notes/ethernaut/level-03-coin-flip.md)
- [Level 4: Telephone (tx.origin vs msg.sender) — Foundry PoC](notes/ethernaut/level-04-telephone.md)
- [Level 5: Token (0.6 언더플로)](notes/ethernaut/level-05-token.md)
- [Level 6: Delegation (delegatecall, storage 충돌)](notes/ethernaut/level-06-delegation.md)
- [Level 7: Force (selfdestruct 강제 입금, griefing)](notes/ethernaut/level-07-force.md)
- [Level 8: Vault (private storage 읽기)](notes/ethernaut/level-08-vault.md)
- [Level 9: King (송금 거부 DoS) — Foundry PoC](notes/ethernaut/level-09-king.md)
- [Level 10: Re-entrancy (CEI) — Foundry PoC](notes/ethernaut/level-10-reentrancy.md)
- [Level 11: Elevator (외부 대답을 두 번 믿음) — Foundry PoC](notes/ethernaut/level-11-elevator.md)
- [Level 12: Privacy (슬롯 계산, bytes 자르기)](notes/ethernaut/level-12-privacy.md)

### 웹
- [HTTP 기초](notes/web/01-http-basics.md)
- [Flask 코드를 공격자 눈으로 읽기](notes/web/02-flask-code-reading.md)
- [쿠키와 세션](notes/web/03-cookie-session.md)
- [웹 취약점 패턴 (IDOR, SQLi, XSS, 권한)](notes/web/04-vuln-patterns.md)
- [XSS와 CSRF: 핵심 요약, 헷갈리면 안 되는 것, 실전 체크리스트, 드림핵 4문제 풀이](notes/web/05-xss-csrf.md)
- [SSRF: 127.0.0.1은 "나 자신", 우회 표기, web-ssrf 풀이](notes/web/06-ssrf.md)
- [Access Control: 인증 vs 인가, 수평/수직, Dream NAS](notes/web/07-access-control.md)
- [Command Injection: 메타 문자, command-injection-1 풀이](notes/web/08-command-injection.md)
- [파일 취약점: Path Traversal, 업로드(웹 셸·XSS), Apache FilesMatch](notes/web/09-file-vulnerability.md)
- [SQL Injection: 쿼리 틀과 입력 자리, 서브쿼리 INSERT, Union vs Blind](notes/web/10-sql-injection.md)
- [NoSQL Injection: 타입 혼동, $regex Blind, Mango 풀이](notes/web/11-nosql-injection.md)
- [JWT: 구조, 서명, alg none, 인젝션별 막는 법 비교](notes/web/12-jwt.md)

## 날짜별 기록
- [2026-11-26](daily/2026-11/26.md): 리눅스 링크와 프로세스, 블록체인 기초, Sepolia 첫 송금(204,600 가스), SSH 키 워게임
- [2026-12-07](daily/2026-12/07.md): Fund Me 전반, 인터페이스 실험, Building a Web Service 완료
- [2026-12-08](daily/2026-12/08.md): 드림핵 XSS, CSRF 유닛과 워게임 4문제
- [2026-12-09](daily/2026-12/09.md): Fund Me 중반(owner, withdraw, 재진입, library), 드림핵 SSRF와 web-ssrf
- [2026-12-10](daily/2026-12/10.md): 드림핵 Access Control·Command Injection·파일 취약점, Fund Me 완료와 처음부터 직접 짜기, Foundry 설치, 로컬 Ethernaut 0·1단계
- [2026-12-11](daily/2026-12/11.md): Foundry Simple Storage (빌드, keystore, 배포, cast call/send)
- [2026-12-13](daily/2026-12/13.md): 드림핵 SQL Injection, Foundry Fund Me 테스트·포크·remappings·Mock, Solidity 기초 직접 쓰기
- [2026-12-15](daily/2026-12/15.md): 재시험(인젝션 3종의 '왜'), Foundry Fund Me 마무리(HelperConfig, storage), Lottery 압축 → Foundry Fundamentals 완강
- [2026-12-16](daily/2026-12/16.md): Security 시작, 첫 감사 PasswordStore(보고서), Ethernaut 2·3·4 Foundry PoC, 새벽 게임 화면 Level 2~8 클리어
- [2026-12-20](daily/2026-12/20.md): Puppy Raffle 감사 전체 (정찰 → PoC 4개 → 보고서 High 4·Medium 2)
- [2026-12-21](daily/2026-12/21.md): Ethernaut 9 King PoC, 재시험 SQLi·파일 업로드 졸업
- [2026-12-22](daily/2026-12/22.md): NoSQL Injection, JWT → 드림핵 웹 해킹 기초 완료, XSS 졸업
- [2026-12-23](daily/2026-12/23.md): Ethernaut 10~12, One Shot 감사 시작
- [2026-12-24](daily/2026-12/24.md): One Shot 버그 4개, PoC 3개
- [2026-12-26](daily/2026-12/26.md): One Shot 정찰 완료와 채점, 보고서 H-1~H-3
- [2026-12-27](daily/2026-12/27.md): One Shot 난수 예측 PoC, H-4

## 진행 상황
| 분야 | 완료 | 진행 중 |
|---|---|---|
| 드림핵 | Linux 101, Linux 201, Building a Web Service, **웹 해킹 기초 과정** | 다음: Deep Dive |
| Web3 | Blockchain Basics, Simple Storage, Storage Factory, Fund Me (Solidity 기초 과정 완료), Foundry Fundamentals (Simple Storage, Fund Me, Lottery 압축) | Smart Contract Security (PasswordStore·Puppy Raffle 완료, One Shot 보고서 초안) |

## 규칙
- 워게임은 **풀이와 페이로드까지** 정리한다. 단, **플래그 값(`DH{...}`)은 올리지 않는다.**
- Ethernaut는 **내가 푼 것만, 내 말로**, 리포트 형식(목표 / 취약점 / 공격 순서 / PoC / 감사 체크 / 리포트 한 줄)으로 정리한다.
- 개인키, 시드 문구, API 키는 절대 올리지 않는다.
- 새로 헷갈린 건 [mistakes.md](mistakes.md)에, 새 감사 포인트는 체크리스트에 바로 추가한다.

## 폴더 구조
```
README.md          ← 지금 이 파일 (목차)
mistakes.md        ← 헷갈렸던 것 모음
cheatsheets/       ← 실전용 체크리스트, 빠른 참고
notes/             ← 주제별 개념 정리
  linux/ blockchain/ solidity/ foundry/ security/ defi/ web/ ethernaut/
daily/             ← 날짜별 TIL
  2026-11/ 2026-12/
```
