---
title: 글루트 브릿지 멀티모달 동작 분석 (AAAI 2027)
summary: MediaPipe 관절 각도와 Optical Flow, Neural ODE를 결합한 운동 동작 품질 분류 연구
tags:
  - cv
  - deeplearning
  - ai
date: 2026-04-01
external_link: https://github.com/BaePro-source/MediaPipe_Glute-Bridge_Video_Analysis
---

## 글루트 브릿지 멀티모달 동작 분석

**AAAI 2027 채택** 논문 *Analyzing Multi-Modal Features for Glute Bridge Classification using Optical Flow, and Neural ODE*의 연구 코드입니다 (JBNU MACS).

### 내용
- MediaPipe Pose로 발목·고관절·무릎 각도를 프레임 단위로 추출하는 분석 파이프라인
- Dense/Sparse Optical Flow 영상 생성 및 스켈레톤 오버레이 시각화
- 각도 Transformer, Optical Flow ViT, Neural ODE, 그래프 ResNet34의 **5-branch 멀티모달 융합 모델**
- Logistic Regression, LSTM, ResNet, Transformer, PatchTST 비교 실험과 ablation
- Stratified 5-Fold Cross Validation으로 평가

### 기술 스택
Python, PyTorch, torchdiffeq, MediaPipe, OpenCV, scikit-learn
