---
title: "The New Job of the Data Team Is Providing Context to AI — George Fraser, Fivetran"
videoId: sMkeP2FQWbc
url: https://www.youtube.com/watch?v=sMkeP2FQWbc
channel: "AI Engineer"
publishedAt: 2026-12-01
summarizedAt: 2026-12-02
model: gemini-2.5-flash
---

# The New Job of the Data Team Is Providing Context to AI — George Fraser, Fivetran

🔗 https://youtu.be/sMkeP2FQWbc · 📅 2026-12-01 · 🎙 AI Engineer

## 한 줄 요약
AI 시대 데이터 팀의 새로운 역할은 비즈니스 인텔리전스 대시보드 제작을 넘어, AI 에이전트가 정확한 판단을 내릴 수 있도록 신뢰할 수 있는 데이터와 문맥(Context)을 제공하는 것입니다.

## 발표자·소속
- 발표자: George Fraser (조지 프레이저)
- 소속: Fivetran + dbt Labs (CEO)

## 핵심 주장
- AI 에이전트는 SQL 쿼리 작성이나 차트 제작 같은 기존 데이터 팀의 업무를 대체할 수 있지만, 데이터에 담긴 의미와 비즈니스 맥락을 이해하는 데는 한계가 있습니다.
- 대시보드 중심의 비즈니스 인텔리전스(BI) 시대는 저물고, AI가 언제든 참조할 수 있는 데이터 웨어하우스 기반의 '문맥 제공'이 핵심 과제로 떠올랐습니다.
- MCP(Model Context Protocol) 서버를 개별 앱마다 연결하는 안티패턴은 데이터의 파편화와 쿼리 언어의 한계 때문에 실무에서 실패하기 쉽습니다.
- 이미 기업들이 수년 동안 BI를 위해 구축해 온 데이터 웨어하우스와 데이터 스택이 AI 에이전트에게도 가장 신뢰할 수 있는 소스가 됩니다.

## 세부 내용
발표자는 5년 전 메이븐(Fivetran)과 dbt Labs의 합병 이후 데이터 이동 및 변환을 지원해 온 경험을 바탕으로, AI 시대 데이터 팀의 역할 변화를 설명합니다. AI 에이전트는 영업 책임자의 "파이프라인 전환율 개선을 위한 3가지 아이디어를 줘" 같은 개방형 질문에 답할 수 있어야 하지만, 이를 위해서는 단순한 툴 연결이 아니라 데이터의 맥락이 필요합니다.

램프(Ramp), 스트라이프(Stripe), 도어대시(DoorDash) 같은 테크 기업들은 이미 웨어하우스에 저장된 정형·비정형 데이터를 바탕으로 'Ramp Research', 'Stripe Kai', 'DoorDash Vera' 같은 사내 AI 에이전트를 구축해 활용하고 있습니다. 반면 개별 SaaS 앱마다 MCP 서버를 붙이는 방식은 데이터가 지저분하고 쿼리 언어(SOQL, JQL 등)가 파편화되어 있어 서로 다른 소스 간 조인이 불가능하다는 치명적인 한계가 있습니다.

발표자는 Fivetran과 BigQuery, dbt, 그리고 Gemini Enterprise를 활용한 F1 데이터셋 데모를 통해 모범 사례를 시연합니다. F1 API와 공식 웹사이트의 규칙·글로벌·프레스 컨퍼런스 트랜스크립트(비정형 데이터)를 Fivetran 커넥터로 수집한 뒤, dbt를 통해 데이터 웨어하우스 내에서 정규화 및 증분 벡터화(임베딩)를 수행합니다. 데이터베이스 내에 `AGENTS` 스키마(root, dbt_tables, dbt_columns, dbt_joins)를 구성해 데이터베이스 메타데이터를 에이전트가 이해할 수 있는 지도 역할을 하도록 만들었습니다. 

실제 데모 과정에서 Gemini 기반의 F1 분석가 에이전트는 "2025년 가장 기량이 향상된 드라이버는 누구인가?"와 같은 복잡한 질문에 대해 리서치, 쿼리 작성, 조인 수행을 거쳐 랜스 스트롤(Lance Stroll)과 찰스 르클레르(Charles Leclerc) 같은 정답을 도출해 냈습니다.

## 인상적인 대목
- "비즈니스 인텔리전스는 죽었다. 문맥이여 영원하라!"
- "데이터베이스는 기억만 할 수 있고, 에이전트는 기억하지 못하지만 이해할 수 있습니다. 둘은 완벽한 짝꿍입니다."

## 실무 적용 포인트
- AI 에이전트에게 개별 앱의 MCP 서버를 직접 연결하기보다, 기업의 데이터 웨어하우스(데이터 스택)를 단일 진실의 공급원(Single Source of Truth)으로 활용하세요.
- 데이터베이스 메타데이터(스키마, 컬럼 설명, 조인 관계)를 별도 스키마(예: `AGENTS` 스키마)로 구조화하여 AI 에이전트에게 데이터의 지도를 제공하세요.
- 비정형 데이터(문서, 트랜스크립트 등)를 별도의 벡터 디비가 아닌 기존 데이터 웨어하우스 내에서 텍스트 컬럼과 임베딩 인덱스로 함께 관리하세요.
