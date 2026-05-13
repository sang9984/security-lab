# security-lab

보안/해킹 개념을 **직접 코드로 구현**하며 익히는 실습 저장소.
같은 Vault(`HACKING/`) 안의 이론·매뉴얼 노트와 짝을 이루며,
이쪽은 **동작하는 코드** 위주로 채운다.

---

## 디렉토리 구성

| 폴더 | 주제 | 다루는 것 |
|---|---|---|
| `network/` | 네트워크 기초 | TCP/UDP 서버·클라이언트, 포트 스캐너, TLS |
| `crypto/`  | 암호학        | 인코딩(Base64), 고전 암호(ROT13), 현대 암호(RSA) |
| `web/`     | 웹 보안       | HTTP 서버, SQLi/XSS 데모 환경 |
| `tools/`   | 도구 클론     | nmap·nc 미니 구현, 패킷 스니퍼 |
| `ctf/`     | CTF 풀이      | OverTheWire Bandit/Natas 등 자동화 스크립트 |

각 하위 폴더의 `README.md`에 **구현할 것 / 학습 목표 / 참고 자료**가 정리되어 있다.

---

## 컨벤션

- **기본 언어**: Python 3.11+
- **가상환경**: 프로젝트별 `venv/` (Git ignore)
- **의존성**: 각 프로젝트 폴더에 `requirements.txt`
- **테스트 환경**: 항상 **localhost / 격리된 VM / 본인 자산**에서만
- **파일명**: kebab-case (예: `port-scanner`)
- **커밋 단위**: 한 프로젝트가 동작하기 시작한 시점부터 의미 있는 단위로

---

## 윤리

> [!danger]
> 이 저장소의 모든 코드는 **본인 시스템·CTF·인가된 모의해킹**에서만 사용한다.
> 무허가 시스템 대상 사용은 정보통신망법 등 관련 법령 위반.

---

## 관련

- 같은 Vault 내 이론 노트: `../` (예: `../Kali/`, `../Network/` 등)
- Obsidian에서 `[[security-lab/<project>/README]]` 형태로 양방향 링크 가능
- Kali 실습 환경: 별도 VM
