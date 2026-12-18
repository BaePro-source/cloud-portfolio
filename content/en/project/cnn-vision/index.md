---
title: Real-Time Digit & Pose Recognition App
summary: Flutter camera app with a FastAPI server for MNIST CNN digit recognition, plus on-device pose detection
tags:
  - cv
  - deeplearning
  - web
date: 2026-03-12
external_link: https://github.com/BaePro-source/DIGIT_STREAM_CV_APP
---

## Real-Time Digit & Pose Recognition App

A Flutter mobile app that provides two computer vision features from live camera input.

### Features
- **Digit recognition (server)**: camera frame → FastAPI → OpenCV preprocessing → PyTorch MNIST CNN → real-time result
- **Pose detection (on-device)**: extracts body landmarks with Google ML Kit and renders a skeleton

### Tech Stack
Flutter, FastAPI, PyTorch, OpenCV, Google ML Kit
