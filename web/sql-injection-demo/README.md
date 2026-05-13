# sql-injection-demo

SQL Injection 취약 코드와 안전 코드를 나란히 두고 차이를 본다.

## 구성

- `vulnerable/app.py` — 문자열 결합 쿼리 (`f"SELECT ... WHERE name='{user}'"`)
- `safe/app.py`       — `?` 파라미터 바인딩
- `payloads.md`       — `' OR '1'='1`, `UNION SELECT`, blind SQLi 등

## DB

- SQLite 파일 (`users.db`)을 초기화 스크립트로 생성

## 주의

- localhost 전용. 외부 노출하지 말 것.
