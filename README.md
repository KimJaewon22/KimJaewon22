<picture>
  <source media="(prefers-color-scheme: dark)" srcset="banner-dark.png">
  <img src="banner-light.png" alt="김재원. 미디어학, 소프트웨어 이중전공. 미디어를 읽는 눈으로, AI 에이전트를 만듭니다">
</picture>

같은 사실도 어떻게 전하느냐에 따라 다르게 읽힙니다. 그래서 답이 맞는지뿐 아니라, 읽는 사람이 어떻게 받아들일지까지 살핍니다. 틀리면 안 되는 금액과 날짜는 코드로 계산합니다.

## 대표 프로젝트

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/KimJaewon22/refund-keeper"><img src="card-refund.png" alt="가상 헬스장 사례. 사업자 안내 122,000원, 환불지기 검산 146,667원"></a>
<h3><a href="https://github.com/KimJaewon22/refund-keeper">환불지기</a></h3>
<b>개인 · 2026.11–12</b>
<p>계약서와 영수증은 AI가 읽고, 환급액은 코드가 계산합니다.</p>
<p>가상 사례 90회 실행 중 되물어야 할 때 금액을 확정한 6회를 찾아 고쳤습니다. 이후 새로 만든 30건에서는 틀린 확정이 없었습니다.</p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/KimJaewon22/waitline"><img src="card-mirumseon.png" alt="가상 예약 사례. 12월 10일 18시 전에 취소하면 0원, 내일 취소하면 30,000원"></a>
<h3><a href="https://github.com/KimJaewon22/waitline">미룸선</a></h3>
<b>4인 팀 팀장 · 2026.11–12</b>
<p>일행의 답을 언제까지 기다려도 되는지 예약 기한으로 계산해 알려 줍니다.</p>
<p>기한·비용 계산과 팀 공통 데이터 형식을 맡았습니다. 안전성 검수에서 반려된 원인을 고쳐 같은 날 승인받았습니다.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/rlaghwo730/PoCat-project"><img src="card-pocat.png" alt="보험 약관에서 찾는 5가지 위반. 금지 표현, 과장 표현, 모호한 표현, 서로 모순, 필수 항목 누락"></a>
<h3><a href="https://github.com/rlaghwo730/PoCat-project">PoCaT</a></h3>
<b>5인 팀 · 2026.04–06 · 팀 최우수상</b>
<p>실손의료보험 약관 초안을 만들고 규정 위반을 찾습니다.</p>
<p>규정 검증과 총괄 에이전트를 맡았습니다. 기준이 분명한 항목은 규칙으로, 모호한 표현은 LLM으로 확인합니다.</p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/KimJaewon22/media-paper-review"><img src="card-paper.png" alt="논문에 넣어 둔 오류 18개 중 AI 한 번 호출은 9개, 멀티에이전트는 7개를 찾음. 멀티에이전트의 비용은 약 3배"></a>
<h3><a href="https://github.com/KimJaewon22/media-paper-review">media-paper-review</a></h3>
<b>개인 · 2026.12</b>
<p>투고 전 논문에서 고칠 곳과 근거 문장을 함께 보여 줍니다.</p>
<p>두 구조를 직접 비교해, 비용은 약 3배인데 더 적게 찾은 멀티에이전트를 기본값에서 뺐습니다.</p>
</td>
</tr>
</table>

## 코드에서 확인할 수 있는 것

- **배포 전 자동 점검:** [시험용 도구 노출을 막는 테스트](https://github.com/KimJaewon22/waitline/blob/main/tests/test_builder_tools_list.py)
- **성능 평가:** [환불지기 평가 기록](https://github.com/KimJaewon22/refund-keeper/blob/main/docs/evaluation.md)
- **구조를 비교한 실험:** [단일 호출과 멀티에이전트 비교](https://github.com/KimJaewon22/media-paper-review/blob/main/docs/results/dev.md)

## 수상·연구·자격

- **수상:** PoCaT 팀 최우수상
- **연구:** 한국광고학회·한국광고홍보학회 공동 심포지엄 논문 제1저자 (2026.06, 3인 팀). 보도준칙 전후의 기사 467건을 비교
- **자격:** ADsP, SQLD

## 사용하는 기술

- **AI 서비스:** LangGraph, MCP, RAG(BM25 + 임베딩 결합 검색)
- **개발·테스트:** Python, FastAPI, pytest, GitHub Actions
- **데이터 분석:** SQL, pandas, scikit-learn, Kiwi(한국어 형태소 분석)
- **AI 개발 도구:** Claude Code로 구현하고 Codex로 검토
