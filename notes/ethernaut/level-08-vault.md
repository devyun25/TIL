# Ethernaut Level 8: Vault

> 한 줄 요약: **PasswordStore H-2와 같은 버그. `private`도 storage에서 누구나 읽는다.**

## 코드 (핵심)
```solidity
bool public locked;          // slot 0
bytes32 private password;    // slot 1
function unlock(bytes32 _password) public {
    if (password == _password) locked = false;
}
```

## 생각 순서
1. 선언 순서 → `locked` slot 0, `password` **slot 1**.
   - `bool`은 1바이트라 원래 다음 변수와 한 칸에 담길 수 있지만(packing), `bytes32`는 혼자 한 칸을 꽉 채워서 따로.
2. 매개변수가 `bytes32` → 꺼낸 값을 **변환 없이 그대로**. (PasswordStore는 `string`이라 읽으려고 변환했던 것)

## 풀이
```bash
cast storage <인스턴스> 1 --rpc-url http://127.0.0.1:8545
```
```js
await contract.unlock("0x...")      // 위 값 그대로
await contract.locked()             // false → Submit
```

## 감사 체크
- 비밀을 storage에 두지 않나 (calldata에도 남는다) → [PasswordStore](../security/01-passwordstore-audit.md)
