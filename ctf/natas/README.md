# natas

OverTheWire Natas 풀이 자동화 (웹 취약점 중심).

## 구성(권장)

- `solutions/levelXX.md` — 풀이 노트 + 사용한 페이로드
- `scripts/levelXX.py`   — `requests`/`httpx` 기반 자동화

## 자주 쓰게 될 것

- `requests.Session()` 으로 쿠키 유지
- HTTP Basic Auth (`auth=(user, pw)`)
- 응답 본문 파싱: `BeautifulSoup`, 정규식
- 시간차 공격이 필요한 레벨에서는 `asyncio` 고려
