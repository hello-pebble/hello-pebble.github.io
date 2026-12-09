---
layout: default
title: "권다경"
permalink: /
---

<span class="home-name">권다경</span>
<h1 class="home-tagline">운영 중인 시스템의 반복 비용을 줄이는 백엔드 개발자</h1>

<ul class="home-facts">
  <li>Java·Spring 백엔드 실무 3년 10개월</li>
  <li>제조 공정·문서 처리 시스템을 개발하고, 배포와 장애 대응까지 담당</li>
</ul>

<p class="home-links">
  <a href="{{ '/resume/' | relative_url }}">이력서</a>
  <a href="{{ '/resume/career-description/' | relative_url }}">경력기술서</a>
</p>

<section class="home-section">
<h2>{{ site.data.timeline.thesis }}</h2>
{% include moves.html intro=true %}
<p class="section-note"><a href="{{ '/timeline/' | relative_url }}">연표에서 전체 이력 보기</a></p>
</section>

<section class="portfolio-section" aria-labelledby="home-projects">
  <div class="portfolio-section-heading">
    <h2 id="home-projects">대표 프로젝트</h2>
    <a class="portfolio-count" href="{{ '/portfolio/' | relative_url }}">전체 프로젝트 보기</a>
  </div>
  <div class="portfolio-grid">
    <a class="portfolio-card" href="{{ '/portfolio/delaynomore/' | relative_url }}">
      <div class="portfolio-card-top">
        <span class="portfolio-period">2026.04 – 2026.10</span>
      </div>
      <h3>DelayNoMore</h3>
      <p class="portfolio-summary">확정 계획의 수정 규칙을 프론트 차단 → 서버 가드 → 도구 권한으로 옮겨 우회 경로를 구조적으로 차단 · 챌린지 정원 경쟁과 정산은 조건부 UPDATE로 판정해 실제 PostgreSQL에서 검증 · 포인트 이동은 복식부기 원장과 멱등 키로 추적 · 에이전트 도구 선택은 반복 실행 가능한 평가 하네스로 측정</p>
      <span class="portfolio-stack">Spring Boot · Java 21 · React · PostgreSQL · SSE Streaming · Testcontainers</span>
    </a>
    <a class="portfolio-card" href="{{ '/portfolio/api-management/' | relative_url }}">
      <div class="portfolio-card-top">
        <span class="portfolio-period">2024.09 – 2025.01</span>
      </div>
      <h3>개방DB API관리 — 메타데이터 기반 조회 API 엔진</h3>
      <p class="portfolio-summary">조회 API마다 파일 5~6개를 추가하던 구조를 메타데이터 등록 1건으로 바꾸는 엔진을 설계·개발 서버에 적용 · 핵심 설계는 개인 재구현 api-forge에서 H2·PostgreSQL 양쪽의 인젝션 차단 시나리오로 검증</p>
      <span class="portfolio-stack">Java 8 · Spring MVC · eGovFrame · MyBatis · Tibero · jOOQ · Testcontainers</span>
    </a>
    <a class="portfolio-card" href="{{ '/portfolio/pms/' | relative_url }}">
      <div class="portfolio-card-top">
        <span class="portfolio-period">2022.11 – 2024.12</span>
      </div>
      <h3>공정 관리 솔루션(PMS)</h3>
      <p class="portfolio-summary">AI 학습데이터 공정 관리 시스템을 26개월간 개발·운영하며 저장 유실 원인 3건을 분석·조치 · 화면별 매뉴얼·인계 절차를 정비해 사용자 문의를 월 20건에서 1~2건으로 개선</p>
      <span class="portfolio-stack">Java · Spring Boot · MyBatis · MariaDB · Docker · GitLab CI · Nginx</span>
    </a>
  </div>
</section>
