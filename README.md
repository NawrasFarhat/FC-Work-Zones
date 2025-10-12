# FC-Work-Zones
# 🚗 Fuel Consumption & Driver Behavior Prediction using Machine Learning and Neural Networks

This project analyzes **driver behavior** and its impact on **fuel consumption** using real trajectory data, volatility-based features, and advanced machine learning models.  
By integrating behavioral clustering with regression and deep learning models, this framework provides valuable insights into how driving patterns affect energy efficiency across different infrastructures such as **roundabouts** and **intersections**.

---

## 👩‍💻 Authors & Supervision

This research project was developed by:  
**🧑‍💻 Nawras Farhat** & **👩‍💻 Asala Asdat**  
under the supervision of **Dr. Huthaifa Al-Ashqar** (Arab American University – College of Information Technology).  

📄 The team is currently preparing a **research paper** based on this work, which will be **published soon** in an academic journal.

---

## 📘 Overview

The project aims to identify different driver behaviors and predict fuel consumption based on vehicle trajectory data.  
It extracts ten **Volatility Measures (VM1–VM10)**, classifies drivers using **K-Means clustering**, and applies multiple regression models — including **Random Forest**, **Linear Regression**, and **Neural Networks (TensorFlow/Keras)** — to estimate individual fuel consumption.

---

## 🧩 Framework Architecture

### 1️⃣ Data Preprocessing
- Combined and cleaned multiple trajectory datasets.  
- Filtered car trajectories and handled missing or extreme values.  
- Normalized data using `StandardScaler` and `MinMaxScaler`.

### 2️⃣ Feature Extraction (Volatility Measures)
- Computed 10 volatility measures (VM1–VM10) capturing speed, acceleration, and positional variability.  
- Higher volatility = aggressive driving; lower volatility = conservative and smoother driving.

### 3️⃣ Driver Behavior Classification
- Applied **K-Means Clustering** to identify three driver types:  
  - 🟦 **Conservative:** steady, low-speed, cautious behavior.  
  - 🟩 **Normal:** balanced and rule-compliant driving.  
  - 🟥 **Aggressive:** frequent acceleration/deceleration and risky maneuvers.  
- Visualized clusters using **Radar Charts** and **PCA Scatter Plots**.

### 4️⃣ Fuel Consumption Estimation
- Estimated fuel consumption per driver using physics-based equations dependent on:
  - Longitudinal velocity  
  - Acceleration  
  - Distance traveled per frame  
- Data was aggregated by driver and infrastructure type (intersection / roundabout).

### 5️⃣ Predictive Modeling
Developed and compared three regression models for **fuel consumption prediction**:

| Model | Library | Description | R² Score | MSE |
|--------|----------|--------------|-----------|------|
| **Linear Regression** | scikit-learn | Captures the linear relationship between volatility and fuel usage | **0.93** | 2.73 |
| **Random Forest Regressor** | scikit-learn | Ensemble model for complex non-linear patterns | **0.93** | 3.14 |
| **Neural Network (Keras Sequential)** | TensorFlow/Keras | Deep model with ReLU, dropout, batch normalization, and early stopping | **0.92** | ≈3.0 |

> All models achieved excellent performance (R² > 0.92), showing a strong correlation between driver volatility, behavioral clusters, and fuel consumption.

---

## 🧠 Discussion & Insights

- **Linear Regression** provided the highest accuracy (R² ≈ 0.93), indicating a strong near-linear relationship between features and fuel consumption.  
- **Random Forest** performed comparably, offering deeper interpretability through feature importance analysis (velocity, acceleration, and volatility measures VM3, VM5, and VM8 were most influential).  
- **Neural Networks** achieved stable training and minimal overfitting, effectively modeling complex non-linear relationships.  
- Overall, the developed framework successfully integrates behavioral analysis and energy prediction, enabling smarter and more sustainable transportation analytics.

---

## 📊 Visualizations

- **Radar Charts**: Comparative visualization of driver behavior clusters.  
- **PCA Plots**: 2D representation of clustered driving styles.  
- **Training Curves**: Neural Network loss convergence visualization.  
- **Feature Importance**: Random Forest permutation analysis.

---

## 🛠️ Technologies & Tools

| Category | Tools |
|-----------|-------|
| **Programming** | Python (Google Colab / Jupyter Notebook) |
| **Data Analysis** | Pandas, NumPy |
| **Visualization** | Matplotlib, Seaborn, Plotly |
| **Machine Learning** | scikit-learn (KMeans, RF, LR, MLPRegressor) |
| **Deep Learning** | TensorFlow / Keras |
| **Version Control** | Git & GitHub |

---

## 📈 Key Results Summary

| Metric | Linear Regression | Random Forest | Neural Network |
|---------|------------------:|---------------:|----------------:|
| **R²** | 0.929 | 0.926 | 0.921 |
| **MSE** | 2.73 | 3.14 | 3.00 |
| **MAE** | 1.12 | 1.18 | 1.15 |

The results demonstrate high consistency and accuracy across all models, confirming the robustness of the proposed framework in predicting driver-related fuel consumption.

---


## 🧾 Citation

> **Nawras Farhat & Asala Asdat (2025)**  
> *FC-Work-Zones: Fuel Consumption and Driver Behavior Prediction using Machine Learning and Neural Networks*  
> Under the supervision of **Dr. Huthaifa Al-Ashqar**  
> *Arab American University*  
> *(Research paper under publication process)*

---

## 🔗 Author Profiles

- **Nawras Farhat** — [GitHub](https://github.com/NawrasFarhat)   
- **Supervisor:** Dr. Huthaifa Al-Ashqar  
  *Arab American University*

---
