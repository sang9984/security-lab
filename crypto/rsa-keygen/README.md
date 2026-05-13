# rsa-keygen

RSA 키쌍 생성과 암복호화를 수식 그대로 구현.

## 목표

- 큰 소수 두 개 `p`, `q` 생성 (Miller-Rabin)
- `n = p*q`, `φ(n) = (p-1)(q-1)`, `e=65537`, `d = e⁻¹ mod φ(n)`
- 공개키 `(n, e)` / 개인키 `(n, d)` 로 RSA 암복호화
- 표준 라이브러리(`cryptography`)와 결과 비교

## 주의

- 패딩(OAEP/PSS) 없이 raw RSA는 절대 실사용 금지
- 학습 후에는 라이브러리로 옮겨갈 것
