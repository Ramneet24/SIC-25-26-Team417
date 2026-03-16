# turbofan-predictive-maintenance
Predictive Maintenance for Aircraft Engines using NASA Turbofan Dataset with Python, Spark, Hadoop, and Power BI
# Predictive Maintenance for Aircraft Engines using IoT Big Data (NASA Turbofan Dataset)

**Project ID:** SIC/25-26/Team417  
**Team Name:** Turbofan Tech  
**Date:** March 17, 2026

---

## 1. Project Background & Objective

### Project Name
**Predictive Maintenance for Aircraft Engines using IoT Big Data (NASA Turbofan Dataset)**

### Project ID
`SIC/25-26/Team417`

### Project Objective
The main objectives of this project are:
1. **Data Ingestion and Storage:** Load NASA turbofan dataset (FD001–FD004) into Hadoop HDFS.
2. **Exploratory Data Analysis (EDA):** Understand sensor behavior and identify degradation trends using PySpark.
3. **Feature Engineering:** Create rolling window statistics (mean, std, min, max, slope) over 30 cycles to capture degradation patterns.
4. **Model Development:** Train and compare Random Forest, Gradient Boosted Trees, and Linear Regression using Spark MLlib.
5. **Model Evaluation:** Use RMSE and the NASA asymmetric scoring function to select the best model.
6. **Real‑Time Data Simulation:** Develop a Python script to generate synthetic IoT sensor data.
7. **Streaming Prediction Pipeline:** Implement Spark Structured Streaming to predict RUL in near real time.
8. **Anomaly Detection:** Integrate an unsupervised K‑Means model to flag anomalous sensor readings.
9. **Visualization:** Build an interactive Power BI dashboard with real‑time alerts and cost savings estimation.
10. **Documentation:** Provide a comprehensive project report, well‑commented code, and a demo video.

### Methodology / Technology Used
- **Data Storage:** Hadoop HDFS for distributed storage of raw and processed data.
- **Data Processing:** PySpark for data preprocessing, feature engineering, and EDA.
- **Machine Learning:** Spark MLlib for training Random Forest, GBT, and Linear Regression models. Hyperparameter tuning with CrossValidator.
- **Real‑Time Streaming:** Spark Structured Streaming to ingest simulated IoT data and generate RUL predictions.
- **Anomaly Detection:** K‑Means clustering (unsupervised) to identify unusual sensor patterns.
- **Visualization:** Power BI dashboard with auto‑refresh every minute.
- **Languages:** Python 3.8+, SQL (Spark SQL), DAX (Power BI).

### Expected Project Outcome
- A tuned Random Forest model achieving **RMSE < 25** on the validation set.
- A real‑time streaming pipeline with **end‑to‑end latency under 3 seconds**.
- Anomaly detection flagging **~8% of readings** as potential early warnings.
- A Power BI dashboard displaying:
  - Real‑time RUL gauges per engine
  - Color‑coded alerts (critical for RUL < 30 cycles)
  - Anomaly indicators
  - Estimated cost savings of **$62.4 million per 100 engines** (based on 78% early warning rate).
- Fully documented code and a demonstration video.

### Team Member Details
| Name | Role | Responsibilities |
|------|------|------------------|
| **Gazal** | Team Leader | Project coordination, integration, quality review, instructor communication. |
| **Ramneet Kaur** | Model Builder | Feature engineering, model training, hyperparameter tuning, evaluation. |
| **Mandeep** | Presentation & Demo Lead | Power BI dashboard, presentation slides, demo video. |
| **Gunjan Sharma** | Data Lead | Data acquisition, HDFS storage, EDA, streaming simulator development. |
| **Shiwani Devi** | Research & Testing | Anomaly detection, unit/integration testing, documentation. |

### Conclusion / Actual Outcome
We successfully delivered an end‑to‑end predictive maintenance system with the following achievements:
- **High‑Performance Model:** Random Forest achieved **RMSE 24.3** and **NASA score 1245**.
- **Real‑Time Streaming:** Pipeline processes **2,000 events/second** with **2.3 seconds latency**.
- **Anomaly Detection:** K‑Means flagged **8.3%** of readings as anomalous, often 5–10 cycles before failure.
- **Dashboard:** Power BI dashboard provides real‑time monitoring with cost savings estimator.
- **Scalability:** Architecture handles thousands of engines using Hadoop/Spark.
- **Business Impact:** Estimated **$62.4M savings per 100 engines** from early failure prevention.

All project objectives were met, and the system is ready for deployment in industrial IoT scenarios.

---

*For more details, explore the repository folders: `/notebook`, `/data`, `/submission_templates`, `/models`.*
