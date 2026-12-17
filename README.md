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
| 2026.12.18 | [부산의 수산물 도매상 직원이 거래처 Telegram 대화를 정리하는 방법: 사진 속 텍스트 검색, 키워드 알림 대신 저장 폴더와 음성 메시지 텍스트 변환을 ALinkgram으로](https://velog.io/@alinkgram/%EB%B6%80%EC%82%B0%EC%9D%98-%EC%88%98%EC%82%B0%EB%AC%BC-%EB%8F%84%EB%A7%A4%EC%83%81-%EC%A7%81%EC%9B%90%EC%9D%B4-%EA%B1%B0%EB%9E%98%EC%B2%98-Telegram-%EB%8C%80%ED%99%94%EB%A5%BC-%EC%A0%95%EB%A6%AC%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95-%EC%82%AC%EC%A7%84-%EC%86%8D-%ED%85%8D%EC%8A%A4%ED%8A%B8-%EA%B2%80%EC%83%89-%ED%82%A4%EC%9B%8C%EB%93%9C-%EC%95%8C%EB%A6%BC-%EB%8C%80%EC%8B%A0-%EC%A0%80%EC%9E%A5-%ED%8F%B4%EB%8D%94%EC%99%80-%EC%9D%8C%EC%84%B1-%EB%A9%94%EC%8B%9C%EC%A7%80-%ED%85%8D%EC%8A%A4%ED%8A%B8-%EB%B3%80%ED%99%98%EC%9D%84-ALinkgram%EC%9C%BC%EB%A1%9C) | [@alinkgram](https://velog.io/@alinkgram) |
| 2026.12.18 | [대구의 작은 안경원 주인이 자체 안드로이드 재고 앱을 아이패드에서 여는 방법: ALink Apps+ 1.2.6의 설치 방식, 공유 클립보드와 제한 사항](https://velog.io/@alinkgram/%EB%8C%80%EA%B5%AC%EC%9D%98-%EC%9E%91%EC%9D%80-%EC%95%88%EA%B2%BD%EC%9B%90-%EC%A3%BC%EC%9D%B8%EC%9D%B4-%EC%9E%90%EC%B2%B4-%EC%95%88%EB%93%9C%EB%A1%9C%EC%9D%B4%EB%93%9C-%EC%9E%AC%EA%B3%A0-%EC%95%B1%EC%9D%84-%EC%95%84%EC%9D%B4%ED%8C%A8%EB%93%9C%EC%97%90%EC%84%9C-%EC%97%AC%EB%8A%94-%EB%B0%A9%EB%B2%95-ALink-Apps-1.2.6%EC%9D%98-%EC%84%A4%EC%B9%98-%EB%B0%A9%EC%8B%9D-%EA%B3%B5%EC%9C%A0-%ED%81%B4%EB%A6%BD%EB%B3%B4%EB%93%9C%EC%99%80-%EC%A0%9C%ED%95%9C-%EC%82%AC%ED%95%AD) | [@alinkgram](https://velog.io/@alinkgram) |
| 2026.12.18 | [AI 검색 노출 확인 방법 5단계, 첫 주와 4주와 8주에 보는 변화](https://velog.io/@ideafactory/AI-%EA%B2%80%EC%83%89-%EB%85%B8%EC%B6%9C-%ED%99%95%EC%9D%B8-%EB%B0%A9%EB%B2%95-5%EB%8B%A8%EA%B3%84-%EC%B2%AB-%EC%A3%BC%EC%99%80-4%EC%A3%BC%EC%99%80-8%EC%A3%BC%EC%97%90-%EB%B3%B4%EB%8A%94-%EB%B3%80%ED%99%94) | [@ideafactory](https://velog.io/@ideafactory) |
| 2026.12.18 | [무료 진단과 유료 스튜디오, GEO 프로그램을 규모별로 나눠 쓰는 기준](https://velog.io/@ideafactory/%EB%AC%B4%EB%A3%8C-%EC%A7%84%EB%8B%A8%EA%B3%BC-%EC%9C%A0%EB%A3%8C-%EC%8A%A4%ED%8A%9C%EB%94%94%EC%98%A4-GEO-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8%EC%9D%84-%EA%B7%9C%EB%AA%A8%EB%B3%84%EB%A1%9C-%EB%82%98%EB%88%A0-%EC%93%B0%EB%8A%94-%EA%B8%B0%EC%A4%80) | [@ideafactory](https://velog.io/@ideafactory) |
| 2026.12.18 | [메플 - 11. Unity 3D 네트워크 프로그래밍 - NetworkObject, NetworkTransform, NetworkVariable](https://velog.io/@ewq44/%EB%A9%94%ED%94%8C-11.-Unity-3D-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D-NetworkObject-NetworkTransform-NetworkVariable) | [@ewq44](https://velog.io/@ewq44) |
| 2026.12.18 | [오늘비 채점 2: 비 안 온 날도 채점하는 이유](https://velog.io/@mhju/raintoday-brier-score) | [@mhju](https://velog.io/@mhju) |
<!-- VELOG:END -->

<sub>6시간마다 [GitHub Actions](.github/workflows/velog-feed.yml)로 자동 갱신됩니다.
velog 전역 피드에는 한국어 개발 글 외에 중국어 스팸 계정 글이 섞여 들어오므로,
[수집 스크립트](scripts/velog-feed.mjs)에서 한글·한자 비율로 걸러냅니다.</sub>
