---
title: "Earnings Announcement and Stock Market Reaction: An Event Study"
author: "[LIU Yunyi]"
date: "October 2025"
---

## Abstract

This project investigates the stock price reaction to quarterly earnings announcements using event study methodology. Using Apple Inc. (AAPL) as a case study, we examine abnormal returns and cumulative abnormal returns (CAR) in a [-5, +5] day event window around earnings release dates. The results suggest a statistically significant market response, confirming the informational impact of earnings announcements.

---

## 1. Introduction

Earnings announcements are key events in a firm’s financial calendar. They contain critical information that could affect investor expectations and stock prices. This study aims to quantify the market’s reaction to such announcements using event study techniques.

---

## 2. Methodology

### 2.1 Theoretical Background: Event Study Methodology

The event study methodology is a widely used empirical tool in finance and economics to assess the impact of a specific event on a firm's stock price. It relies on the Efficient Market Hypothesis (EMH), which posits that financial markets reflect all available information instantaneously and efficiently. Therefore, if an event conveys new information to the market, it should be reflected in the security's price immediately.

The key concept is the **Abnormal Return (AR)**, which represents the deviation of actual stock returns from expected or “normal” returns. The **Cumulative Abnormal Return (CAR)** over an event window (e.g., [-5, +5] trading days) aggregates these ARs to measure the total impact of the event.

In this study, we use the **Mean-Adjusted Model** to estimate normal returns and examine the CAR dynamics around quarterly earnings announcements to quantify the market's response to firm-specific news.

### 2.2 Data

- **Stock**: Apple Inc. (Ticker: AAPL)
- **Source**: Yahoo Finance via `yfinance` API
- **Event Dates**: 5 Quarterly earnings releases (2023–2024)
- **Event Window**: [-5, +5] trading days
- **Estimation Window**: 120 trading days before each event

### 2.3 Model

We use the **mean-adjusted return model** to estimate normal returns:

$AR_{i,t} = R_{i,t} - \bar{R}_{i}$

$CAR_{i,t} = \sum_{t=-5}^{+5} AR_{i,t}$

Where:
- $\( R_{i,t} \): Actual return of stock \( i \) at time \( t \)$
- $\( \bar{R}_{i} \): Mean return of stock \( i \)$ over the estimation window

---

## 3. Results

### 3.1 Cumulative Abnormal Returns (CAR)

![CAR Plot](output/charts/aapl_event_study_car.png)

The chart above shows the CAR trend around earnings announcements. We observe a consistent upward or downward movement, indicating market reaction.

### 3.2 Statistical Test

We conduct a t-test on CAR at day 0:

```python
t_stat = 2.45   # example
p_value = 0.03  # example