---
title: 수어 기반 비접촉 인증 시스템
summary: 카메라 앞 수어 제스처로 본인 여부를 판별하는 Siamese Network 기반 생체 인증 서비스 (2인 팀)
tags:
  - cv
  - deeplearning
  - web
date: 2026-03-24
---

## 수어 기반 비접촉 인증 시스템

터치 없이 손 제스처만으로 사용자를 인증하는 웹 기반 생체 인증 시스템입니다. 팀 PRO (2인), 2026.03 ~ 2026.06.

### 담당 역할
**프론트엔드, 인프라, 전처리 파이프라인**

### 주요 내용
- 브라우저 MediaPipe WASM으로 손 랜드마크 21개를 실시간 추출
- 24프레임 × 131차원 특징(정규화 좌표, 손가락 굽힘, 속도, 손바닥 방향 등) 전처리
- Siamese BiLSTM / Siamese Transformer를 Triplet Loss로 학습, 두 모델 동시 추론·비교
- Google OAuth 2.0 + 앱 전용 JWT(RS256) 세션과 제스처 인증을 하나의 흐름으로 통합
- 전처리 회귀 테스트(golden fixture)와 Docker Compose 배포 구성

### 기술 스택
React, Vite, MediaPipe, FastAPI, PyTorch, PostgreSQL, Docker
