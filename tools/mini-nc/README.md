# mini-nc

netcat(`nc`) 클론. "스위스 아미 나이프"의 핵심 기능 재현.

## 기능

- `mininc <host> <port>`           — TCP 클라이언트 (stdin ↔ socket)
- `mininc -l -p <port>`            — TCP 리스너
- `mininc -u ...`                  — UDP 모드
- `mininc -e /bin/sh ...`          — (학습용) 명령 실행 — 위험성 인지
- 포트 포워딩 (간이 프록시)

## 주의

> [!danger]
> `-e` 옵션은 사실상 백도어. 본인 머신에서만 동작 검증.
