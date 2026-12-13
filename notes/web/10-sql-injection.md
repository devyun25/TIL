# SQL Injection (드림핵 웹 해킹 기초, 2026-12-13)

> Command Injection과 같은 틀: **내 입력이 서버가 만든 명령어(여기선 SQL 쿼리) 안에 그대로 들어가 코드가 된다.**
> 플래그 값은 올리지 않는다.

## 기본 틀
| | Command Injection | SQL Injection |
|---|---|---|
| 입력이 닿는 곳 | 셸 명령어 | SQL 쿼리 |
| 따옴표 닫기 | `"` | `'` 또는 `"` (쿼리 틀에 따라) |
| 명령 이어 붙이기 | `;` | `,` `)` `UNION` `OR` 등 (들어간 **자리**에 따라) |
| 뒤 지우기 (주석) | `#` | `#` `-- ` (DB 종류에 따라) |

**제일 먼저 할 일:** 서버 쿼리 틀을 쓰고, **내 입력이 들어가는 자리**에 표시한다.

## 서브쿼리 INSERT 실습
서버 쿼리 틀:
```sql
INSERT INTO board (name, text) VALUES ('[title]', '[content]')
```
title 자리에 넣은 페이로드:
```
', (SELECT upw FROM user_table WHERE uid='admin'))#
```
완성된 쿼리:
```sql
INSERT INTO board (name, text) VALUES ('', (SELECT upw FROM user_table WHERE uid='admin'))#', '[content]')
```
| 조각 | 하는 일 |
|---|---|
| `'` | name 값 따옴표를 닫는다 → name = 빈 문자열 |
| `,` | 다음 **값 자리**(text)로 넘어간다 |
| `(SELECT ...)` | text 값 자리에 **서브쿼리**를 넣는다 → admin 비밀번호가 게시글 내용으로 저장 |
| `)` | VALUES 괄호를 닫는다 |
| `#` | 서버가 붙여 둔 나머지 `', '[content]')`를 주석으로 지운다 |

- **틀렸던 시도:** `' ) SELECT * FROM user_table('` → 서브쿼리를 **값 자리 밖**에 붙였다. INSERT의 VALUES 안에서는 값이 들어갈 자리에만 넣을 수 있다.

## 로그인 우회 원리 (simple_sqli류)
```sql
SELECT * FROM users WHERE userid="[입력]" AND userpassword="[입력]"
```
- userid에 `admin"--` 같은 입력 → 따옴표를 닫고 **비밀번호 조건을 주석으로 지움** → admin으로 로그인.
- 쿼리 틀의 따옴표가 `'`인지 `"`인지 먼저 확인.

## Union vs Blind
| | Union | Blind |
|---|---|---|
| 언제 | 쿼리 결과가 **화면에 보일 때** | 결과는 안 보이고 **참/거짓**(로그인 성공/실패 등)만 보일 때 |
| 방법 | `UNION SELECT`로 원하는 열을 결과에 붙임 | 한 글자씩 "첫 글자가 a냐?" 질문을 반복 |
| 주의 | 앞 SELECT와 **열 개수**가 같아야 함 | 요청이 많음 → 보통 스크립트(Python requests)로 자동화 |

## 방어
- 입력을 이어 붙이지 말고 **자리표시자(`?`, prepared statement)**로 값만 넘긴다. 그러면 입력은 끝까지 "값"이지 "코드"가 안 된다.
