# udp-server-client

UDP 송수신 구현. TCP와의 차이를 코드 레벨에서 비교.

## 목표

- `SOCK_DGRAM` 의 비연결 특성 (`accept`/`connect` 없음)
- `sendto()` / `recvfrom()` 인터페이스
- 패킷 손실·순서 뒤바뀜을 인위적으로 재현 (`tc` 또는 `pfctl`)

## 확인할 것

- TCP 대비 헤더가 작고 빠르지만 신뢰성이 없는 것을 직접 확인
