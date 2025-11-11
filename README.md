
# Traded Risk Analytics – VaR Monitoring & Anomaly Detection

A Python-based quantitative risk analytics project that computes and backtests 99% Value-at-Risk (VaR) across a multi-asset trading portfolio using Historical, EWMA, and GARCH models.

## 🚀 Project Overview
This project replicates a real-world traded risk analytics workflow used in financial institutions to measure and monitor portfolio risk exposure. It performs:
- Value-at-Risk computation using multiple methodologies (Historical, Parametric, EWMA, and GARCH)
- Kupiec backtesting for model validation
- Rolling breach-rate and escalation alert monitoring
- Automated email-style alert summaries for governance
- P&L contributor analysis to identify risk drivers

## 🧩 Features
- **Multi-Asset VaR Calculation**: Calculates 99% daily VaR using multiple statistical models.
- **Backtesting**: Evaluates model accuracy with Kupiec unconditional coverage test.
- **Alerting System**: Detects excessive breaches or abnormal volatility periods.
- **P&L Attribution**: Identifies top contributing tickers on alert dates.
- **Governance & Compliance**: Mimics model risk management practices in real banks.

## 🧠 Tools & Libraries
- Python (Google Colab / Jupyter Notebook)
- pandas, numpy, matplotlib
- yfinance (for data collection)
- arch (for GARCH modeling)
- scikit-learn (for anomaly detection)
- scipy (for statistical tests)

## 📊 Files in this Repository
| File | Description |
|------|--------------|
| `Traded_Risk_Analytics_VaR.ipynb` | Main notebook containing all analysis and code |
| `var_results.csv` | Daily P&L, VaR estimates, and model outputs |
| `var_alerts_summary.csv` | Alerts generated for VaR breaches and rolling breach-rate |
| `alert_contributors_detailed.csv` | Per-ticker P&L contributions on alert dates |
| `README.md` | Project documentation |

## 📈 Key Results
- Historical VaR coverage: 1.88% (expected 1%) → Underestimated tail risk  
- Parametric Gaussian VaR coverage: 2.62% → Too optimistic under volatility  
- EWMA & GARCH VaR improved risk tracking but still failed Kupiec at 99% level  
- Alerts triggered on 2025-05-16 due to elevated rolling breach-rate

## 🏦 Business Impact
Demonstrates how quantitative risk teams build and monitor VaR models to comply with regulatory requirements and manage daily trading risk.

## 🧰 How to Run
1. Open the notebook in **Google Colab** or **Jupyter Notebook**.
2. Run cells sequentially to download data, compute VaR, and visualize breaches.
3. Outputs and CSVs will be automatically generated in the runtime environment.
4. Download the results or connect the alerting function to email/Slack for automation.

## 👨‍💻 Author
**Prakhar Singh**  
*Risk Analytics | Python | Quantitative Modeling*  
📧 Email: prakhar@example.com *(replace with your real email)*  
🔗 GitHub: [https://github.com/yourusername](https://github.com/yourusername)

---
⭐ **If you found this project insightful, consider giving it a star on GitHub!**
