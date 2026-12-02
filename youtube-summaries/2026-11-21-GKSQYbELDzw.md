---
title: "What Runs Where? Local AI in Production — Ahmad Osman, Osmantic"
videoId: GKSQYbELDzw
url: https://www.youtube.com/watch?v=GKSQYbELDzw
channel: "AI Engineer"
publishedAt: 2026-11-21
summarizedAt: 2026-12-02
model: gemini-2.5-flash
---

# What Runs Where? Local AI in Production — Ahmad Osman, Osmantic

🔗 https://youtu.be/GKSQYbELDzw · 📅 2026-11-21 · 🎙 AI Engineer

## 한 줄 요약
오픈소스 AI는 인프라 최적화 문제이며, 로컬 AI는 UX 문제이므로 하드웨어·엔진·작업 특성에 맞춘 최적화가 필수적입니다.

## 발표자·소속
- 발표자: Ahmad M. Osman
- 소속: Osmantic (CEO & Founder)

## 핵심 주장
- **오픈소스 AI와 로컬 AI의 본질 차이**: 오픈소스 AI는 인프라 최적화의 문제인 반면, 로컬 AI는 사용자 경험(Setup, Responsiveness, Reliability, Fits the task)의 문제입니다.
- **소형·특화 모델의 부상**: 1~2B 파라미터 수준의 소형 특화 모델이 향후 주를 이루며, 굳이 대형 프론티어 모델을 모든 단계에 쓸 필요가 없습니다.
- **하드웨어 대역폭과 병목**: 디코딩 단계에서는 메모리 대역폭이, 프리필 단계에서는 연산 능력이 병목이 되며, 하드웨어 선택과 추론 엔진 최적화가 성능을 좌우합니다.

## 세부 내용
발표는 로컬 AI의 현주소와 하드웨어·엔진 선택의 중요성을 다룹니다. 영상에서는 RTX Spark, DGX Spark, 맥북(M5 Ultra 등)에서의 Qwen 모델 실행 결과와 다양한 벤치마크(Artificial Analysis Intelligence Index 등)를 비교합니다. 

특히 4비트 양자화(PTQ, QAT, QAD, Unsloth Dynamic)와 커널 최적화(Liger, FlashAttention, vLLM, SGLang, TRT-LLM)가 어떻게 메모리 사용량을 줄이고 속도를 높이는지 설명합니다. 

또한 에이전트 워크플로우에서 파일 읽기/쓰기, 셸 실행, 디버깅 등 반복 작업에는 소형 모델과 효율적인 엔진 조합이 클라우드 비용을 획기적으로 절감할 수 있음을 강조합니다.

## 인상적인 대목
- "오픈소스 AI는 인프라 최적화 문제다. 로컬 AI는 사용자 경험 문제다."

## 실무 적용 포인트
- **하드웨어 구매 전 프로파일링**: 토큰당 시간, 동시성, 작업 정확도 등 4가지 지표를 본인의 실제 프롬프트와 하드웨어에서 측정해야 합니다.
- **작업별 모델 분리**: 복잡한 추론에는 프론티어 모델을, 단순 분류나 반복 작업에는 소형·특화 모델을 배치합니다.
- **엔진과 양자화 매칭**: 모델과 하드웨어에 맞는 추론 엔진(vLLM, llama.cpp, ExLlamaV3 등)과 양자화 레시피를 일치시켜야 합니다.
