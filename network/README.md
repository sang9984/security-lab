# network/

네트워크 프로토콜과 소켓 프로그래밍을 직접 구현하며 익히는 영역.

## 하위 프로젝트

- `tcp-server-client/` — TCP 에코 서버/클라이언트 (`socket`, 3-way handshake 관찰)
- `udp-server-client/` — UDP 송수신 (비연결성, 손실 가능성 체감)
- `port-scanner/`     — 멀티스레드 포트 스캐너 (TCP connect / SYN 스캔)
- `tls-server/`       — `ssl` 모듈로 자체 서명 인증서 기반 TLS 서버

## 공통 주의

- 스캔/연결 대상은 **자신의 머신(127.0.0.1)** 혹은 **본인 소유 VM**으로 한정
- 외부 호스트 스캔은 사전 동의 없으면 금지
