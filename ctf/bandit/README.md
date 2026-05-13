# bandit

OverTheWire Bandit 풀이 자동화.

## 구성(권장)

- `solutions/levelXX.md` — 각 레벨 접근법
- `scripts/levelXX.py`   — 자동화 가능한 레벨의 스크립트
- `helpers/ssh.py`       — SSH 접속 공통 헬퍼 (`paramiko`)

## 원칙

- 비밀번호는 **로컬 환경변수 / 키체인**으로 관리, 코드에 박지 말 것
- Vault의 Bandit 노트와 [[양방향 링크]] 유지
