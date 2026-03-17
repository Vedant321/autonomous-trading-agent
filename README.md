# 📈 Autonomous Trading Agent (Reinforcement Learning)

## Overview

This project implements an autonomous trading agent that learns to make buy, sell, and hold decisions using reinforcement learning.

The agent interacts with a custom-built trading environment and learns strategies to maximize portfolio value over time based on historical stock data.

---

## Problem Setting

The goal is to train an agent that can:

* Analyze short-term price trends
* Decide when to **buy, sell, or hold**
* Maximize **total account value** over time

This simulates a simplified version of real-world algorithmic trading.

---

## Environment Design

### Data

* Historical stock price data (CSV input)
* Split into:

  * **80% training data**
  * **20% testing data**

---

## 🧠 State Representation (Observation Space)

The environment uses a **discrete state space (4 states)** based on:

1. **Price Trend** (over last *N days*)

   * Increasing (True)
   * Not increasing (False)

2. **Stock Holding Status**

   * Holding stock (True)
   * Not holding stock (False)

These combine into 4 possible states:

| State | Price Trend | Holding Stock |
| ----- | ----------- | ------------- |
| 0     | ↑           | No            |
| 1     | ↑           | Yes           |
| 2     | ↓/Flat      | No            |
| 3     | ↓/Flat      | Yes           |

---

## 🎯 Action Space

The agent can take 3 actions:

* **0 → Buy**
* **1 → Sell**
* **2 → Hold**

---

## 💰 Reward Function

The reward function is designed to reflect trading performance:

### Buy

* +1 → Successful purchase
* -10 → Invalid buy (e.g., already holding or no capital)

### Sell

* Reward = % profit/loss relative to purchase price
* -10 → Invalid sell (no shares held)

### Hold

* Reward = % unrealized profit/loss
* -1 → No position held

---

## 💼 Portfolio Tracking

The environment maintains:

* Investment capital (starting at $100,000)
* Number of shares held
* Book value (purchase cost)
* Total account value over time

---

## 📊 Episode Termination

* Episode ends after iterating through the dataset (time-series constraint)

---

## 📈 Visualization

The environment provides a built-in `render()` function to visualize:

* Total account value over time
* Portfolio growth during training/testing

---

## ⚙️ Key Features

* Custom Gymnasium-compatible environment
* Discrete state abstraction for trend-based decision making
* Portfolio simulation with capital constraints
* Train/test split for performance evaluation
* Reward shaping based on financial returns

---

## Limitations

* Simplified state representation (only trend + holding status)
* No transaction costs or market frictions
* Single-stock trading
* No risk-adjusted reward (e.g., Sharpe ratio)

---

## Future Improvements

* Add **technical indicators** (RSI, MACD, moving averages)
* Extend to **multi-stock portfolio management**
* Incorporate **transaction costs and slippage**
* Use **Deep Q-Networks (DQN)** for richer state spaces
* Introduce **risk-aware reward functions**

---

## Why This Project Matters

This project demonstrates how reinforcement learning can be applied to:

* Sequential decision-making in financial markets
* Learning policies under uncertainty
* Balancing risk and reward in dynamic environments

It reflects core ideas used in **quantitative trading and algorithmic finance systems**.

## Author
- Prof. Alina V
- Vedant Shinde
---
