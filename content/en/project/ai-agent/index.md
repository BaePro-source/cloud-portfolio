---
title: Multi-Agent Stock Investment Analysis
summary: Multi-agent pipeline automating data collection, analysis, risk management, and reporting, with local LLM sentiment analysis
tags:
  - agent
  - ai
date: 2026-05-12
external_link: https://github.com/BaePro-source/Stock_invetment
---

## Multi-Agent Stock Investment Analysis

A multi-agent system that automates the full long-term equity research pipeline for Korean (KRX) and US (NYSE/NASDAQ) markets.

### Agent Pipeline
- **DataCollectionAgent**: collects data via pykrx, OpenDartReader, yfinance, and news APIs
- **PreprocessingPipeline**: IQR outlier removal + hype filter based on momentum/sentiment consistency
- **AnalysisAgent**: fundamentals (ROE, debt ratio, MOAT proxy), technicals (SMA, RSI), and **local sentiment analysis with Ollama Llama 3.1**
- **RiskManagementAgent**: score-based allocation, stop-loss and trailing stop, MDD/volatility/Sharpe
- **DecisionExecutor**: generates an investment report with recommendations and rebalancing signals

### Tech Stack
Python, Ollama (Llama 3.1 8B), pandas, pykrx, yfinance
