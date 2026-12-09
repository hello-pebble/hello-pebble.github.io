---
layout: default
title: "ReadingRoom — 독서 기록·공유 웹서비스"
permalink: /portfolio/readingroom/
category: portfolio
tags: [Java21, SpringBoot, jOOQ, Flyway, PostgreSQL, threejs, Docker, Caddy, Supabase]
---

<span class="project-context">개인 프로젝트 · 2026.11 — 진행 중 · Java 21 · Spring Boot · jOOQ · Flyway · PostgreSQL · three.js · Docker · Caddy · Supabase</span>

# ReadingRoom — 독서 기록·공유 웹서비스

- **서비스** 3D 유령과 원목 방 화면에서 책·메모·독서 시간을 기록하는 「내 방」, 광장 채팅과 게시판이 있는 「마을」, 같은 책을 읽는 사람끼리 시간제로 여는 대화방 「공유방(모닥불)」으로 구성한 독서 기록·공유 웹서비스입니다.
- **핵심 선택** 서버 하나(Spring Boot jar)가 화면과 API를 함께 내도록 묶었습니다. 타이머 시간, 공유방 개설 한도, 입장 조건은 화면이 아니라 서버가 판정합니다.
- **배포 기준** Oracle Cloud VM의 Docker 컨테이너를 Caddy가 HTTPS로 받고, DB는 Supabase(서울)에 둡니다. 2026.11.27 기준으로 이 구성이 운영 중입니다.

**[▶ ReadingRoom 접속하기](https://readingroom.duckdns.org)**

<nav class="project-page-nav" aria-label="ReadingRoom 프로젝트 목차">
  <a href="#architecture"><span>구성</span><small>화면과 API를 한 서버로</small></a>
  <a href="#rules"><span>서버가 판정하는 규칙</span><small>타이머·공유방·친구·백업</small></a>
  <a href="#accounts"><span>계정</span><small>가입 없이 시작, 기기 이전</small></a>
  <a href="#deploy"><span>배포와 운영</span><small>VM·Caddy·Supabase·버전</small></a>
  <a href="#verification"><span>검증과 한계</span><small>확인한 범위</small></a>
</nav>

## 구성 — 화면과 API를 한 서버로 {#architecture}

| 영역 | 책임 | 선택 |
| :--- | :--- | :--- |
| **화면** | 내 방·마을·공유방 | `frontend/`의 정적 파일입니다. 3D 라이브러리(three.js r149)는 오프라인에서도 열리도록 저장소에 함께 둡니다. |
| **API** | 책·타이머·마을·공유방·친구·인증 | Java 21, Spring Boot. 요청은 `Controller → Service → Repository` 순서로 흐르고, 요청·응답은 기능별 `dto/`의 record로 둡니다. |
| **DB** | 모든 상태 | PostgreSQL. 스키마는 Flyway 마이그레이션이 서버를 시작할 때 만듭니다. |

- jar가 `frontend/`를 `static/`으로 함께 담아 화면까지 냅니다. 테스트 배포에서 관리할 실행 단위를 하나로 줄이려는 선택입니다(결정 #86).
- jOOQ는 코드 생성 없이 `DSLContext`와 SQL로 쓰고, 사용자 입력은 SQL 문자열에 붙이지 않고 `?`에 바인딩합니다. JPA는 쓰지 않습니다.
- 2026.11.18에 역할을 나눴습니다. SQL은 `Repository`, 소유권·검증·트랜잭션은 `Service`, 요청·응답은 `dto/`가 맡고, 기존 API와 DB 스키마는 그대로 유지했습니다.

## 서버가 판정하는 규칙 {#rules}

| 규칙 | 서버 처리 |
| :--- | :--- |
| **독서 타이머** | 시작 시각을 서버가 기록하고 경과 시간을 서버 시각 기준으로 계산합니다. 화면의 숫자는 표시용입니다. 3시간을 넘긴 세션은 배치로 찾습니다. |
| **공유방 개설·입장** | 동시 2개·하루 3번 개설 한도와 초대 코드를 서버가 지킵니다. 입장은 정원을 검사하고, 같은 요청을 다시 보내도 한 번만 반영하며, 종료된 방은 `410`을 돌려줍니다. |
| **공유방 대화** | 300자 제한, 3초에 3건까지, 같은 글 연속 금지. 보낸 글은 삭제할 수 없습니다. |
| **이웃집 책 추천** | 집마다 확인 전 추천은 한 권만 받도록 부분 유니크 인덱스로 DB가 막습니다. |
| **친구 요청** | 요청 처리를 권고 잠금(요청자 id 기준)으로 한 줄로 세웁니다. `app_user`를 `FOR UPDATE`로 잠그면 외래 키의 `KEY SHARE`와 교착이 나서 쓰지 않았습니다. |
| **책장 백업 복원** | 파일을 내려받은 뒤 미리보기를 거쳐 빈 책장에 한 번에 복원합니다. 같은 파일을 다시 보내도 한 번만 반영합니다(결정 #106). |
| **책 검색** | 제목 검색은 카카오 책 검색, 쪽수는 ISBN으로 국립중앙도서관에서 채웁니다. 로그인 없이 열려 있어 외부 API 호출 한도를 소진당하지 않도록 IP당 1분 30회로 제한합니다(결정 #88). |

## 계정 — 가입 없이 시작하고, 기기를 옮겨도 이어지게 {#accounts}

- 가입 없이 게스트로 시작합니다(결정 #84). 게스트는 기기가 곧 계정이라, 브라우저 저장소를 지우면 새 계정이 됩니다.
- 이를 보완하려고 다른 기기로 옮기는 이전 코드(결정 #85)와, 기기를 잃었을 때 돌아오는 계정 복구 코드(결정 #104)를 두었습니다. 복구 코드 입력은 IP당 10분에 10번으로 제한합니다.
- 구글 로그인(`POST /auth/google`)은 서버에 구현했지만 화면에서는 쓰지 않습니다.

## 배포와 운영 — 같은 VM의 다른 서비스와 부딪히지 않게 {#deploy}

| 항목 | 선택 | 이유 |
| :--- | :--- | :--- |
| **실행 단위** | 서버 하나(jar)가 화면과 API를 함께 | 테스트 배포의 관리 지점을 줄입니다. |
| **호스팅** | Oracle Cloud VM의 Docker 컨테이너 + Caddy(HTTPS) + DuckDNS 주소 | 같은 VM에 다른 서비스와 Caddy가 이미 돌아서, 컨테이너는 호스트 포트를 열지 않고 Caddy와 같은 Docker 네트워크에 붙입니다. |
| **DB** | Supabase 서울 리전, Session pooler(5432), Data API 끔 | Direct 연결은 IPv6 전용이고 Transaction pooler(6543)는 Flyway와 맞지 않습니다. Data API를 켜 두면 RLS 없는 `public` 테이블이 anon 키로 읽힐 수 있어 껐습니다. |
| **프록시 헤더** | `FORWARD_HEADERS=native` | 없으면 모든 접속자가 Caddy 주소 하나로 보여 IP 제한이 전체에 한꺼번에 걸립니다. |
| **버전 관리** | 이미지를 git 태그 버전(`reading-room:v0.3.0`)으로 VM에 쌓고, `rr-deploy`로 올리고 `rr-rollback <버전>`으로 되돌립니다. 도는 버전은 `GET /health`의 `version`으로 확인합니다. | 문제가 생긴 배포를 이전 이미지로 바로 되돌리려는 선택입니다(결정 #108). |

- 키 값(카카오·국립중앙도서관·DB 비밀번호)은 환경변수로만 주고 코드·문서·로그에 적지 않습니다. 운영에서는 `dev` 프로파일을 켜지 않습니다.

## 검증 범위와 한계 {#verification}

| 확인한 것 | 결과 |
| :--- | :--- |
| 백엔드 테스트 | `./gradlew test`가 embedded PostgreSQL(zonky)을 띄워 실제 PostgreSQL에서 실행합니다. Docker가 없어도 돕니다. |
| 화면 테스트 | `npm run verify`(문법 검사 + 시나리오 테스트)와 `npm run e2e`(Playwright)를 배포 전 체크리스트에 둡니다. |
| 배포 직후 확인 | `GET /health`의 버전, 토큰 없는 `GET /me`의 `401`, `POST /dev/login`의 `404`(운영에서 dev 프로파일이 꺼져 있다는 뜻)를 체크리스트로 확인합니다. |
| 운영 환경 | Docker 이미지 빌드·실행을 Oracle VM에서 확인했습니다(2026.11.27). |

### 한계와 다음 작업

- 게스트 가입과 이전 코드 입력의 IP 제한은 테스트 배포에서 한도 없이 어디까지 되는지 보려고 꺼 둔 상태입니다(관련 테스트 2개는 `@Disabled`). 공개 주소에서는 봇 가입을 막지 못하므로 다시 켜야 합니다.
- 푸시 알림은 알림 대상 선정까지만 구현했고 실제 전송은 없습니다. 알림은 화면 안의 노란 별만 씁니다.
- 신고·차단은 아직 없습니다. 공개 가입 전에 필요하다고 정해 두었습니다(결정 #41).
- 광장 접속 인원은 서버 한 대의 메모리에 두고, 책 검색 호출 제한도 메모리 집계입니다. 서버를 여러 대로 늘리면 Redis pub/sub 같은 공용 저장소로 옮겨야 합니다.
- 툰 셰이딩 스타일의 실제 폰 성능 수치는 아직 측정하지 않았습니다. 카카오 검색의 한도와 약관도 확인 전입니다.

## Source

- [reading-room](https://github.com/hello-pebble/reading-room) — 소스 코드·Docker 구성
- [결정 기록](https://github.com/hello-pebble/reading-room/blob/main/docs/DECISIONS.md) — 번호를 붙여 남긴 설계·정책 결정
- [배포 안내](https://github.com/hello-pebble/reading-room/blob/main/docs/DEPLOY.md) — 오라클 VM·Caddy·Supabase 절차, 환경변수, 알려진 한계
- [데이터·API 설계](https://github.com/hello-pebble/reading-room/blob/main/docs/DATA_API.md) — 테이블, API, 배치 작업
