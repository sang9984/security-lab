# http-server

`Flask`/`http.server` 없이 raw TCP 소켓 위에 HTTP/1.1을 직접 구현.

## 목표

- request line / 헤더 / 빈 줄 / body 파싱
- `Content-Length` vs `Transfer-Encoding: chunked`
- 정적 파일 서빙 + MIME 타입 매핑
- Keep-Alive 처리

## 단계

1. `GET /` 만 200으로 응답하는 최소 서버
2. 정적 파일 서빙
3. POST + body 처리
