<div align="center">

# 안녕하세요, 백엔드 개발자 이용욱입니다 👋

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=6C63FF&center=true&vCenter=true&width=600&lines=Backend+Developer+%E2%98%95;Java+%7C+Spring+Boot+%7C+Redis+%7C+PostgreSQL;%EB%AC%B8%EC%A0%9C%EB%A5%BC+%EB%81%9D%EA%B9%8C%EC%A7%80+%EB%94%B0%EB%9D%BC%EA%B0%80%EB%8A%94+%EA%B0%9C%EB%B0%9C%EC%9E%90" alt="Typing SVG" />

</div>

<br/>

## 🙋‍♂️ About Me

**컴퓨터공학부** 3학년, Java · Spring 기반 백엔드 개발자를 목표로 하고 있습니다.

- ⚡ 부하테스트로 병목을 찾고, **수치로 개선을 증명**하는 것을 좋아합니다
- 💳 실결제(Toss Payments) 연동부터 경매 마감 → 정산 → 결제까지 **운영 서버에서 끝까지 검증**해 봤습니다
- 👥 Techeer 12기 팀 프로젝트 **팀장**, ArtBid **백엔드 리드**
- ✍️ 개발하며 배운 내용을 [Velog](https://velog.io/@[VELOG_ID])에 기록합니다

<br/>

## 🛠 Tech Stack

**Backend**

![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring%20Data%20JPA-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)

**Database · Messaging**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![OpenSearch](https://img.shields.io/badge/OpenSearch-005EB8?style=for-the-badge&logo=opensearch&logoColor=white)
![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=for-the-badge&logo=clickhouse&logoColor=black)

**Infra · Monitoring**

![AWS EC2](https://img.shields.io/badge/AWS%20EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=for-the-badge&logo=opentelemetry&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

**Frontend · Mobile (협업 가능)**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)

<br/>

## 📌 Projects

### 🎨 ArtBid — 실시간 미술품 경매 플랫폼
> 백엔드 리드 · 경매 코어(입찰 / 마감 / 정산 / 결제) 담당 · [Repository](https://github.com/2026-F/Artbid)

`Spring Boot 3` `Java 17` `PostgreSQL` `Redis (Lua · Streams)` `Nginx` `Toss Payments` `Prometheus/Grafana` `Next.js`

| 문제 | 해결 | 결과 |
|---|---|---|
| 입찰이 몰리면 비관적 락이 커넥션을 오래 붙잡아 **커넥션 풀 고갈** | 현재가 갱신을 **Redis Lua 스크립트**로 원자 처리, DB는 조건부 UPDATE만 | 락 대기 제거 |
| 조회 API **p95 8.85s, 실패율 20%** | 실행계획 분석 후 인덱스 설계 | **p95 94ms, 실패율 0%** |
| 결제창 이탈 시 결제가 `REQUESTED`에 갇혀 재결제 **409** | 토스 조회 API로 상태를 확정하는 **복구 스케줄러** | 운영 서버에서 **409 → 200** 확인 |
| 경매 마감 이벤트 유실 위험 | **Outbox 패턴 + Redis Streams**, 지수 백오프 재시도 | 마감 → 정산 생성 흐름 분리 |

<br/>

### 🛡️ SENTINEL-OPS — 쿠버네티스 환경 SIEM 대시보드
> Techeer 12기 · 팀장 · 5인 팀

`Kafka` `OpenTelemetry` `OpenSearch` `ClickHouse` `FastAPI` `React` `Kubernetes(k3d)` `Falco` `GCP`

- WAF · WAS · Falco · K8s Audit 로그를 수집·상관분석해 **하나의 공격 시나리오로 엮어** 보여주는 플랫폼
- OWASP 공격 18종 이상(SQLi, XSS, JWT 위조, Brute Force 등) 탐지, **MITRE ATT&CK 기법 매핑·시각화**
- 처리량과 보존 요구사항을 기준으로 로그 파이프라인을 **Redis Streams → Kafka로 전환**하는 결정 주도

<br/>

### ⚔️ ANVIL — 자가개선형 웹 방어 시그니처 플랫폼
> 해커톤 프로젝트

`Reverse Proxy WAF` `LLM` `React` `Vite`

- 웹 공격 요청을 분석해 방어 룰을 생성 → 정상 트래픽으로 오탐 검증 → AI 우회 공격으로 재검증
- 이 과정을 반복해 **살아남은 룰만 실제 웹 서버에 적용**

<br/>

## 📚 Now Studying

- 『가상 면접 사례로 배우는 대규모 시스템 설계 기초』
- 『자바 ORM 표준 JPA 프로그래밍』 (김영한)
- 『주니어 백엔드 개발자가 알아야 할 실무 지식』
- 『마이크로서비스 패턴』

<br/>

## 🏃 Activities

- **Techeer 12기** — 백엔드 스터디 · 팀 프로젝트 팀장
- **UMC** — Android 파트
- **알고리즘 스터디** — C-B-U

<br/>

## 📊 GitHub Stats

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=yongwook0001-hub&show_icons=true&theme=tokyonight&hide_border=true)
![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=yongwook0001-hub&layout=compact&theme=tokyonight&hide_border=true)

</div>

<br/>

## 📫 Contact

<div align="center">

<a href="mailto:yongwook0001@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://velog.io/@[VELOG_ID]"><img src="https://img.shields.io/badge/Velog-20C997?style=for-the-badge&logo=velog&logoColor=white"/></a>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=yongwook0001-hub&color=6C63FF&style=flat-square&label=Profile+Views" alt="Profile Views"/>

</div>
