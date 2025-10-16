
## 📊 Apple Earnings vs. Product Event Study

This repository contains a Python-based quantitative research project that investigates whether Apple's product launch events (e.g., iPhone announcements) have a greater impact on its stock price than its quarterly earnings announcements. The analysis is conducted using a classical event study methodology and includes robust statistical testing.

---

### 📌 Research Question

**Do Apple’s product launch events generate stronger stock market reactions than quarterly earnings announcements?**

---

### 🧠 Hypotheses

- **Null ($H_0$)**: No significant difference between the market reaction to Apple’s product events and earnings announcements.
- **Alternative ($H_1$)**: Apple’s product events cause a stronger market reaction than earnings announcements.

---

### 🔬 Methodology

- **Model**: CAPM (Capital Asset Pricing Model)
- **Event Windows**:  
  - Estimation Window: `[-130, -10]` trading days  
  - Event Window: `[-5, +5]` trading days  
- **Abnormal Return (AR)**:  
  $\[
  AR_{i,t} = R_{i,t} - \alpha - \beta R_{m,t}
  \]$
- **Cumulative Abnormal Return (CAR)**:  
  $\[
  CAR_{[-5,+5]} = \sum_{t=-5}^{+5} AR_t
  \]$

---

### 📈 Data Sources

- **Stock Data**: AAPL from Yahoo Finance
- **Market Data**: S&P 500 Index (^GSPC)
- **Event Dates**:
  - Product launches: From Apple’s official sources (2015–2024)
  - Earnings announcements: From Nasdaq (2015–2024)

---

### 📦 Project Structure

```
.
├── earnings_event_study.ipynb    # Jupyter notebook with full analysis
├── data/
│   ├── returns_data.csv          # Stock & market return data (1-year)
│   ├── returns10yrs_data.csv     # 10-year return dataset
│   ├── cars10yrs.csv             # CAR results for all events
│
├── outputs/
│   └── charts/
│       └── CAR_comparison.png    # Boxplot for CARs
│       └── CAR_comparison10yrs.png
│
├── README.md                     # Project overview
└── requirements.txt              # Python package dependencies
```

---

### 📊 Key Results

- **Average CAR (2015–2024)**:
  - Product Events: **−1.66%**
  - Earnings Events: **+1.19%**
- **Welch’s t-test**:  
  - _t_ = −2.44  
  - _p_ = 0.021 → **statistically significant**

- **Bootstrap t-test (n = 5000)**:  
  - Avg _t_ = −1.70  
  - Avg _p_ = 0.22 → **not significant**, suggests sensitivity to sample

---

### 🔍 Robustness Checks

- ✅ Welch’s t-test  
- ✅ Year-Matched Pairing  
- ✅ Bootstrap Resampling (n = 5000)  
- ✅ Boxplot Visualization  
- 🔜 Future Work: OLS regression with controls, outlier trimming, model comparison

---

### 📦 Dependencies

Install dependencies via:

```bash
pip install -r requirements.txt
```

Key libraries:
- `pandas`
- `numpy`
- `statsmodels`
- `scipy`
- `matplotlib`
- `yfinance`

---

### 📚 References

- MacKinlay, A. C. (1997). "Event Studies in Economics and Finance"
- Yahoo Finance API via `yfinance`
- Apple and Nasdaq official websites for event data

---

### ✍️ Author

**Liuyunyi**  
Undergraduate Research | Investment Class Project extension 
📍 2025

---

### 📜 License

This repository is for **academic and educational purposes only**. Please cite appropriately if used in your own work.

---

## 📥 How to Use

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/apple-event-study.git
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the notebook:
   ```bash
   jupyter notebook earnings_event_study.ipynb
   ```
