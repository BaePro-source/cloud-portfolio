---
title: 환율 대시보드
summary: 한국수출입은행 환율 API를 수집·저장하고 시각화하는 FastAPI + Streamlit 대시보드
tags:
  - web
  - data
date: 2026-03-25
external_link: https://github.com/BaePro-source/OSS_Exchange-Rate
---

## 환율 대시보드

한국수출입은행 환율 데이터를 기반으로 한 풀스택 대시보드입니다.

### 주요 기능
- 외부 환율 API 동기화와 기간 단위 백필 적재
- 회원 인증 REST API (FastAPI, SQLAlchemy, SQLite)
- Streamlit으로 최신 환율, 통화별 히스토리 차트, 지도 시각화

### 기술 스택
FastAPI, SQLAlchemy, SQLite, Streamlit, uv
