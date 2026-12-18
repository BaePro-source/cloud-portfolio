---
title: Glute Bridge Multimodal Motion Analysis (AAAI 2027)
summary: Exercise quality classification combining MediaPipe joint angles, Optical Flow, and Neural ODE
tags:
  - cv
  - deeplearning
  - ai
date: 2026-04-01
external_link: https://github.com/BaePro-source/MediaPipe_Glute-Bridge_Video_Analysis
---

## Glute Bridge Multimodal Motion Analysis

Research code for *Analyzing Multi-Modal Features for Glute Bridge Classification using Optical Flow, and Neural ODE*, **accepted to AAAI 2027** (JBNU MACS).

### Highlights
- Pipeline that extracts ankle, hip, and knee angles frame by frame with MediaPipe Pose
- Dense/sparse Optical Flow video generation and skeleton overlay visualization
- **5-branch multimodal fusion model**: angle Transformer, Optical Flow ViTs, Neural ODE, and graph ResNet34
- Baselines and ablations: Logistic Regression, LSTM, ResNet, Transformer, PatchTST
- Evaluated with Stratified 5-Fold Cross Validation

### Tech Stack
Python, PyTorch, torchdiffeq, MediaPipe, OpenCV, scikit-learn
