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
| 2026.11.30 | [완구 매장의 조립 체험 키트 제안, 스타트디비로 부품과 설명 자료를 연결하세요](https://velog.io/@codeline788/%EC%99%84%EA%B5%AC-%EB%A7%A4%EC%9E%A5%EC%9D%98-%EC%A1%B0%EB%A6%BD-%EC%B2%B4%ED%97%98-%ED%82%A4%ED%8A%B8-%EC%A0%9C%EC%95%88-%EC%8A%A4%ED%83%80%ED%8A%B8%EB%94%94%EB%B9%84%EB%A1%9C-%EB%B6%80%ED%92%88%EA%B3%BC-%EC%84%A4%EB%AA%85-%EC%9E%90%EB%A3%8C%EB%A5%BC-%EC%97%B0%EA%B2%B0%ED%95%98%EC%84%B8%EC%9A%94) | [@codeline788](https://velog.io/@codeline788) |
| 2026.11.30 | [[M] 46. Permutations](https://velog.io/@yepi/M-46.-Permutations) | [@yepi](https://velog.io/@yepi) |
| 2026.11.30 | [바이브코딩(Cursor·Bolt·Lovable)으로 만든 서비스, 월 2만 원대 표준 AWS 아키텍처로 배포하고 요금 폭탄 막는 법](https://velog.io/@doycho/vibecoding-aws-mvp-architecture-guide) | [@doycho](https://velog.io/@doycho) |
| 2026.11.30 | [관측성(Observability) 3축과 OpenTelemetry — Prometheus pull 모델·PromQL 함정부터 Spring Boot Micrometer 계측, W3C traceparent 전파, SLI/SLO 알림 설계까지](https://velog.io/@ori_gui/%EA%B4%80%EC%B8%A1%EC%84%B1Observability-3%EC%B6%95%EA%B3%BC-OpenTelemetry-Prometheus-pull-%EB%AA%A8%EB%8D%B8PromQL-%ED%95%A8%EC%A0%95%EB%B6%80%ED%84%B0-Spring-Boot-Micrometer-%EA%B3%84%EC%B8%A1-W3C-traceparent-%EC%A0%84%ED%8C%8C-SLISLO-%EC%95%8C%EB%A6%BC-%EC%84%A4%EA%B3%84%EA%B9%8C%EC%A7%80) | [@ori_gui](https://velog.io/@ori_gui) |
| 2026.11.30 | [[JAVA] 열거형(enum)과 제네릭(Generic)](https://velog.io/@seojung_/JAVA-%EC%97%B4%EA%B1%B0%ED%98%95enum%EA%B3%BC-%EC%A0%9C%EB%84%A4%EB%A6%ADGeneric) | [@seojung_](https://velog.io/@seojung_) |
| 2026.11.30 | [[JAVA]ArrayList](https://velog.io/@seojung_/JAVAArrayList) | [@seojung_](https://velog.io/@seojung_) |
<!-- VELOG:END -->

<sub>6시간마다 [GitHub Actions](.github/workflows/velog-feed.yml)로 자동 갱신됩니다.
velog 전역 피드에는 한국어 개발 글 외에 중국어 스팸 계정 글이 섞여 들어오므로,
[수집 스크립트](scripts/velog-feed.mjs)에서 한글·한자 비율로 걸러냅니다.</sub>
