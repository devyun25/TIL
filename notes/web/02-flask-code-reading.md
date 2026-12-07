# Flask 코드를 공격자 눈으로 읽기

> 한 줄 요약: 엔드포인트마다 주소, 검사, DB, 응답 네 줄만 본다. "있는 검사"보다 "빠진 검사"를 찾는다.

## 네 줄만 보기
| 볼 것 | 생김새 | 질문 |
|---|---|---|
| ① 주소 | `@app.route('/post/<int:id>', methods=['POST'])` | 무슨 기능? 무슨 입력? |
| ② 검사 | `if`, `session`, `login_required`, `abort(403)` | 무엇을 확인? **무엇을 확인 안 함?** |
| ③ DB/처리 | `execute(...)`, `SELECT/UPDATE/DELETE` | 입력이 쿼리에 그대로 붙나? |
| ④ 응답 | `return`, `render_template` | 입력이 화면에 그대로 찍히나? |

**건너뛸 것:** HTML 모양, CSS, import, DB 연결 설정, 에러 메시지 꾸미기

## 한 줄 메모 형식
> **경로 / 역할 / 확인하는 것 / 확인 안 하는 것 → 넣어 볼 값**

예:
```python
@app.route('/post/<int:post_id>/delete', methods=['POST'])
def delete_post(post_id):
    if 'user' not in session:
        return redirect('/login')
    db.execute("DELETE FROM posts WHERE id = ?", (post_id,))
    return redirect('/')
```
> **/post/<id>/delete** / 글 삭제 / 로그인 O / **글 주인인지 X** → 다른 post_id로 요청. (쿼리는 `?`라 SQLi는 안전)

## Flask에서 입력이 들어오는 곳
| 코드 | 어디서 | 조작 가능? |
|---|---|---|
| `request.args.get('x')` | URL 쿼리 스트링 (GET) | O |
| `request.form['x']` | 요청 바디 (POST 폼) | O |
| `request.cookies.get('x')` | 쿠키 | O |
| `request.headers.get('x')` | 헤더 | O |
| `<int:id>` 같은 경로 변수 | URL 경로 | O |
| `session['x']` | 서명된 쿠키 (Flask 기본) | 서명 때문에 직접 수정은 X |
- 사용자가 보내는 건 **전부** 조작 가능하다고 본다.
- `request.args.get('name', 'guest')`: 값이 없으면 두 번째 칸(기본값). `get('name')`만 쓰면 없을 때 `None`.

## 응답
- `render_template('a.html', name=name)` + 템플릿의 `{{ name }}` → **자동 이스케이프** (`<` → `&lt;`)
- `return f"<h1>{name}</h1>"` → 이스케이프 없음 → **XSS**
- 템플릿에서 `{{ name|safe }}` → 이스케이프 끔 → 다시 의심
