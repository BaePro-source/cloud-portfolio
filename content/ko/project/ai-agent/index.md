---
title: 주식 투자 분석 멀티 에이전트
summary: 데이터 수집부터 분석, 리스크 관리, 투자 리포트까지 자동화한 멀티 에이전트 파이프라인 (로컬 LLM 감성 분석)
tags:
  - agent
  - ai
date: 2026-05-12
external_link: https://github.com/BaePro-source/Stock_invetment
---

## 주식 투자 분석 멀티 에이전트

한국(KRX)과 미국(NYSE/NASDAQ) 주식을 대상으로 장기 투자 분석 전 과정을 자동화하는 멀티 에이전트 시스템입니다.

### 에이전트 파이프라인
- **DataCollectionAgent**: pykrx, OpenDartReader, yfinance, 뉴스 API로 데이터 수집
- **PreprocessingPipeline**: IQR 이상치 제거 + 모멘텀·감성 일관성 기반 과열(hype) 필터
- **AnalysisAgent**: 펀더멘털(ROE, 부채비율, MOAT), 기술적 지표(SMA, RSI), **Ollama Llama 3.1 로컬 감성 분석**
- **RiskManagementAgent**: 점수 기반 포트폴리오 배분, 손절·트레일링 스탑, MDD·변동성·샤프 지수
- **DecisionExecutor**: 추천과 리밸런싱 신호를 담은 투자 리포트 생성

### 기술 스택
Python, Ollama (Llama 3.1 8B), pandas, pykrx, yfinance
