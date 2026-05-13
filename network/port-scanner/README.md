# port-scanner

직접 만드는 포트 스캐너. nmap의 기본 동작을 코드로 재현.

## 목표

- **TCP connect 스캔**: 표준 `socket.connect()` — 권한 불필요, 흔적 남음
- **SYN(half-open) 스캔**: raw socket으로 SYN만 보내고 RST — root 권한 필요
- 멀티스레드/`asyncio`로 대량 포트 병렬 스캔
- 응답 분류: `open` / `closed` / `filtered`

## 단계

1. 단일 포트 connect 스캔 (`scanner_basic.py`)
2. 포트 범위 + 스레드풀 (`scanner_threaded.py`)
3. SYN 스캔 (`scapy` 사용) — `scanner_syn.py`

## 주의

- 스캔 대상은 본인 머신 또는 `scanme.nmap.org`(공식 허용 호스트)
