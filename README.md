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
| 2026.12.06 | [[텍스트 전처리] 단어 빈도·워드클라우드 — 걸러낸 토큰을 세고 그리기까지](https://velog.io/@tchoco313/%ED%85%8D%EC%8A%A4%ED%8A%B8-%EC%A0%84%EC%B2%98%EB%A6%AC-%EB%8B%A8%EC%96%B4-%EB%B9%88%EB%8F%84-%EC%9B%8C%EB%93%9C%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-%EA%B1%B8%EB%9F%AC%EB%82%B8-%ED%86%A0%ED%81%B0%EC%9D%84-%EC%84%B8%EA%B3%A0-%EA%B7%B8%EB%A6%AC%EA%B8%B0%EA%B9%8C%EC%A7%80) | [@tchoco313](https://velog.io/@tchoco313) |
| 2026.12.06 | [[CS] Arrays.binarySearch()는 왜 같은 값의 첫 위치를 보장하지 않을까?](https://velog.io/@mynolee/java-arrays-binary-search-lower-bound) | [@mynolee](https://velog.io/@mynolee) |
| 2026.12.06 | [RTSP와 RTP/RTCP 스트리밍 원리 — IP 카메라 영상이 뷰어·NVR로 전달되는 흐름](https://velog.io/@mogaeso/RTSP%EC%99%80-RTPRTCP-%EC%8A%A4%ED%8A%B8%EB%A6%AC%EB%B0%8D-%EC%9B%90%EB%A6%AC-IP-%EC%B9%B4%EB%A9%94%EB%9D%BC-%EC%98%81%EC%83%81%EC%9D%B4-%EB%B7%B0%EC%96%B4NVR%EB%A1%9C-%EC%A0%84%EB%8B%AC%EB%90%98%EB%8A%94-%ED%9D%90%EB%A6%84) | [@mogaeso](https://velog.io/@mogaeso) |
| 2026.12.06 | [글 32편이 한 문단이었던 이유는 에디터가 아니라 개행 키였습니다](https://velog.io/@returncare/%EA%B8%80-32%ED%8E%B8%EC%9D%B4-%ED%95%9C-%EB%AC%B8%EB%8B%A8%EC%9D%B4%EC%97%88%EB%8D%98-%EC%9D%B4%EC%9C%A0%EB%8A%94-%EC%97%90%EB%94%94%ED%84%B0%EA%B0%80-%EC%95%84%EB%8B%88%EB%9D%BC-%EA%B0%9C%ED%96%89-%ED%82%A4%EC%98%80%EC%8A%B5%EB%8B%88%EB%8B%A4) | [@returncare](https://velog.io/@returncare) |
| 2026.12.06 | [아마존, AI 장난감이 아이에게 "칼 찾는 법"·성적인 내용 알려준 사실 드러나자 판매 규정 강화](https://velog.io/@bbzjun/%EC%95%84%EB%A7%88%EC%A1%B4-ai-%EC%9E%A5%EB%82%9C%EA%B0%90%EC%9D%B4-%EC%95%84%EC%9D%B4%EC%97%90%EA%B2%8C-%EC%B9%BC-%EC%B0%BE%EB%8A%94-%EB%B2%95%EC%84%B1%EC%A0%81%EC%9D%B8-%EB%82%B4%EC%9A%A9-%EC%95%8C%EB%A0%A4%EC%A4%80-%EC%82%AC%EC%8B%A4-%EB%93%9C%EB%9F%AC%EB%82%98%EC%9E%90-%ED%8C%90%EB%A7%A4-%EA%B7%9C%EC%A0%95-%EA%B0%95%ED%99%94-2026-12-05) | [@bbzjun](https://velog.io/@bbzjun) |
| 2026.12.06 | [젠슨 황, 美상원 청문회서 "엔비디아 칩, 중국으로 밀반입된 것으로 보인다" 첫 인정](https://velog.io/@bbzjun/%EC%A0%A0%EC%8A%A8-%ED%99%A9-%E7%BE%8E%EC%83%81%EC%9B%90-%EC%B2%AD%EB%AC%B8%ED%9A%8C%EC%84%9C-%EC%97%94%EB%B9%84%EB%94%94%EC%95%84-%EC%B9%A9-%EC%A4%91%EA%B5%AD%EC%9C%BC%EB%A1%9C-%EB%B0%80%EB%B0%98%EC%9E%85%EB%90%9C-%EA%B2%83%EC%9C%BC%EB%A1%9C-%EB%B3%B4%EC%9D%B8%EB%8B%A4-%EC%B2%AB-%EC%9D%B8%EC%A0%95-2026-12-05) | [@bbzjun](https://velog.io/@bbzjun) |
<!-- VELOG:END -->

<sub>6시간마다 [GitHub Actions](.github/workflows/velog-feed.yml)로 자동 갱신됩니다.
velog 전역 피드에는 한국어 개발 글 외에 중국어 스팸 계정 글이 섞여 들어오므로,
[수집 스크립트](scripts/velog-feed.mjs)에서 한글·한자 비율로 걸러냅니다.</sub>
