# mercedes-forecast
🚀 An end-to-end time-series forecasting pipeline utilizing XGBoost to predict regional Mercedes-Benz vehicle demand. Features automated rolling feature engineering, rigorous chronological validation, dynamic anomaly detection, and a production-ready interactive Streamlit deployment.
# Mercedes-Benz Regional Vehicle Demand Forecasting Engine

[![Streamlit App](https://static.streamlit.io/badge_svg.svg)](YOUR_STREAMLIT_CLOUD_URL_HERE)

An end-to-end data science and machine learning pipeline engineered to predict weekly vehicle demand across key German metropolitan markets for Mercedes-Benz. This repository moves from multi-entity synthetic data generation and rolling feature engineering to a live, production-deployed business intelligence dashboard.

---

## 📈 Live Deployment
Interact with the live forecasting dashboard here: **[Live Streamlit Application](YOUR_STREAMLIT_CLOUD_URL_HERE)**

---

## 🧠 Project Architecture & Workflow

1. **Data Generation & Structure**: Simulates a multi-year panel dataset (3,140 rows) across 5 German regions (`Berlin`, `Cologne`, `Frankfurt`, `Hamburg`, `Munich`) and 4 core vehicle segments (`C-Class`, `E-Class`, `EQS`, `GLE`).
2. **Feature Engineering**: Implements dynamic cross-sectional time-series processing including localized calendar features, lag configurations (`1w`, `4w`, `12w`), and rolling monthly demand statistics (`roll_4w`).
3. **Machine Learning Pipeline**: Trains an optimized gradient-boosted decision tree algorithm via **XGBoost** using an explicit, leak-proof time-based evaluation split (12-week validation/12-week test window).
4. **Operations & Quality Layer**: Leverages a residual analysis framework using statistical dispersion ($\pm2\sigma$) to flag transactional demand anomalies in historic distributions.
5. **UI & Distribution**: Wraps the prediction assets in an interactive asynchronous **Streamlit** architecture containing dynamic data streaming, responsive KPI gauges, and unified **Plotly** vector graphics.

---

## 📁 Repository Structure

```text
├── data/
│   ├── raw/         # Base generated transactional metrics
│   └── processed/   # Cleaned frames with engineered lags & features
├── models/          # Compiled, ready-to-run serialized model binaries (.pkl)
├── notebooks/       # Script environments for preprocessing and model training
├── app/             # Application layout containing frontend configuration
├── requirements.txt # Complete dependency plan for deterministic environment builds
└── README.md        # Project overview and deployment reference
