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
| 2026.12.21 | [[Cylab] Riddle Registry (picoCTF)](https://velog.io/@jellyzergling/Cylab-Riddle-Registry) | [@jellyzergling](https://velog.io/@jellyzergling) |
| 2026.12.21 | [[무료 Lite 체험] 100% 오프라인 OBS·OneComme 3in1 방송 오버레이 — 리액션 탱크·출석 스탬프·댓글 엔드롤 (16:9 & 세로 9:16 쇼츠 대응)](https://velog.io/@evidencevault/%EB%AC%B4%EB%A3%8C-Lite-%EC%B2%B4%ED%97%98-100-%EC%98%A4%ED%94%84%EB%9D%BC%EC%9D%B8-OBSOneComme-3in1-%EB%B0%A9%EC%86%A1-%EC%98%A4%EB%B2%84%EB%A0%88%EC%9D%B4-%EB%A6%AC%EC%95%A1%EC%85%98-%ED%83%B1%ED%81%AC%EC%B6%9C%EC%84%9D-%EC%8A%A4%ED%83%AC%ED%94%84%EB%8C%93%EA%B8%80-%EC%97%94%EB%93%9C%EB%A1%A4-169-%EC%84%B8%EB%A1%9C-916-%EC%87%BC%EC%B8%A0-%EB%8C%80%EC%9D%91) | [@evidencevault](https://velog.io/@evidencevault) |
| 2026.12.21 | [GPT-6.2 Sol 비용 비교 OpenCode, Codex, Pi](https://velog.io/@folkbench_dev/gpt-6-2-sol-codex-opencode-pi-cost) | [@folkbench_dev](https://velog.io/@folkbench_dev) |
| 2026.12.21 | [[Java] 코딩테스트 -  코드 처리하기](https://velog.io/@hyo_min/Java-%EC%BD%94%EB%94%A9%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BD%94%EB%93%9C-%EC%B2%98%EB%A6%AC%ED%95%98%EA%B8%B0) | [@hyo_min](https://velog.io/@hyo_min) |
| 2026.12.21 | [RAG 실습기 3편 2/2: 캐시 권한, 변경 기록, 데이터 보관 기간](https://velog.io/@reve777/RAG-%EC%8B%A4%EC%8A%B5%EA%B8%B0-3%ED%8E%B8-2-%EC%BA%90%EC%8B%9C-%EA%B6%8C%ED%95%9C-%EB%B3%80%EA%B2%BD-%EA%B8%B0%EB%A1%9D-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%B3%B4%EA%B4%80-%EA%B8%B0%EA%B0%84) | [@reve777](https://velog.io/@reve777) |
| 2026.12.21 | [RAG 실습기 3편 1/2: GPU 없는 사내 RAG 서비스, 2.6.3→2.7.3 운영 다듬기](https://velog.io/@reve777/RAG-%EC%8B%A4%EC%8A%B5%EA%B8%B0-3%ED%8E%B8-1-GPU-%EC%97%86%EB%8A%94-%EC%82%AC%EB%82%B4-RAG-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%9A%B4%EC%98%81-%EB%8B%A4%EB%93%AC%EA%B8%B0) | [@reve777](https://velog.io/@reve777) |
<!-- VELOG:END -->

<sub>6시간마다 [GitHub Actions](.github/workflows/velog-feed.yml)로 자동 갱신됩니다.
velog 전역 피드에는 한국어 개발 글 외에 중국어 스팸 계정 글이 섞여 들어오므로,
[수집 스크립트](scripts/velog-feed.mjs)에서 한글·한자 비율로 걸러냅니다.</sub>
