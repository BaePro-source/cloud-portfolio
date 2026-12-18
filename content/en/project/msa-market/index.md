---
title: MSA-Based Second-Hand Marketplace
summary: Marketplace with Spring Cloud Gateway, 7 microservices, and 4 GPT-4o-powered AI services
tags:
  - web
  - agent
date: 2026-04-24
external_link: https://github.com/BaePro-source/OSS_MSA_Role
---

## MSA-Based Second-Hand Marketplace

A microservice architecture project built with Spring Boot, FastAPI, and Vue 3.

### Highlights
- Spring Cloud Gateway validates JWTs and routes to auth, product, chat, review, trade-history, and admin services
- Redis-backed refresh tokens and real-time chat over WebSocket (STOMP)
- FastAPI + GPT-4o AI services for **recommendation, trust scoring, review writing, and policy validation**
- Whole stack composed with Docker Compose and nginx

### Tech Stack
Spring Boot, Spring Cloud Gateway, FastAPI, OpenAI GPT-4o, Vue 3, Redis, Docker
