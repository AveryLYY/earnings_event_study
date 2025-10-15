# Earnings Event Study: Apple Inc./ Technology Industry

This project has two parts.

- Conducts an **event study** to analyze the stock price reaction of a individual firm: **Apple Inc. (AAPL)** around its quarterly earnings announcements. 
- Conducts an **event study** to analyze the stock price reaction of a set of firm in technology industry **ABC** around its annual earning announcements.

## 🧪 Methodology

- Event window: ±5 trading days
- Estimation window: 120 trading days before the event
- Abnormal return model: Mean return model
- Tools: Python, yfinance, pandas, matplotlib

## 📊 Key Result

The project plots **Cumulative Abnormal Returns (CAR)** around earnings events and tests whether the CAR is statistically significant.

## 🧰 Requirements

Install dependencies with:

```bash
pip install -r requirements.txt