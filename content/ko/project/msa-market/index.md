---
title: MSA 기반 중고거래 플랫폼
summary: Spring Cloud Gateway와 7개 마이크로서비스, GPT-4o 기반 AI 서비스 4종을 갖춘 중고거래 플랫폼
tags:
  - web
  - agent
date: 2026-04-24
external_link: https://github.com/BaePro-source/OSS_MSA_Role
---

## MSA 기반 중고거래 플랫폼

Spring Boot + FastAPI + Vue 3으로 구성한 마이크로서비스 아키텍처 프로젝트입니다.

### 주요 내용
- Spring Cloud Gateway에서 JWT 검증 후 인증·상품·채팅·리뷰·거래이력·관리자 서비스로 라우팅
- Redis 기반 Refresh Token, WebSocket(STOMP) 실시간 채팅
- FastAPI + GPT-4o로 **상품 추천, 신뢰도 평가, 리뷰 작성 보조, 정책 검증** AI 서비스 구현
- Docker Compose, nginx로 전체 서비스 구성

### 기술 스택
Spring Boot, Spring Cloud Gateway, FastAPI, OpenAI GPT-4o, Vue 3, Redis, Docker
