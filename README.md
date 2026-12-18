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
| 2026.12.18 | [[ROS 2 DevOps 1편] 왜 Git과 GitHub부터 배울까? 협업과 버전 관리](https://velog.io/@aiexcelh/ROS-2-DevOps-1%ED%8E%B8-%EC%99%9C-Git%EA%B3%BC-GitHub%EB%B6%80%ED%84%B0-%EB%B0%B0%EC%9A%B8%EA%B9%8C-%ED%98%91%EC%97%85%EA%B3%BC-%EB%B2%84%EC%A0%84-%EA%B4%80%EB%A6%AC) | [@aiexcelh](https://velog.io/@aiexcelh) |
| 2026.12.18 | [Học tiếng Hàn cấp tốc tại TpHCM](https://velog.io/@hthctttphcm1/2) | [@hthctttphcm1](https://velog.io/@hthctttphcm1) |
| 2026.12.18 | [로그인도 서버 전송도 없는 EN/KR 인보이스 생성기 & 단가 계산기를 정적 HTML만으로 만든 이유](https://velog.io/@runthisplace/%EB%A1%9C%EA%B7%B8%EC%9D%B8%EB%8F%84-%EC%84%9C%EB%B2%84-%EC%A0%84%EC%86%A1%EB%8F%84-%EC%97%86%EB%8A%94-ENKR-%EC%9D%B8%EB%B3%B4%EC%9D%B4%EC%8A%A4-%EC%83%9D%EC%84%B1%EA%B8%B0-%EB%8B%A8%EA%B0%80-%EA%B3%84%EC%82%B0%EA%B8%B0%EB%A5%BC-%EC%A0%95%EC%A0%81-HTML%EB%A7%8C%EC%9C%BC%EB%A1%9C-%EB%A7%8C%EB%93%A0-%EC%9D%B4%EC%9C%A0) | [@runthisplace](https://velog.io/@runthisplace) |
| 2026.12.18 | [세로 MP4가 어떤 곳에서는 가로로 보일 때 — FFprobe로 회전 정보 확인하기](https://velog.io/@musevideoai/ffprobe-vertical-mp4-rotation) | [@musevideoai](https://velog.io/@musevideoai) |
| 2026.12.18 | [두부모래는 왜 콩비지에 전분과 구아검을 섞을까, 7L 여섯 개 42L는 몇 달 쓸까](https://velog.io/@bogadfactory/%EB%91%90%EB%B6%80%EB%AA%A8%EB%9E%98%EB%8A%94-%EC%99%9C-%EC%BD%A9%EB%B9%84%EC%A7%80%EC%97%90-%EC%A0%84%EB%B6%84%EA%B3%BC-%EA%B5%AC%EC%95%84%EA%B2%80%EC%9D%84-%EC%84%9E%EC%9D%84%EA%B9%8C-7L-%EC%97%AC%EC%84%AF-%EA%B0%9C-42L%EB%8A%94-%EB%AA%87-%EB%8B%AC-%EC%93%B8%EA%B9%8C) | [@bogadfactory](https://velog.io/@bogadfactory) |
| 2026.12.18 | [빅데이터분석기사 13회 합격 후기 (필기·실기 공부법 및 2, 3유형 코드 정리)](https://velog.io/@jivvoow/%EB%B9%85%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B6%84%EC%84%9D%EA%B8%B0%EC%82%AC-13%ED%9A%8C-%ED%95%A9%EA%B2%A9-%ED%9B%84%EA%B8%B0-%ED%95%84%EA%B8%B0%EC%8B%A4%EA%B8%B0-%EA%B3%B5%EB%B6%80%EB%B2%95-%EB%B0%8F-2-3%EC%9C%A0%ED%98%95-%EC%BD%94%EB%93%9C-%EC%A0%95%EB%A6%AC) | [@jivvoow](https://velog.io/@jivvoow) |
<!-- VELOG:END -->

<sub>6시간마다 [GitHub Actions](.github/workflows/velog-feed.yml)로 자동 갱신됩니다.
velog 전역 피드에는 한국어 개발 글 외에 중국어 스팸 계정 글이 섞여 들어오므로,
[수집 스크립트](scripts/velog-feed.mjs)에서 한글·한자 비율로 걸러냅니다.</sub>
