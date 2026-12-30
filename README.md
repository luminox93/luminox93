<h1 align="center">최동현</h1>

<p align="center">
  <strong>현장을 잘 이해하는 개발자</strong><br>
  물류 로봇 정비 현장의 불편을 내부 도구로 바꾸고,<br>
  AI 에이전트를 승인 · 로그 · 평가까지 갖춘 운영 구조로 넣습니다.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
</p>

---

## 현장에서 만든 것

| **671대** | **10분+ → 2분** | **5fps → 24fps** | **7일** |
| :---: | :---: | :---: | :---: |
| 정비 현장의 물류 로봇 | Excel 3종 정비기록 작성·보고 시간 | 휴대전화 웹앱 자세 채점 성능 | 처음 다루는 NTAG424 검증 로직 개발 |

- **정비존 내부 도구** — 로봇 고장·수리·사건사고 기록과 부품 행방·부족·누락 계산을 한곳으로 모으고, 형태가 다른 Excel 세 개 작성을 자동화했습니다. 오기입·기입누락은 100건당 5~10건에서 1~3건으로 줄었습니다.
- **INC4 통합 운영 콘솔** — 분산된 Excel 운영 기록을 자산 · 이슈 · 티켓 · 정비 · 부품 수요와 재고 흐름으로 통합했습니다.
- **walkd 자세 채점 서비스** — 회사 유일한 개발자로 MediaPipe를 독학해 한 달 만에 MVP를 만들고, 동작을 구별하는 포인트만 추적하는 코사인 유사도 채점을 설계해 웹앱 성능을 끌어올렸습니다.
- **NTAG424 적합 사용자 검증** — 공식 문서를 보며 독학해 콘텐츠 도용과 계정 어뷰징을 막는 인증 로직을 개발했습니다.

## 공개 프로젝트

### [maintenance-audit-mcp](https://github.com/luminox93/maintenance-audit-mcp)
가짜 데이터로 도는 정비 기록 감사 예제. SQLite 질의, 읽기 전용 MCP 도구 6개, 판정 · 독립 검사 파이프라인으로 에이전트가 기록을 어떻게 검증해야 하는지 보여줍니다.

### [ALTER](https://github.com/luminox93/ALTER)
Advisor · Librarian · Tutor · Editor · Roommate 다섯 역할로 분리한 mastery 기반 독학 하네스. 시간이나 분량이 아니라 학습자 산출물과 증거가 생길 때만 Stage를 넘깁니다.

### [ntag424_python](https://github.com/luminox93/ntag424_python) · [NTAG_writer](https://github.com/luminox93/NTAG_writer)
NTAG 424 DNA 도구 모음. Python에서는 `pyscard`와 `pycryptodome`으로 AES-CMAC, IV Rotation, APDU 통신을 구현했습니다.

## 지금 파는 것

- **에이전트 하네스** — 여러 AI를 불러 쓰는 것에서 멈추지 않고, 승인 · 로그 · 평가 · 작업 성공률까지 재는 운영 구조
- **현장 업무의 시스템화** — 기록 · 보고 · 대조처럼 사람이 반복하던 일을 데이터와 검증이 있는 도구로 바꾸기
- **빠르게 배우고 증거로 남기기** — 처음 다루는 기술도 공식 문서와 실제 산출물로 확인하며 투입되기

## 기술

`Python` `FastAPI` `SQLite` · `TypeScript` `React` · `Oracle VM` `Cloudflare Tunnel` `systemd`

## 연락

[memoji1236@gmail.com](mailto:memoji1236@gmail.com)
