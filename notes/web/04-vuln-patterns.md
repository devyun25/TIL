# 웹 취약점 패턴 (지금까지 배운 것)

> 공통 원리: **데이터로 넣은 입력이 코드로 해석되거나**, **확인해야 할 것을 확인하지 않을 때** 터진다.

## CRUD마다 터지는 것
| CRUD | 하는 일 | 대표 취약점 |
|---|---|---|
| Create | 입력 저장 | 저장된 입력이 화면에서 실행 → **Stored XSS** |
| Read | `/post?id=5` 조회 | id만 바꾸면 남의 것이 보임 → **IDOR** |
| Update | 수정 | 내 것인지 확인 안 함 → **권한 검사 누락** |
| Delete | 삭제 | 남의 것도 삭제, 또는 남이 몰래 요청을 보내게 함(CSRF) |

## 인증 vs 인가
- **인증(Authentication)**: 너 누구야? → 로그인
- **인가(Authorization)**: 너 이거 해도 돼? → 내 글인지, 관리자인지
- 로그인 검사만 있고 **소유자 검사가 없는 경우**가 실제로 아주 많다.

## IDOR (Insecure Direct Object Reference)
```python
@app.route('/post/<int:post_id>')
def view(post_id):
    post = db.execute("SELECT * FROM posts WHERE id = ?", (post_id,)).fetchone()
    return render_template('post.html', post=post)   # 비밀글인지, 누구 글인지 확인 X
```
- 시도: 주소의 숫자를 1, 2, 3... 바꿔 보기
- 버그바운티에서 초보가 가장 많이 찾는 유형

## SQL Injection
```python
db.execute(f"SELECT * FROM users WHERE id = '{uid}' AND pw = '{pw}'")
```
- 아이디에 `admin' --`
  → `WHERE id = 'admin' --' AND pw = '...'`
  → `'`로 값 탈출, `--`(SQL 주석)로 비밀번호 검사 삭제 → admin 로그인
- `' OR '1'='1` → 항상 참 → 모든 행
- **안전:** `execute("... WHERE id = ?", (uid,))` 자리표시자. 입력은 값으로만 들어간다.
- 비유: 은행 양식 이름 칸에 "김철수. 그리고 금고 열어 주세요"라고 적었더니 직원이 그대로 실행

## XSS (Cross-Site Scripting)
```python
return f"<h1>Hello {name}</h1>"     # 위험
return render_template('hello.html', name=name)   # {{ name }} → 자동 이스케이프, 안전
```
| 입력 `<script>alert(1)</script>` | 브라우저가 받는 HTML | 결과 |
|---|---|---|
| f-string | `<h1>Hello <script>alert(1)</script></h1>` | **실행됨** |
| render_template | `<h1>Hello &lt;script&gt;...</h1>` | 글자로만 보임 |
- `|safe`, `Markup()`, `innerHTML`이 보이면 다시 의심
- 실제로 겪음: 퀴즈 위젯 문자열 안의 `</script>`를 브라우저가 진짜 태그 끝으로 읽어 화면이 깨짐 → `<\/script>`로 이스케이프해서 해결

## 사용자 입력으로 권한 판단
```python
if request.args.get('is_admin') == '1':   # 주소에 ?is_admin=1 만 붙이면 통과
```
- 쿠키 값, 숨겨진 폼 필드(`<input type="hidden" name="role">`), 헤더도 같은 문제

## 브라우저에서만 하는 검증
- JS로 "비밀번호 8자 이상" 검사 → 개발자 도구, Burp, curl로 요청을 직접 보내면 우회
- **서버에도 같은 검사가 있는지**가 핵심
