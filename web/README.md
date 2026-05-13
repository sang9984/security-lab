# web/

웹 프로토콜과 대표 취약점을 **취약 버전 / 안전 버전** 두 가지로 만들어 비교.

## 하위 프로젝트

- `http-server/`        — `socket` 위에서 HTTP/1.1 직접 파싱
- `sql-injection-demo/` — 의도적으로 취약한 로그인 + 안전한 파라미터 바인딩 버전
- `xss-demo/`           — Reflected / Stored / DOM XSS 시나리오

## 운영 원칙

- 모든 서버는 `127.0.0.1`에만 바인딩 (외부 노출 금지)
- 데모는 Docker 컨테이너 안에서 실행 권장
