# xss-demo

Cross-Site Scripting 3종을 격리된 환경에서 재현.

## 시나리오

- **Reflected XSS** — `?q=<script>` 같은 입력이 그대로 응답에 박힘
- **Stored XSS**    — 댓글 같은 영구 저장소에 스크립트 저장
- **DOM XSS**       — 서버 응답은 멀쩡하지만 JS가 `innerHTML`로 위험 처리

## 비교 항목

- 출력 시 `html.escape()` 적용 여부
- `Content-Security-Policy` 헤더 유무
- `HttpOnly` / `SameSite` 쿠키 속성
