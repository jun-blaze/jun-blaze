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
| 2026.12.21 | [축구·농구 경기 승률을 포아송 xG와 가우시안 모델로 계산하는 1인 개발 플랫폼 구축기 (Next.js + FastAPI + Cloud Run)](https://velog.io/@scorenix/scorenix-sports-ai-poisson-xg-architecture) | [@scorenix](https://velog.io/@scorenix) |
| 2026.12.21 | [말이 트이는 컴퓨터 사이언스 - 2. 운영체제 > 6~7) 메모리 관리 & 가상 메모리, 파일 시스템 & 디스크 관리](https://velog.io/@cramfull/%EB%A7%90%EC%9D%B4-%ED%8A%B8%EC%9D%B4%EB%8A%94-%EC%BB%B4%ED%93%A8%ED%84%B0-%EC%82%AC%EC%9D%B4%EC%96%B8%EC%8A%A4-2.-%EC%9A%B4%EC%98%81%EC%B2%B4%EC%A0%9C-67-%EB%A9%94%EB%AA%A8%EB%A6%AC-%EA%B4%80%EB%A6%AC-%EA%B0%80%EC%83%81-%EB%A9%94%EB%AA%A8%EB%A6%AC-%ED%8C%8C%EC%9D%BC-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EB%94%94%EC%8A%A4%ED%81%AC-%EA%B4%80%EB%A6%AC) | [@cramfull](https://velog.io/@cramfull) |
| 2026.12.21 | [전담 직원이 없는 소기업을 위해 공공데이터 OpenAPI 10종으로 4대 공공입찰 분석기를 만든 과정](https://velog.io/@scorenix/bidnix-public-bidding-g2b-s2b-guide) | [@scorenix](https://velog.io/@scorenix) |
| 2026.12.21 | [Mistral 5 Flash와 AA 지수 v5.1의 점수 및 비용 변화](https://velog.io/@folkbench_dev/mistral-5-flash-intelligence-index-v5-1-what-changed) | [@folkbench_dev](https://velog.io/@folkbench_dev) |
| 2026.12.21 | [중고거래 미배송·환불 지연 시 카톡 대화와 계좌이체 내역을 한 묶음 PDF로 정리하는 체크리스트](https://velog.io/@evidencevault/%EC%A4%91%EA%B3%A0%EA%B1%B0%EB%9E%98%EB%AF%B8%EB%B0%B0%EC%86%A1%ED%99%98%EB%B6%88%EC%A7%80%EC%97%B0%EC%8B%9C%EC%B9%B4%ED%86%A1%EB%8C%80%ED%99%94%EC%99%80-%EA%B3%84%EC%A2%8C%EC%9D%B4%EC%B2%B4-%EB%82%B4%EC%97%AD%EC%9D%84-%ED%95%9C-%EB%AC%B6%EC%9D%8C-PDF%EB%A1%9C-%EC%A0%95%EB%A6%AC%ED%95%98%EB%8A%94-%EC%B2%B4%ED%81%AC%EB%A6%AC%EC%8A%A4%ED%8A%B8) | [@evidencevault](https://velog.io/@evidencevault) |
| 2026.12.21 | [층간소음 분쟁 시 주간·야간 데시벨(dB) 소음일지와 문자·녹취 시간순 정리 실전 가이드](https://velog.io/@evidencevault/%EC%B8%B5%EA%B0%84%EC%86%8C%EC%9D%8C-%EB%B6%84%EC%9F%81-%EC%8B%9C-%EC%A3%BC%EA%B0%84%EC%95%BC%EA%B0%84-%EB%8D%B0%EC%8B%9C%EB%B2%A8dB-%EC%86%8C%EC%9D%8C%EC%9D%BC%EC%A7%80%EC%99%80-%EB%AC%B8%EC%9E%90%EB%85%B9%EC%B7%A8-%EC%8B%9C%EA%B0%84%EC%88%9C-%EC%A0%95%EB%A6%AC-%EC%8B%A4%EC%A0%84-%EA%B0%80%EC%9D%B4%EB%93%9C) | [@evidencevault](https://velog.io/@evidencevault) |
<!-- VELOG:END -->

<sub>6시간마다 [GitHub Actions](.github/workflows/velog-feed.yml)로 자동 갱신됩니다.
velog 전역 피드에는 한국어 개발 글 외에 중국어 스팸 계정 글이 섞여 들어오므로,
[수집 스크립트](scripts/velog-feed.mjs)에서 한글·한자 비율로 걸러냅니다.</sub>
