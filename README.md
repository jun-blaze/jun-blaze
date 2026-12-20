# 김준섭

백엔드와 인프라를 함께 다룹니다. 직접 만든 서비스를 [qwer4.org](https://qwer4.org)에 올려
운영하고, 배포와 모니터링까지 붙여 끝까지 굴러가게 만드는 쪽에 관심이 있습니다.

---

## 기술 스택

**Backend**

![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Ktor](https://img.shields.io/badge/Ktor-087CFA?style=flat-square&logo=ktor&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)

**Frontend**

![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Pinia](https://img.shields.io/badge/Pinia-FFD859?style=flat-square&logo=vuedotjs&logoColor=black)

**Data**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white)

**Infra / Ops**

![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

## 공개 포털 — [qwer4.org](https://qwer4.org)

직접 만든 서비스를 하나의 도메인 아래에 모아 운영합니다. 전부 지금 접속되는 주소입니다.

| 서비스 | 주소 | 스택 |
|---|---|---|
| **포털** | [qwer4.org](https://qwer4.org) | Vue 3, TypeScript, Tailwind, Vite |
| **블로그** | [blog.qwer4.org](https://blog.qwer4.org) | Quartz |
| **앨범** | [album.qwer4.org](https://album.qwer4.org) | Kotlin, Ktor, SQLite |
| **쇼핑·결제** | [shop.qwer4.org](https://shop.qwer4.org) | Java 21, Spring Boot 3.3, Spring Security, JPA, PostgreSQL |
| **공공주택 알리미** | [housing.qwer4.org](https://housing.qwer4.org) | Kotlin, Spring Boot, WebFlux, 코루틴 |
| **MKDP** | [mkdp.qwer4.org](https://mkdp.qwer4.org) | Kotlin, Spring Boot, Vue 3, PostgreSQL |

서비스마다 같은 순서를 따릅니다 — 컨테이너 생성 → nginx → Cloudflare Tunnel → 헬스체크
→ 관리 대시보드 등록 → 모니터링 편입. 외부에는 Cloudflare Tunnel로만 열고, 관리자 경로는
Cloudflare Access와 OAuth 뒤에 둡니다.

---

## 공개 저장소

### [side-market-data-platform](https://github.com/wnstjqaodls/side-market-data-platform) — MKDP

DART 공시·재무를 조회하고, 주식과 ETF로 포트폴리오 백테스트를 돌리는 서비스입니다.

2022년에 공동 개발자와 시작후 일시중단된 프로젝트를 다시 만든 것입니다. 당시 핵심 기능이었던
백테스트는 DART가 일별 주가를 제공하지 않아 구현 자체가 불가능한 설계였고, 중단한 이유였습니다. 남은 코드에서 의도를 역추적한 기록은
[V1 회고](https://github.com/wnstjqaodls/side-market-data-platform/blob/main/docs/V1-RETROSPECTIVE.md)에
정리했습니다.

`Kotlin 2.0` · `Spring Boot 3.3` · `Vue 3` · `PostgreSQL 16` · `Flyway` · 단일 jar + systemd + nginx

---

## velog 최신 개발 글

<!-- VELOG:START -->
| 날짜 | 글 | 글쓴이 |
|---|---|---|
| 2026.12.21 | [에이전트를 감옥으로 보냈습니ㄷr...](https://velog.io/@dongmin_0204/%ED%99%88%EC%84%9C%EB%B2%84-%EA%B5%AC%EC%B6%95%EA%B8%B0-2-vt-x-%EC%BC%9C%EA%B3%A0-%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8-%EA%B2%A9%EB%A6%AC-%EB%B0%A9%EC%8B%9D-%EA%B3%A0%EB%A5%B4%EA%B8%B0) | [@dongmin_0204](https://velog.io/@dongmin_0204) |
| 2026.12.21 | [1688 사입 대행 수수료·환율·세금계산서·입고 확인, 한눈에 비교 FAQ (2026-12-21 기준)](https://velog.io/@ddsell1688/1688-%EC%82%AC%EC%9E%85-%EB%8C%80%ED%96%89-%EC%88%98%EC%88%98%EB%A3%8C%ED%99%98%EC%9C%A8%EC%84%B8%EA%B8%88%EA%B3%84%EC%82%B0%EC%84%9C%EC%9E%85%EA%B3%A0-%ED%99%95%EC%9D%B8-%ED%95%9C%EB%88%88%EC%97%90-%EB%B9%84%EA%B5%90-FAQ-2026-12-21-%EA%B8%B0%EC%A4%80) | [@ddsell1688](https://velog.io/@ddsell1688) |
| 2026.12.21 | [홈페이지 사진 준비 목록 — 무엇을 몇 장, 어떤 크기로, 어떤 권리로](https://velog.io/@bigonedesign/homepage-photo-prep-list) | [@bigonedesign](https://velog.io/@bigonedesign) |
| 2026.12.21 | [글꼴·색·글자 크기 — 50대 손님도 한 번에 읽는 페이지의 다섯 규칙](https://velog.io/@bigonedesign/readable-font-color-five-rules) | [@bigonedesign](https://velog.io/@bigonedesign) |
| 2026.12.21 | [영업시간·휴무일 안내 — 손님이 헛걸음하지 않게 페이지에 적는 다섯 줄](https://velog.io/@bigonedesign/business-hours-notice-five-lines) | [@bigonedesign](https://velog.io/@bigonedesign) |
| 2026.12.21 | [할당량이 끊겨도 작업은 이어지게, 오래 쓰는 세션을 지키는 프롬프트와 도구](https://velog.io/@digitalvelog/%ED%95%A0%EB%8B%B9%EB%9F%89%EC%9D%B4-%EB%81%8A%EA%B2%A8%EB%8F%84-%EC%9E%91%EC%97%85%EC%9D%80-%EC%9D%B4%EC%96%B4%EC%A7%80%EA%B2%8C-%EC%98%A4%EB%9E%98-%EC%93%B0%EB%8A%94-%EC%84%B8%EC%85%98%EC%9D%84-%EC%A7%80%ED%82%A4%EB%8A%94-%ED%94%84%EB%A1%AC%ED%94%84%ED%8A%B8%EC%99%80-%EB%8F%84%EA%B5%AC) | [@digitalvelog](https://velog.io/@digitalvelog) |
<!-- VELOG:END -->

<sub>6시간마다 [GitHub Actions](.github/workflows/velog-feed.yml)로 자동 갱신됩니다.
velog 전역 피드에는 한국어 개발 글 외에 중국어 스팸 계정 글이 섞여 들어오므로,
[수집 스크립트](scripts/velog-feed.mjs)에서 한글·한자 비율로 걸러냅니다.</sub>
