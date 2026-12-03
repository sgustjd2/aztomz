---
title: "From Filesystems to Databases — Joe Zein, Soal Labs"
videoId: EQHbmhPT4oY
url: https://www.youtube.com/watch?v=EQHbmhPT4oY
channel: "AI Engineer"
publishedAt: 2026-12-03
summarizedAt: 2026-12-03
model: gemini-2.5-flash
---

# From Filesystems to Databases — Joe Zein, Soal Labs

🔗 https://youtu.be/EQHbmhPT4oY · 📅 2026-12-03 · 🎙 AI Engineer

## 한 줄 요약
사모펀드의 20년 치 비정조화된 폴더(파일시스템) 데이터를 AI 에이전트가 활용할 수 있는 데이터베이스와 시스템 오브 레코드로 전환하는 파이프라인 구축 방법론.

## 발표자·소속
Joe Zein, Soal Labs 공동 창업자

## 핵심 주장
- **컨텍스트의 중요성**: 하네스, 모델, 툴, 스킬은 모두 상품화되어 렌트할 수 있지만, '컨텍스트'(기업의 레코드, 관계, 과거 의사결정)만큼은 렌트할 수 없는 유일한 차별화 요소다.
- **기존 방법의 한계**: RAG와 MCP는 검색과 실시간 접근에 강점이 있으나, 프라이빗 에퀴티(PE)와 같이 분산되고 비어 있는 시스템에서는 다중 조인 문제와 높은 토큰 소모 등 한계가 명확하다.
- **시스템 오브 레코드(SoR)**: 문서가 도착하는 즉시 구조화하여 단일 데이터베이스(예: PostgreSQL)에 저장함으로써, AI 에이전트가 단일 소스 오브 트루스(Single Source of Truth)를 조회하도록 해야 한다.
- **비용 효율적 파이프라인**: 8단계 파이프라인을 거치며 가장 저렴하고 비용 효율적인 방법(메타데이터, CPU 기반 도구 등)을 먼저 사용하고, 비용이 큰 LLM 호출은 필요한 경우에만 에스컬레이트한다.

## 세부 내용
- **도입부와 소속 소개**: Soal Labs는 프라이빗 에퀴티(PE)를 위한 데이터 및 AI 컨설팅 회사로, 20B$~100B$+ 규모의 펀드들과 일하며 데이터 인프라와 온톨로지, AI 워크플로우를 구축하고 있다.
- **컨텍스트 스택의 구조**: 컨텍스트는 '파생된 지식(판단, 프로세스, 선호도)', '시스템 오브 레코드(사실 및 관계: 사람, 계정, 딜, 산업, 지표)', '로우(Raw) 증거(파일, 이메일, 트랜스크립트)'의 3티어로 구성된다. 파이프라인은 로우 증거에서 팩트를 추출하고 해결하여 중간 티어인 SoR을 만든다.
- **8단계 파이프라인 (The Pipeline)**:
  1. **Crawl**: 파일시스템 메타데이터(확장명, 페이지 수, 수정일 등)를 수집. (비용 0)
  2. **Dedupe**: Hashlib을 사용한 정확한 중복 제거(25~35% 제거), MinHash를 사용한 유사 중복(Superseeded versions) 제거(25~40% 제거).
  3. **Classify**: 파일 경로 및 확장명 규칙을 기반으로 불필요한 파일(바이너리, 로고 등)을 제외하고, 대상을 분류.
  4. **Parse**: PyMuPDF 등으로 페이지별 텍스트 추출, 스캔본은 OCR 처리, 표/차트는 VLM(Claude, Qwen 등) 활용.
  5. **Extract**: Pydantic 스키마를 활용해 필드를 추출하며, Map → Tag → Small Model(Zero-shot) → Schema 순서의 추출 카스케이드 적용.
  6. **Resolve (Entity Resolution)**: Coreference(대명사 해결) → Normalize(정규화) → Block(블로킹) → Score(점수화, Splink 라이브러리 활용) → Cluster(Leiden 알고리즘) 과정을 거쳐 수십 년 간의 멘션을 단일 레코드로 병합.
  7. **Load**: PostgreSQL에 관계형 및 그래프 형태로 저장.
  8. **Serve**: MCP(Model Context Protocol) 서버를 통해 에이전트에 노출.
- **엔티티 레졸루션 상세**: Goldman Sachs와 비연관 자회사(Vertex, Fund III 등) 간의 모호성을 해결하기 위해 Coref, Normalize(접미사 제거), Block(정확한 키 및 PG-TRGM 기반 문자열 유사도), Splink를 활용한 기댓값 최대화 알고리즘으로 레이블드 훈련 세트 없이 매칭 확률을 계산한다.
- **관계형 vs 그래프**: 데이터는 PostgreSQL에 관계형(트랜잭션, 행 수준 보안)으로 저장하고, 고차원 그래프 연산이 필요할 때는 메모리 내에서 `NetworkX`나 `igraph`로 투영한 뒤 결과를 다시 행으로 기록한다.
- **하네스와 운영 루프**: 에이전트 루프와 스킬, MCP 서버는 렌트 및 구축되어 있으며, 백필(Backfill), 야간 배치(Nightly batch), 인테이크 UI(Intake UI), 학습 및 수정(Learnings & corrections)의 4가지 입력으로 구성된 신뢰성 라우터와 휴먼 인 더 루프(HITL) UI를 통해 시스템을 최신 상태로 유지한다.

## 인상적인 대목
- "Models get smarter for everyone. Your context gets smarter *only for you*." (모델은 모두를 위해 똑똑해지지만, 당신의 컨텍스트는 오직 당신만을 위해 똑똑해진다.)

## 실무 적용 포인트
- **비용 최적화 카스케이드**: 추출 과정에서 처음부터 비싼 LLM을 쓰지 말고, 메타데이터 → 파서 → CPU 기반 도구 → 소형 모델 순서로 비용 효율적인 단계를 거치도록 설계한다.
- **비감독 엔티티 레졸루션**: 레이블드 훈련 데이터가 부족할 때 Splink와 같은 오픈소스 라이브러리를 활용해 기대값 최대화(Expectation Maximization) 방식으로 레코드 매칭을 구현한다.
- **인간 개입(HITL) 통합**: 모든 쓰기 작업(Write)에는 휴먼 인 더 루프 UI를 두어 에이전트의 제안을 사람이 확인하고 확정하는 거버넌스 체계를 구축한다.
- **단일 소스 오브 트루스**: AI 에이전트가 파일시스템을 직접 헤매게 하지 말고, 정제된 단일 데이터베이스(PostgreSQL) 기반의 시스템 오브 레코드를 구축해 쿼리하도록 만든다.
