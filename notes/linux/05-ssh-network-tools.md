# SSH, 네트워크, 자주 쓰는 도구

## SSH 키 접속
```bash
ssh -i key user@host -p PORT
```

### 자주 나는 에러
| 에러 | 원인 | 해결 |
|---|---|---|
| `Load key "key": error in libcrypto` | 키 파일 손상 (BEGIN/END 줄 누락, 빈 줄, 줄바꿈 깨짐) | 다시 붙여넣기, 빈 줄 삭제 `sed -i '/^$/d' key` |
| `Permissions 0664 for 'key' are too open` | 남도 읽을 수 있는 개인키 | `chmod 600 key` |

- 키가 정상인지 확인: `ssh-keygen -y -f key` → 공개키가 출력되면 정상
- 개인키에서 공개키는 계산할 수 있지만, 반대는 불가능하다.
- **개인키는 절대 공개 저장소나 채팅에 붙여넣지 않는다.**

## 네트워크 기초
- **포트**: 한 컴퓨터 안에서 서비스를 구분하는 번호. 22 SSH, 80 HTTP, 443 HTTPS.
- `ping host`: 상대가 살아 있는지(ICMP) 확인. 막혀 있어도 서비스는 살아 있을 수 있다.
- `ss -tlnp`: 내 컴퓨터에서 열려 있는(LISTEN) TCP 포트와 프로세스.

## 방화벽 (ufw / iptables)
- 규칙은 **위에서부터 처음 맞는 것(first match)** 하나만 적용된다.
- 그래서 "전부 차단"을 "22번 허용"보다 위에 두면 22번도 막힌다. **순서가 곧 의미다.**

## 패키지 (APT)
```bash
sudo apt update    # 패키지 "목록"만 새로 받음 (설치 X)
sudo apt upgrade   # 목록 기준으로 실제 업그레이드
```

## Vim 탈출
| 키 | 동작 |
|---|---|
| `i` | 입력 모드 |
| `Esc` | 명령 모드로 |
| `:w` | 저장 |
| `:q` | 종료 |
| `:wq` | 저장 후 종료 |
| `:q!` | 저장 안 하고 강제 종료 |
