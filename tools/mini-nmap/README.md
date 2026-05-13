# mini-nmap

nmap의 핵심 기능을 단계별로 구현.

## 기능 단계

1. **호스트 디스커버리** — ICMP ping / ARP / TCP ping
2. **포트 스캔** — connect / SYN / FIN / NULL / XMAS
3. **서비스 식별** — 배너 그래빙 (`HEAD / HTTP/1.0`, SSH 배너 등)
4. **OS 핑거프린트** — TCP/IP 스택 차이로 OS 추정 (간략 버전)

## 참고

- `network/port-scanner/` 의 코드 재활용
- 출력 포맷은 nmap의 normal/grepable 모드 흉내
