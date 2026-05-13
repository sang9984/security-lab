# packet-sniffer

NIC를 promiscuous 모드로 두고 지나가는 패킷을 캡처/파싱.

## 구현 단계

1. `scapy.sniff()` 로 캡처 → 헤더 출력
2. raw socket(`AF_PACKET` on Linux, BPF on macOS)으로 직접 구현
3. Ethernet → IP → TCP/UDP 헤더 수동 언패킹 (`struct`)
4. 특정 필터(예: HTTP 트래픽만) 적용

## 권한

- raw socket은 root/`sudo` 필요
- 캡처 대상은 본인 네트워크 한정
