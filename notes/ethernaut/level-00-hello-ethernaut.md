# Ethernaut Level 0: Hello Ethernaut

> 한 줄 요약: 콘솔로 컨트랙트와 대화하는 연습. 그리고 **비밀번호를 public으로 저장하면 누구나 읽는다.**

## 목표
`authenticate()`에 올바른 비밀번호를 넣어 `cleared = true` 만들기.

## 풀이 (콘솔)
```js
await contract.info()           // "You will find what you need in info1()."
await contract.info1()          // "Try info2(), but with "hello" as a parameter."
await contract.info2("hello")   // "The property infoNum holds the number of the next info method to call."
await contract.infoNum()        // 42
await contract.info42()         // "theMethodName is the name of the next method."
await contract.theMethodName()  // "The method name is method7123949."
await contract.method7123949()  // "If you know the password, submit it to authenticate()."
await contract.password()       // 'ethernaut0'
await contract.authenticate('ethernaut0')   // 트랜잭션 → 메타마스크 승인
```
→ Submit instance

## 배운 것
- 함수 호출은 항상 `await`. 안 붙이면 `Promise`만 보인다.
- 문자열 인자는 **따옴표**. `authenticate(ethernaut0)` → `ReferenceError: ethernaut0 is not defined` (변수 이름으로 읽음)
- view/pure 함수는 메타마스크 창이 안 뜸(공짜). 상태를 바꾸는 `authenticate`만 트랜잭션.
- 막히면 `contract` 객체의 **ABI(메뉴판)**를 펼쳐서 함수 목록을 본다.

## 감사 관점
- `string public password;` → 자동 게터로 누구나 읽음.
- **`private`로 바꿔도 소용없다.** storage는 블록체인에 공개라 직접 읽을 수 있다 (나중에 Vault 레벨).
- 체크: 비밀값(비밀번호, 정답, 시드)을 컨트랙트에 저장하지 않았나?

| 리포트 한 줄 |
|---|
| [High] 인증 비밀번호가 public 상태 변수로 저장되어 누구나 `password()`로 읽고 인증을 통과할 수 있다 |
