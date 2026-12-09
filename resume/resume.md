---
layout: default
title: resume
permalink: /resume/
resume_name: 권다경
---

<div class="resume-print-page resume-print-page-first">
<div class="resume-header">
  <div class="resume-identity">
    <span class="resume-title" role="heading" aria-level="1">{{ page.resume_name }}</span>
    <span class="resume-tagline">운영 중인 시스템의 반복 비용을 줄이는 백엔드 개발자</span>
  </div>
  <div class="resume-contact-print">kwdk2323@gmail.com · github.com/hello-pebble · 경력기술서 hello-pebble.github.io/resume/career-description/</div>
</div>

<ul class="resume-skill-list resume-body-list">
  <li>Java·Spring 백엔드 실무 3년 10개월</li>
  <li>제조 공정·문서 처리 시스템을 개발하고, 배포와 장애 대응까지 담당</li>
</ul>

<section class="resume-compact-section">
<h2 class="resume-section-heading">Work Experience</h2>

<div class="resume-entry">
  <div class="entry-header"><h3>㈜미디어그룹사람과숲 · 백엔드 개발자</h3><span class="entry-date">2022.11 – 2025.01</span></div>
  <ul>
    <li><a class="resume-detail-link" href="/portfolio/pms/">공정 관리 솔루션(PMS)을 26개월간 개발·운영하며 사용 문의를 월 20건에서 1~2건으로 줄이고, 저장 유실 장애의 원인 3건을 규명해 조치했습니다.</a></li>
    <li><a class="resume-detail-link" href="/portfolio/api-management/">개방DB API관리 시스템의 메타데이터 기반 조회 엔진을 설계해, API마다 파일 5~6개를 추가하던 개발을 등록 1건으로 바꾸고 검증 누락 가능 지점을 엔진 1곳으로 모았습니다.</a></li>
    <li><a class="resume-detail-link" href="/portfolio/gov-data-service/">폐쇄망에 놓인 정부 공문서 서비스의 HWP 파싱을 Java–Python 서브프로세스로 구현해, 문서를 열어 옮겨 적던 등록 절차를 파일 업로드 1회로 바꿨습니다.</a></li>
  </ul>
</div>

<div class="resume-entry">
  <div class="entry-header"><h3>㈜에이아이넷 · 백엔드 개발자</h3><span class="entry-date">2020.12 – 2021.03</span></div>
  <ul>
    <li><a class="resume-detail-link" href="/portfolio/lms/">화상 교육 플랫폼의 회원·역할·운영관리 백엔드를 개발하며 역할 변경을 전체 교체로, 분류 유형을 이름 대신 코드 ID로 저장하도록 설계했습니다.</a></li>
  </ul>
</div>

<div class="resume-entry">
  <div class="entry-header"><h3>㈜엘에프아이티 · 백엔드 개발자</h3><span class="entry-date">2019.05 – 2020.07</span></div>
  <ul>
    <li><a class="resume-detail-link" href="/portfolio/port-fee/">GIS 기반 항만 시설 사용료 관리 시스템에서 세율을 업체별 값으로 분리해, 감면 1건마다 필요하던 개발 요청을 담당자 화면 조작으로 바꿨습니다.</a></li>
  </ul>
</div>
</section>
</div>

<div class="resume-print-page">
<section class="resume-compact-section resume-project-section">
<h2 class="resume-section-heading">Selected Projects</h2>
<div class="resume-project-list">
  <article>
    <div class="resume-project-heading">
      <h3><a href="/portfolio/delaynomore/">DelayNoMore</a></h3>
      <span>개인 프로젝트 · Java 21 · Spring Boot · PostgreSQL · AI</span>
    </div>
    <ul>
      <li>계획 상태 전이를 서버 규칙으로 옮기고, 허용되지 않은 수정은 <code>409</code>로 차단했습니다.</li>
      <li>20~30초의 AI 응답을 SSE로 스트리밍하고, 계획 전문 재전송을 변경분 교환으로 바꿔 전송량을 변경분에만 비례하게 했습니다.</li>
      <li>육안으로 확인하던 AI 응답 품질을 반복 실행 가능한 평가 하네스로 바꿔, 모델이 금지된 도구를 인접 도구로 우회하는 경로 1건을 찾아냈습니다.</li>
    </ul>
  </article>
  <article>
    <div class="resume-project-heading">
      <h3><a href="/portfolio/pms/">공정 관리 솔루션(PMS)</a></h3>
      <span>회사 프로젝트 · Java · Spring Boot · FastAPI · Docker · GitLab CI</span>
    </div>
    <ul>
      <li>3D·2D·PDF 라벨링을 수행하는 웹서비스의 API와 관리 기능을 개발했습니다.</li>
      <li>저장 유실과 3D 중복 저장을 재현해 저장 경로별 원인을 분리하고, 자동 저장·종료 확인과 코드 수정으로 대응했습니다.</li>
      <li>CI 이미지 빌드와 수동 승인 배포를 운영하고, 체크리스트·화면별 매뉴얼·분기별 시연으로 인계 기준을 고정해 문의를 월 20건에서 1~2건으로 줄였습니다.</li>
    </ul>
  </article>
  <article>
    <div class="resume-project-heading">
      <h3><a href="/portfolio/api-management/#reimplementation">api-forge</a></h3>
      <span>개인 프로젝트 · Java 21 · Spring Boot · jOOQ · Testcontainers</span>
    </div>
    <ul>
      <li>조회 API마다 5개 파일을 추가하던 구조를 메타데이터 등록 1건으로 바꾸는 엔진을 클린룸 재구현했습니다.</li>
      <li>요청 식별자는 메타데이터 화이트리스트로 제한하고 값은 jOOQ 바인드 파라미터로 처리했습니다.</li>
      <li>미등록 컬럼·파라미터명 위장·값 인젝션 3개 시나리오를 H2·PostgreSQL 2개 방언에서 매 커밋 CI로 검증합니다.</li>
    </ul>
  </article>
</div>
<p class="resume-more-links"><strong>Other</strong><a href="/portfolio/admincore/">AdminCore</a><a href="/portfolio/oauth-sso/">Auth Gateway Platform</a><a href="https://github.com/hello-pebble/searchvibe" target="_blank" rel="noopener noreferrer">searchvibe</a></p>
</section>

<section class="resume-compact-section resume-bottom">
<h2 class="resume-section-heading">Education & Certifications</h2>
<p>국가평생교육진흥원 · 정보통신공학 &nbsp;·&nbsp; 동양미래대학교 · 정보통신공학 &nbsp;·&nbsp; 네트워크관리사 2급 &nbsp;·&nbsp; 리눅스마스터 2급</p>
</section>
</div>

<div class="career-print career-body" markdown="1">
{% include career-description.md %}
</div>
