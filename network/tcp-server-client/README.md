# tcp-server-client

가장 기본적인 TCP 에코 서버/클라이언트 구현.

## 목표

- `socket()` → `bind()` → `listen()` → `accept()` 흐름을 코드로 체득
- 클라이언트의 `connect()` → `send()` / `recv()` 사이클
- 동시 접속 처리: `select`, `threading`, `asyncio` 세 방식 비교

## 파일(예정)

- `server.py` — 단일 클라이언트 처리
- `server_threaded.py` — 다중 클라이언트
- `client.py`
- `requirements.txt`

## 확인할 것

- `tcpdump -i lo0 port 9999` 로 3-way handshake 패킷 직접 확인
