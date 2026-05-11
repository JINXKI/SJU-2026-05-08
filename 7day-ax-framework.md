---
marp: true
theme: default
paginate: true
style: |
  section {
    font-family: 'Apple SD Gothic Neo', 'Noto Sans KR', system-ui, sans-serif;
    background:
      radial-gradient(ellipse at 0% 0%, rgba(109,40,217,0.07) 0%, transparent 50%),
      radial-gradient(rgba(255,255,255,0.022) 1px, transparent 1px),
      #0a0a12;
    background-size: 100% 100%, 34px 34px, 100% 100%;
    color: #e2e8f0;
    padding: 44px 60px;
  }

  section.lead {
    background:
      radial-gradient(ellipse at 15% 60%, rgba(124,58,237,0.38) 0%, transparent 52%),
      radial-gradient(ellipse at 85% 15%, rgba(6,182,212,0.22) 0%, transparent 48%),
      #0a0a12;
    justify-content: center;
  }

  section.closing {
    background:
      radial-gradient(ellipse at 50% 45%, rgba(124,58,237,0.42) 0%, transparent 58%),
      radial-gradient(ellipse at 20% 85%, rgba(6,182,212,0.2) 0%, transparent 48%),
      #0a0a12;
    text-align: center;
    justify-content: center;
    align-items: center;
  }

  h1 {
    font-size: 2.9rem;
    font-weight: 900;
    line-height: 1.1;
    background: linear-gradient(135deg, #c4b5fd 0%, #38bdf8 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    margin: 0 0 0.35em;
  }

  h2 {
    font-size: 1.55rem;
    font-weight: 800;
    color: #f1f5f9;
    border: none;
    padding: 0;
    margin: 0 0 0.15em;
  }

  h3 {
    font-size: 0.78rem;
    color: #475569;
    text-transform: uppercase;
    letter-spacing: 0.15em;
    font-weight: 600;
    margin: 0 0 1.1em;
  }

  strong { color: #fbbf24; font-weight: 700; }
  em { color: #c4b5fd; font-style: normal; }

  .day-badge {
    display: inline-flex;
    align-items: center;
    background: linear-gradient(135deg, rgba(124,58,237,0.25), rgba(14,165,233,0.2));
    border: 1px solid rgba(124,58,237,0.4);
    border-radius: 6px;
    padding: 4px 12px;
    font-size: 0.72rem;
    font-weight: 700;
    color: #a78bfa;
    letter-spacing: 0.1em;
    margin-bottom: 10px;
  }

  .cards {
    display: flex;
    flex-direction: column;
    gap: 9px;
    margin-top: 4px;
  }

  .card {
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.07);
    border-radius: 10px;
    padding: 13px 18px;
    font-size: 0.875rem;
    line-height: 1.65;
  }

  .card-bp     { border-left: 3px solid #0ea5e9; }
  .card-insight{ border-left: 3px solid #8b5cf6; }
  .card-tip    { border-left: 3px solid #10b981; }

  .card-label {
    font-size: 0.66rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.13em;
    margin-bottom: 5px;
    display: block;
  }
  .card-bp     .card-label { color: #0ea5e9; }
  .card-insight .card-label { color: #8b5cf6; }
  .card-tip    .card-label { color: #10b981; }

  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.875rem;
  }
  th {
    background: rgba(124,58,237,0.14);
    color: #a78bfa;
    padding: 10px 14px;
    text-align: left;
    font-size: 0.7rem;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    font-weight: 700;
  }
  td {
    padding: 10px 14px;
    border-bottom: 1px solid rgba(255,255,255,0.05);
    color: #cbd5e1;
    vertical-align: middle;
  }

  blockquote {
    border-left: 3px solid #7c3aed;
    margin: 1.2em 0 0;
    padding: 0.65em 1.2em;
    background: rgba(124,58,237,0.08);
    border-radius: 0 8px 8px 0;
    color: #94a3b8;
    font-size: 1rem;
  }
  blockquote p { margin: 0; }
  blockquote strong { color: #c4b5fd; }

  section::after {
    color: rgba(255,255,255,0.18);
    font-size: 0.72rem;
  }

  .closing h1 { font-size: 3.4rem; }
  .closing h2 { color: #64748b; font-size: 1.15rem; font-weight: 400; margin-bottom: 1em; }
  .closing blockquote { text-align: left; max-width: 580px; }

  /* ── Day 1 visuals ── */
  .nadella-quote {
    font-size: 0.82rem;
    color: #64748b;
    font-style: italic;
    margin: 0 0 14px;
    padding-left: 2px;
  }
  .nadella-quote span { color: #a78bfa; font-style: normal; font-weight: 600; }

  .viz-row {
    display: flex;
    align-items: center;
    gap: 20px;
    margin: 0 0 14px;
  }

  .c-wrap { display: flex; flex-direction: column; align-items: center; gap: 6px; flex-shrink: 0; }

  .c-gold {
    width: 152px; height: 152px; border-radius: 50%;
    background: radial-gradient(circle at 35% 30%, #fde68a 0%, #d97706 100%);
    box-shadow: 0 0 48px rgba(245,158,11,0.35), 0 0 80px rgba(245,158,11,0.12);
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    text-align: center; padding: 12px;
  }

  .c-blue {
    width: 58px; height: 58px; border-radius: 50%;
    background: radial-gradient(circle at 35% 30%, #93c5fd 0%, #2563eb 100%);
    box-shadow: 0 0 20px rgba(59,130,246,0.35);
    display: flex; align-items: center; justify-content: center;
  }

  .c-pct-lg { font-size: 2rem; font-weight: 900; color: #451a03; line-height: 1; }
  .c-name-lg { font-size: 0.56rem; font-weight: 800; color: #78350f; margin-top: 3px; line-height: 1.35; }
  .c-pct-sm  { font-size: 0.72rem; font-weight: 900; color: #fff; text-align: center; line-height: 1.2; }
  .c-cap { font-size: 0.62rem; color: #64748b; text-align: center; max-width: 160px; }

  .c-items { flex: 1; font-size: 0.8rem; color: #94a3b8; line-height: 2; }
  .c-items b { color: #fde68a; font-weight: 600; }
  .c-items-sm { font-size: 0.75rem; color: #64748b; line-height: 1.9; max-width: 110px; }

  .vs-divider {
    display: flex; flex-direction: column; align-items: center; gap: 4px;
    color: #334155; font-size: 0.7rem; font-weight: 700; flex-shrink: 0;
  }
  .vs-line { width: 1px; height: 24px; background: #1e293b; }

  .soccer-bar {
    display: flex; align-items: center; gap: 0;
    border-radius: 10px; overflow: hidden;
    font-size: 0.82rem; height: 52px;
  }
  .s-bad {
    flex: 1; background: rgba(239,68,68,0.08);
    border: 1px solid rgba(239,68,68,0.2);
    border-radius: 10px 0 0 10px;
    padding: 0 16px; height: 100%;
    display: flex; align-items: center; gap: 8px;
    color: #fca5a5;
  }
  .s-good {
    flex: 1; background: rgba(16,185,129,0.08);
    border: 1px solid rgba(16,185,129,0.2);
    border-right-width: 1px;
    border-radius: 0 10px 10px 0;
    padding: 0 16px; height: 100%;
    display: flex; align-items: center; gap: 8px;
    color: #6ee7b7;
  }
  .s-arrow {
    background: #0f172a; border-top: 1px solid #1e293b; border-bottom: 1px solid #1e293b;
    padding: 0 10px; height: 100%;
    display: flex; align-items: center;
    color: #475569; font-size: 1.1rem;
  }
  .s-icon { font-size: 1.1rem; flex-shrink: 0; }

  /* keyword cards side by side */
  .kw-row { display: flex; gap: 12px; margin-top: 8px; }
  .kw-card {
    flex: 1;
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.07);
    border-radius: 12px;
    padding: 16px 18px;
  }
  .kw-card.gold-border { border-top: 3px solid #d97706; }
  .kw-card.red-border  { border-top: 3px solid #ef4444; }
  .kw-title {
    font-size: 0.95rem; font-weight: 800; color: #f1f5f9;
    margin-bottom: 4px;
  }
  .kw-sub {
    font-size: 0.7rem; font-style: italic;
    margin-bottom: 10px;
  }
  .kw-card.gold-border .kw-sub { color: #d97706; }
  .kw-card.red-border  .kw-sub { color: #ef4444; }
  .kw-body { font-size: 0.8rem; color: #94a3b8; line-height: 1.75; }
  .kw-body b { color: #fbbf24; font-weight: 700; }
  .kw-body em { color: #c4b5fd; font-style: normal; }
  .kw-examples {
    margin-top: 10px; padding-top: 10px;
    border-top: 1px solid rgba(255,255,255,0.06);
  }
  .kw-ex-label {
    font-size: 0.62rem; font-weight: 700; text-transform: uppercase;
    letter-spacing: 0.1em; color: #475569; margin-bottom: 6px;
  }
  .kw-ex-item {
    font-size: 0.76rem; color: #64748b; line-height: 1.6;
    padding-left: 10px; border-left: 2px solid #1e293b;
    margin-bottom: 6px;
  }
  .kw-ex-item b { color: #94a3b8; font-weight: 600; }
---

<!-- _class: lead -->
<!-- _paginate: false -->

# The 7-Day AX Framework
## 고수의 실전 지침

> 상위 1%는 '남들 다 하는 이야기'를 걷어내고
> **비즈니스 임팩트와 리스크의 본질**을 건드린다

---

## Overview

| | 단계 | 핵심 질문 |
|---|---|---|
| **D 1** | Discovery | 우리가 진짜 풀어야 할 문제는? |
| **D 2** | Stratify | 진짜 병목은 어디에 있는가? |
| **D 3** | Infrastructure | 내일도 갈아탈 수 있는 구조인가? |
| **D 4** | Build | 기술 부채 없이 만들고 있는가? |
| **D 5** | User Experience | 사람을 이해하고 있는가? |
| **D 6** | Governance | 검증 없는 신뢰는 리스크다 |
| **D 7** | Automation | 충분히 검증된 것만 자동화하라 |

---

<div class="day-badge">DAY 1</div>

## Discovery
### 목적 없는 AX는 허상일 뿐입니다

<p class="nadella-quote">"AI의 가치는 'Seat 수'가 아니라, <span>비즈니스 결과(Outcome)</span>로 증명된다." — Satya Nadella</p>

<div class="viz-row">
  <div class="c-wrap">
    <div class="c-gold">
      <div class="c-pct-lg">90%</div>
      <div class="c-name-lg">Goal<br>Strategy</div>
    </div>
    <div class="c-cap">승리를 위한 설계</div>
  </div>
  <div class="c-items">
    <b>▸ 문제를 정의하는 힘</b><br>
    <b>▸ 프로세스 재설계</b><br>
    <b>▸ 승리 지표(Goal)의 합의</b>
  </div>
  <div class="vs-divider">
    <div class="vs-line"></div>
    VS
    <div class="vs-line"></div>
  </div>
  <div class="c-items-sm">
    ▸ 프롬프트 작성<br>
    ▸ 도구 활용<br>
    ▸ AI 대화 횟수
  </div>
  <div class="c-wrap">
    <div class="c-blue">
      <div class="c-pct-sm">10%<br>Tactics</div>
    </div>
    <div class="c-cap">기술적 전술</div>
  </div>
</div>

<div class="soccer-bar">
  <div class="s-bad"><span class="s-icon">⚽</span> 화려한 드리블 · AI 사용 횟수 · 수백 개의 결과물</div>
  <div class="s-arrow">→</div>
  <div class="s-good"><span class="s-icon">🥅</span> <strong>골망을 흔드는 공 — KPI 달성</strong></div>
</div>

---

<div class="day-badge">DAY 1 — KEYWORDS</div>

## Discovery: 핵심 개념

<div class="kw-row">
  <div class="kw-card gold-border">
    <div class="kw-title">⚽ Goal over Activity</div>
    <div class="kw-sub">"화려한 드리블은 골이 아니다"</div>
    <div class="kw-body">
      AI와 하루 종일 대화하고 수백 개의 결과물을 뽑아내는 <b>'활동'에 안주</b>하는 경향.<br><br>
      공격도 완벽하고 수비도 완벽하지만, <b>정작 골을 못 넣어 지는 팀</b>과 같다.<br><br>
      <em>"지금 정말 문제를 풀고 있는가?"</em>
    </div>
  </div>
  <div class="kw-card red-border">
    <div class="kw-title">🚀 Faster Mess</div>
    <div class="kw-sub">"비효율의 고속도로"</div>
    <div class="kw-body">망가진 프로세스 위에 AI를 얹는 것 = <b>엉뚱한 방향으로 전력 질주하는 제트 엔진</b></div>
    <div class="kw-examples">
      <div class="kw-ex-label">실제 사례</div>
      <div class="kw-ex-item"><b>회의의 무덤:</b> AI 요약은 완벽, 실행안은 없는 무의미한 회의만 2배 증가</div>
      <div class="kw-ex-item"><b>불필요한 고퀄리티:</b> 10분짜리 문서를 AI로 꾸미느라 1시간 — '일하는 척'</div>
    </div>
  </div>
</div>

---

<div class="day-badge">DAY 2</div>

## Stratify
### "진짜 병목(Bottleneck)은 어디인가"

<div class="cards">
<div class="card card-bp"><span class="card-label">Best Practice</span>전체 프로세스에 AI를 쏟아붓지 마라. **단 하나의 정체 구간**에 집중하라</div>
<div class="card card-insight"><span class="card-label">Insight</span>하수: 모든 걸 자동화 → 시스템이 꼬인다 &nbsp;|&nbsp; <strong>고수: 병목 하나를 뚫어 전체 흐름을 가속</strong></div>
<div class="card card-tip"><span class="card-label">Real Tip</span>사람 3시간 → AI 10초, 퀄리티 80%인 구간 — <em>완벽주의가 성장을 가로막는 바로 그 지점</em>이 최적지</div>
</div>

---

<div class="day-badge">DAY 3</div>

## Infrastructure
### "이동성(Migration)은 보험이 아니라 전략이다"

<div class="cards">
<div class="card card-bp"><span class="card-label">Best Practice</span>확장성·보안·비용에 <strong>상호운용성(Interoperability)</strong>과 <strong>데이터 주권</strong>을 더하라. 특정 LLM 종속 = 죽은 시스템</div>
<div class="card card-insight"><span class="card-label">Insight</span>내일 더 좋은 모델이 나왔을 때 <strong>한 줄 수정으로 갈아탈 수 있는 추상화 인프라</strong>를 가졌는가</div>
<div class="card card-tip"><span class="card-label">Real Tip</span><em>Private Data가 외부로 흐르지 않으면서</em> 모델 성능을 끌어올리는 <strong>파이프라인 확보</strong> 여부를 점검하라</div>
</div>

---

<div class="day-badge">DAY 4</div>

## Build
### "성능보다 무서운 것은 기술 부채(Technical Debt)다"

<div class="cards">
<div class="card card-bp"><span class="card-label">Best Practice</span>당장 돌아가는 시스템보다 <strong>유지보수 가능한 구조</strong>가 중요. 급조된 AI 로직 = 보안 구멍 + 관리 비용</div>
<div class="card card-insight"><span class="card-label">Insight</span>AI 기술은 매주 변한다. <strong>모듈화 + 문서화</strong>로 오늘의 코드가 내일의 쓰레기가 되지 않도록</div>
<div class="card card-tip"><span class="card-label">Real Tip</span>보안은 나중에 덧붙이는 것이 아니다. <em>Security by Design</em>이 결여된 AI 시스템 = <strong>언제 터질지 모르는 시한폭탄</strong></div>
</div>

---

<div class="day-badge">DAY 5</div>

## User Experience
### "인류학적 이해가 결여된 기술은 외면받는다"

<div class="cards">
<div class="card card-bp"><span class="card-label">Best Practice</span>최종 사용자는 결국 <strong>'사람'</strong>. 인간이 도구를 대하는 본능과 심리를 모르면 기술은 사장된다</div>
<div class="card card-insight"><span class="card-label">Insight</span><em>인류학적 관점</em>: 왜 써야 하는가, 어디서 저항을 느끼는가. UX = <strong>화려한 UI가 아니라 인간에 대한 깊은 공감</strong></div>
<div class="card card-tip"><span class="card-label">Real Tip</span>AI가 <em>천재처럼 구는 것</em>보다 사용자의 의도를 <strong>눈치 있게 알아차리는 것</strong>이 훨씬 고차원의 UX</div>
</div>

---

<div class="day-badge">DAY 6</div>

## Governance
### "성능보다 안전, 신뢰보다 검증"

<div class="cards">
<div class="card card-bp"><span class="card-label">Best Practice</span>아무리 성능이 좋아도 <strong>사고 한 번이면 끝</strong>. 신뢰와 책임의 경계를 명확히 하고 최종 검증 체계를 수립하라</div>
<div class="card card-insight"><span class="card-label">Insight</span>거버넌스 ≠ 속도를 늦추는 브레이크 &nbsp;→&nbsp; 거버넌스 = <strong>더 빨리 달리기 위한 안전벨트</strong></div>
<div class="card card-tip"><span class="card-label">Real Tip</span>AI 결과물 <em>검토 비용 > 직접 제작 비용</em>이라면 → <strong>즉시 폐기 또는 재설계</strong></div>
</div>

---

<div class="day-badge">DAY 7</div>

## Automation
### "자동화는 가장 마지막에 누리는 축복이다"

<div class="cards">
<div class="card card-bp"><span class="card-label">Best Practice</span>처음부터 자동화하려 하지 마라. <strong>Build + UX가 완성된 이후에 해도 늦지 않다</strong></div>
<div class="card card-insight"><span class="card-label">Insight</span>수동으로도 안 돌아가는 프로세스를 자동화하면 → <em>자동화된 쓰레기</em>가 나올 뿐. 충분히 검증된 흐름만 시스템에 맡겨라</div>
<div class="card card-tip"><span class="card-label">Real Tip</span>자동화로 번 시간 = <strong>"그다음의 질서는 무엇인가"를 구상하는 1일차로 돌아가는 시간</strong></div>
</div>

---

<!-- _class: closing -->
<!-- _paginate: false -->

## 핵심 메시지

# 7단계는 **선형**이 아니라
# **순환(Cycle)**이다

> 자동화로 얻은 여유를 다시 **1일차의 새로운 목적 설정**으로 밀어 넣는 조직만이
> AI 시대의 **상위 1%**가 된다

---

<!-- _class: closing -->
<!-- _paginate: false -->

## 단순 기술 도입을 넘어

# **조직의 근본적인
체질 개선**

## AX · AI Transformation

> 성공적인 세션 되세요
