<picture>
  <source media="(prefers-color-scheme: dark)" srcset="hero-dark.png">
  <img src="hero-light.png" alt="김재원. 미디어학, 소프트웨어 융합전공. 미디어를 읽는 눈으로, AI 에이전트를 만듭니다">
</picture>

같은 사실도 어떻게 전하느냐에 따라 다르게 읽힙니다. 그래서 답이 맞는지뿐 아니라, 읽는 사람이 어떻게 받아들일지까지 살핍니다. 문서를 읽고 해석하는 일은 LLM에, 틀리면 안 되는 금액과 기한 계산은 코드에 맡깁니다.

`Python` `LangGraph` `RAG` `MCP` `FastAPI` `pytest`

## 대표 프로젝트

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/KimJaewon22/media-paper-review"><img src="card-paper.png" alt="논문에 넣어 둔 오류 18개 중 AI 한 번 호출은 9개, 멀티에이전트는 7개를 찾음. 멀티에이전트의 비용은 약 3배"></a>
<h3><a href="https://github.com/KimJaewon22/media-paper-review">media-paper-review</a></h3>
<b>개인 · 2026.12</b>
<p>투고 전 논문에서 고칠 곳과 근거 문장을 함께 보여 줍니다.</p>
<p>두 구조를 직접 비교해, 비용은 약 3배인데 더 적게 찾은 멀티에이전트를 기본값에서 뺐습니다. 논문 5,358편의 정보를 모으고 검사해 검색 색인에 반영하는 파이프라인도 만들었고, Airflow에서 데이터 복사본으로 실행해 확인했습니다.</p>
<code>LangGraph</code> <code>BM25 + BGE-M3</code> <code>Airflow</code>
</td>
<td width="50%" valign="top">
<a href="https://github.com/KimJaewon22/refund-keeper"><img src="card-refund.png" alt="가상 헬스장 사례. 사업자 안내 122,000원, 환불지기 검산 146,667원"></a>
<h3><a href="https://github.com/KimJaewon22/refund-keeper">환불지기</a></h3>
<b>개인 · 2026.11–12</b>
<p>계약서와 영수증은 AI가 읽고, 환급액은 코드가 계산합니다.</p>
<p>가상 사례 30건을 실제 AI로 실행했을 때 틀린 금액을 확정한 적은 없었지만, 계산할 10건 중 5건만 맞게 끝냈습니다. 글자 인식을 보강하고 저장한 AI 응답으로 다시 확인하니 10건 모두 맞았습니다.</p>
<code>LangGraph</code> <code>FastAPI</code> <code>OCR</code>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/KimJaewon22/waitline"><img src="card-mirumseon.png" alt="가상 예약 사례. 12월 10일 18시 전에 취소하면 0원, 내일 취소하면 30,000원"></a>
<h3><a href="https://github.com/KimJaewon22/waitline">미룸선</a></h3>
<b>4인 팀 팀장 · 2026.11–12</b>
<p>일행의 답을 언제까지 기다려도 되는지 예약 기한으로 계산해 알려 줍니다.</p>
<p>기한·비용 계산과 팀 공통 데이터 형식을 맡았습니다. 안전성 검수에서 반려된 원인을 고쳐 같은 날 승인받았습니다.</p>
<code>MCP</code> <code>FastAPI</code> <code>GitHub Actions</code>
</td>
<td width="50%" valign="top">
<a href="https://github.com/rlaghwo730/PoCat-project"><img src="card-pocat.png" alt="보험 약관에서 찾는 5가지 위반. 금지 표현, 과장 표현, 모호한 표현, 서로 모순, 필수 항목 누락"></a>
<h3><a href="https://github.com/rlaghwo730/PoCat-project">PoCaT</a></h3>
<b>5인 팀 · 2026.04–06 · 팀 최우수상</b>
<p>실손의료보험 약관 초안을 만들고 규정 위반을 찾습니다.</p>
<p>규정 검증 에이전트를 구현했고, 총괄 흐름의 초기 버전과 종료 조건을 작성했습니다. 기준이 분명한 항목은 규칙으로, 모호한 표현은 LLM으로 확인합니다.</p>
<code>LangGraph</code> <code>RAG</code> <code>asyncio</code>
</td>
</tr>
</table>

## 직접 구현하고 결정한 것

- **media-paper-review:** [단일 호출과 멀티에이전트 비교](https://github.com/KimJaewon22/media-paper-review/blob/main/docs/results/dev.md), [데이터 파이프라인](https://github.com/KimJaewon22/media-paper-review/blob/main/src/paper_agent/rag/corpus.py), [Airflow 실행 기록](https://github.com/KimJaewon22/media-paper-review/blob/main/docs/results/airflow_run.md)
- **환불지기:** [작업 흐름 구현](https://github.com/KimJaewon22/refund-keeper/blob/main/src/refundkeeper/graph/build.py), [평가 기록](https://github.com/KimJaewon22/refund-keeper/blob/main/docs/evaluation.md)
- **미룸선:** [기한·비용 계산 구현](https://github.com/KimJaewon22/waitline/pull/3), [안전성 검수 반려 대응](https://github.com/KimJaewon22/waitline/pull/21)
- **PoCaT:** [규정 검증 에이전트](https://github.com/rlaghwo730/PoCat-project/tree/main/compliance_agent), [규정 탐지기 5개를 동시에 실행하도록 바꾼 커밋](https://github.com/rlaghwo730/PoCat-project/commit/713b2dfe9185fd77e6b7a5326dc5d75c20017fe8)

구현과 코드 검토에는 Claude Code와 Codex를 활용합니다. 무엇을 넣고 뺄지는 테스트와 평가 결과를 보고 직접 정합니다.

## 수상·연구·자격

- **수상:** PoCaT 팀 최우수상 (Finance Track, AI빅데이터분석학회·뉴팀즈(주), 2026)<br>ERICA AI 커리어톤 BUILD 동상 (한양대학교 총장 명의, 2026)
- **연구:** 「자살예방 보도준칙 4.0 도입 전후 한국 언론 자살보도 언어의 변화: 공익 커뮤니케이션 메시지 침투 관점의 텍스트 마이닝 분석」<br>한국광고학회·한국광고홍보학회 공동 심포지엄 (2026.06), 3인 팀 제1저자
- **자격:** ADsP, SQLD

## 사용하는 기술

- **AI 서비스:** LangGraph, MCP, RAG(BM25 + 임베딩 결합 검색)
- **개발·테스트:** Python, FastAPI, pytest, GitHub Actions
- **데이터:** SQL, pandas, scikit-learn, Airflow, Kiwi(한국어 형태소 분석)

## 연락처

[hatee5503@naver.com](mailto:hatee5503@naver.com)
