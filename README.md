# Digital-Asset-Integration-in-Global-Financial-Cycles-A-Regime-Switching-Perspective
### A Regime-Switching Perspective

This repository contains the code, data workflow, and analysis for the project **“Digital Asset Integration in Global Financial Cycles”**, which examines how cryptocurrencies interact with traditional financial assets across different market regimes using machine-learning and econometric techniques.

---

## 📌 Project Overview

Cryptocurrencies such as **Bitcoin (BTC)** and **Ethereum (ETH)** have transitioned from niche assets to instruments increasingly integrated with global financial markets. This project investigates **when and how crypto assets behave independently versus in tandem with traditional markets**, and the implications for diversification, risk management, and portfolio construction.

Using daily data from **2017–2025**, we identify latent market regimes and analyze regime-specific behavior of crypto, equities, and gold.

---

## 🎯 Key Objectives

- Detect **bull, bear, and stable market regimes** using machine-learning models  
- Quantify **regime-dependent correlations, volatility, returns, and Sharpe ratios**  
- Examine **lead–lag relationships** between crypto and traditional assets  
- Evaluate whether crypto behaves as a **safe haven or a risk-on asset**  
- Construct **regime-aware portfolios** and compare them with static strategies  

---

## 🧠 Methodology

### 1. Data & Feature Engineering
- Daily price data for:
  - **Cryptocurrencies:** Bitcoin (BTC), Ethereum (ETH)  
  - **Equities:** S&P 500, NASDAQ  
  - **Commodities:** Gold (XAU/USD), Crude Oil  
  - **Macro Indicators:** VIX, U.S. 10-Year Treasury Yield  
- Log returns and **20-day rolling volatility**
- Calendar alignment and feature standardization (z-scores)

### 2. Regime Detection
- **Hidden Markov Model (HMM)** with Gaussian emissions  
  - 3 latent states: *Bull, Stable, Bear*
- **K-Means Clustering (K=3)** as robustness validation
- Model selection via BIC and economic interpretability

### 3. Regime-Wise Analysis
- Annualized returns, volatility, Sharpe ratios
- Correlation matrices and beta estimates
- Maximum drawdowns
- Macro-regime association (VIX, yields)

### 4. Lead–Lag Dynamics
- Cross-correlation analysis
- **Granger causality tests** at multiple horizons (weekly, biweekly, monthly)

### 5. Portfolio Optimization
- Mean–variance optimization
- Regime-specific risk-free rates (U.S. 10-Year Treasury)
- Comparison of **static vs regime-aware allocation strategies**

---

## 📊 Key Findings

- Crypto–equity correlations are **low in calm periods** but **spike sharply during bear markets**
- Post-2020 data reveals a **structural break**, with crypto behaving as a **high-beta risk-on asset**
- **Bitcoin often leads equities**, indicating early information transmission
- **Gold remains the most reliable diversifier**, especially in bear regimes
- Regime-aware portfolios:
  - Improve Sharpe ratios
  - Reduce maximum drawdowns
  - Outperform static allocations on a risk-adjusted basis

---

## 📁 Repository Structure
- FIN_591_Final_Code.ipynb # Main analysis notebook
- FIN_591_Final_Presentation.pdf
- Project_Paper_Final.pdf # Full academic paper
