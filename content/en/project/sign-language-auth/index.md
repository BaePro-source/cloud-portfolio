---
title: Sign-Language-Based Contactless Authentication
summary: Biometric authentication that verifies users from sign-language gestures with a Siamese Network (2-person team)
tags:
  - cv
  - deeplearning
  - web
date: 2026-03-24
---

## Sign-Language-Based Contactless Authentication

A web-based biometric system that authenticates users with hand gestures alone, no touch required. Team PRO (2 people), Mar–Jun 2026.

### My Role
**Frontend, infrastructure, and preprocessing pipeline**

### Highlights
- Real-time extraction of 21 hand landmarks with MediaPipe WASM in the browser
- Preprocessing into 24-frame × 131-dim features (normalized coordinates, finger curl, velocity, palm orientation, etc.)
- Siamese BiLSTM / Siamese Transformer trained with Triplet Loss, with side-by-side inference
- Google OAuth 2.0 + app-issued JWT (RS256) sessions unified with gesture verification
- Golden-fixture regression tests for preprocessing and Docker Compose deployment

### Tech Stack
React, Vite, MediaPipe, FastAPI, PyTorch, PostgreSQL, Docker
