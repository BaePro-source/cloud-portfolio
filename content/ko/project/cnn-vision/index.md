---
title: 실시간 숫자·자세 인식 앱
summary: Flutter 카메라 앱과 FastAPI 서버를 연결한 MNIST CNN 숫자 인식 + 온디바이스 자세 인식
tags:
  - cv
  - deeplearning
  - web
date: 2026-03-12
external_link: https://github.com/BaePro-source/DIGIT_STREAM_CV_APP
---

## 실시간 숫자·자세 인식 앱

Flutter 모바일 앱의 카메라 입력으로 두 가지 컴퓨터 비전 기능을 제공하는 프로젝트입니다.

### 주요 기능
- **숫자 인식 (서버)**: 카메라 프레임 → FastAPI → OpenCV 전처리 → PyTorch MNIST CNN 추론 → 실시간 결과 표시
- **자세 인식 (온디바이스)**: Google ML Kit로 관절 랜드마크를 추출해 스켈레톤으로 시각화

### 기술 스택
Flutter, FastAPI, PyTorch, OpenCV, Google ML Kit
