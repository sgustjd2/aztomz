---
title: "Your Automation Is Overthinking It — Chibi Vikram & Kevin Bernstein, UiPath"
videoId: L7hEflQAQeg
url: https://www.youtube.com/watch?v=L7hEflQAQeg
channel: "AI Engineer"
publishedAt: 2026-12-02
summarizedAt: 2026-12-02
model: gemini-2.5-flash
---

# Your Automation Is Overthinking It — Chibi Vikram & Kevin Bernstein, UiPath

🔗 https://youtu.be/L7hEflQAQeg · 📅 2026-12-02 · 🎙 AI Engineer

## 한 줄 요약
에이전트 중심 자동화에서 결정론적 제어와 LLM을 결합한 지능형 프로세스 오케스트레이션(UiPath Maestro Flow)과 Jev 활용 패턴(토너먼트 전략 등)을 통해 속도와 비용 효율성을 대폭 개선할 수 있습니다.

## 발표자·소속
- **Chibi Vikram** / 엔지니어, UiPath
- **Kevin Bernstein** / 솔루션 아키텍트, UiPath

## 핵심 주장
- **전통 소프트웨어와 에이전트의 절충안**: 완전한 결정론적 RPA와 복잡한 단일 에이전트(Just-in-Time 소프트웨어) 사이에서 결정론적 제어 흐름과 LLM의 인지적 판단을 결합한 에이전틱 프로세스 오케스트레이션이 필요합니다.
- **Jev의 효율성과 역할**: Jev는 결정론적 케이스와 에이전트 케이스 사이에서 매우 빠르고 지능적인 판단을 수행하는 훌륭한 폰데레이셔널(foundation) 도구 역할을 합니다.
- **검색 증강(RAG)의 리랭킹 최적화**: 단순히 LLM을 호출하는 것보다 '토너먼트 전략' 같은 다단계 경쟁 구도를 적용할 때 검색 정확도(NDCG 등)와 처리 속도 측면에서 훨씬 우수한 결과를 얻을 수 있습니다.
- **이메일 분류 마이닝 자동화**: 대규모 이메일 분류 작업에서 LLM으로 초기 후보 카테고리를 도출한 뒤 Jev로 전체 데이터를 반복 처리하고 버킷을 최적화하면, LLM 단독 호출 대비 속도와 비용 면에서 엄청난 효율을 거둘 수 있습니다.

## 세부 내용
UiPath의 Chibi Vikram과 Kevin Bernstein은 발표에서 자동화 시스템이 지나치게 복잡해지는(overthinking) 문제를 지적하며, UiPath Maestro Flow를 통한 에이전트·로봇·사람의 협업 모델을 소개했습니다.

먼저 Kevin Bernstein은 **계정 사기 분석(Account Fraud Analysis) 데모**를 시연했습니다. 48,000달러의 의심스러운 와이어 전송 건이 발생했을 때, 시스템 1 에이전트(Jev)가 최근 60건의 거래를 병렬로 빠르게(수 프락션 초 내에) 스캔하여 사기 여부를 판단하고, 더 심층적인 조사가 필요할 경우 시스템 2 에이전트가 은행 API를 호출해 상세 증거(예: 페이가 스마트폰으로 새 계정을 만든 시간 등)를 수집하여 최종 판단을 내리는 흐름을 보여주었습니다. 이를 통해 기존 LLM 호출 방식보다 50배 빠르고 7.1배 저렴하게 처리할 수 있음을 입증했습니다.

이어서 Chibi Vikram은 RAG(Retrieval-Augmented Generation) 시스템에서의 **리랭킹(Reranking) 패턴** 개선 과정을 설명했습니다. 단일 LLM 호출이나 단순 포인트와이즈 방식보다, 수많은 청크들이 토너먼트처럼 조를 이루어 서로 경쟁하여 승자를 가리는 '토너먼트 전략(Tournament Strategy)'을 적용했을 때 NDCG 점수(0.889)가 가장 높게 나타났으며, 수천 건의 Jev 호출을 병렬로 처리해도 1초 미만의 지연 시간(latency)을 유지할 수 있음을 공유했습니다.

또한 **이메일 분류 및 마이닝** 사례에서는, 수백만 건의 지원 이메일을 카테고리별로 분류할 때 처음에 LLM으로 15개의 후보 카테고리를 정의한 후, Jev를 이용해 전체 이메일을 반복 분류하여 오버피팅되거나 비어 있는 버킷을 최적화하는 방식을 소개했습니다. 이 과정을 거치면 이후 새로운 이메일이 들어올 때 복잡한 LLM 없이 Jev만으로 빠르고 정확하게 분류를 수행할 수 있어, LLM 단독 사용 대비 24배 빠르고 4.4배 저렴한 처리 비용을 달성했습니다.

## 인상적인 대목
- "Jev is a building block that we can adjust, and we have to find these new strategies where we would be able to apply this building block." (Jev는 우리가 조정할 수 있는 빌딩 블록이며, 이 빌딩 블록을 적용할 수 있는 새로운 전략을 찾아야 합니다.)

## 실무 적용 포인트
- **결정론과 LLM의 조화**: 제어 흐름 전체를 에이전트에 맡기기보다, 명확한 결정 포인트에는 결정론적 로직을 두고 인지적 판단이 필요한 부분만 LLM/Jev를 배치하세요.
- **검색 리랭킹에 토너먼트 전략 도입**: RAG 파이프라인에서 컨텍스트 청크를 필터링할 때 단순히 하나의 모델에 의존하기보다, 다단계 경쟁(토너먼트) 방식을 적용해 정확도를 높이세요.
- **반복 분류 작업의 단계적 분리**: 대규모 비정형 데이터(이메일 등) 분류 시 초기 카테고리 정의에만 대형 모델을 쓰고, 이후 정제된 카테고리 매칭에는 가볍고 빠른 모델(Jev 등)을 활용해 비용과 속도를 최적화하세요.
