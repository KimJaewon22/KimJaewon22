<picture>
  <source media="(prefers-color-scheme: dark)" srcset="banner-dark.png">
  <img src="banner-light.png" alt="AI의 답을 원본과 대조합니다. 환불지기, media-paper-review, 미룸선에서 오류를 찾아 고친 예시 세 가지">
</picture>

AI 서비스를 만들고, 어떤 조건에서 틀리는지 찾아 테스트로 남깁니다.
금액처럼 틀리면 안 되는 계산은 AI가 아닌 코드에 맡깁니다. 구현에는 Claude Code와 Codex를 함께 씁니다.

## 프로젝트

### [환불지기](https://github.com/KimJaewon22/refund-keeper) · 개인

계약서와 영수증을 AI가 읽고, 환급액은 코드가 계산하는 서비스입니다.
가상 사례 30건을 세 번씩 실행해 AI가 멈춰야 할 때 금액을 확정한 6회를 찾았습니다. 테스트를 통과한 뒤에도 실제 모델로 다시 실행해, 남아 있던 날짜 인식 오류를 고쳤습니다.

### [미룸선](https://github.com/KimJaewon22/waitline) · 4인 팀 팀장

일행의 답을 어디까지 기다려도 되는지, 예약의 취소·변경 기한으로 계산해 알려 주는 에이전트입니다.
기한·비용 계산과 팀 공통 데이터 형식을 맡았습니다. 안전성 검수에서 지적받은 도구 노출은 자동 테스트로 막았습니다.

### [PoCaT](https://github.com/rlaghwo730/PoCat-project) · 5인 팀 · 팀 최우수상

실손의료보험 약관 초안을 만들고 규정을 검토하는 시스템입니다.
규정 검증을 맡아 금지 표현, 모호한 표현, 필수 항목 누락 등을 찾는 부분을 만들었습니다.

### [media-paper-review](https://github.com/KimJaewon22/media-paper-review) · 개인

미디어 논문을 투고 전에 점검하는 로컬 웹 도구입니다. 모든 지적에 원문 인용을 요구하고, 인용문이 실제로 있는지 코드로 확인합니다.
직접 비교해 보니 멀티에이전트가 단일 호출보다 낫다는 근거를 얻지 못했고, 이후 기본값을 단순한 구조로 바꿨습니다.

## 사용하는 도구

- **AI 서비스:** LangGraph, MCP, RAG(BM25 + 임베딩 결합 검색), Claude Code, Codex
- **개발·테스트:** Python, FastAPI, pytest, GitHub Actions
- **데이터 분석:** SQL, pandas, scikit-learn, 한국어 텍스트 분석(Kiwi)
- **자격증:** ADsP, SQLD
