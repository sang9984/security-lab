# tls-server

자체 서명 인증서로 동작하는 TLS 서버 구현.

## 목표

- `openssl` 로 자체 서명 인증서·키 생성
- `ssl.SSLContext` 로 TCP 소켓을 TLS 래핑
- 클라이언트 측 인증서 검증 vs 무시 동작 차이 확인
- 핸드셰이크 패킷을 Wireshark로 관찰

## 산출물(예정)

- `gen_cert.sh`  — 인증서 생성
- `tls_server.py` / `tls_client.py`
- mTLS 버전(상호 인증서 검증)
