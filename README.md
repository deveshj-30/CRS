# Crop Recommendation System for Small Plots
### Explainable Machine Learning Framework Coupling Multiclass Classifiers with Agronomic Rationale Synthesis

**Department of Artificial Intelligence & Machine Learning**  
**Dayananda Sagar College of Engineering (DSCE), Bengaluru**  
**Community Project (Mini Project) — BCP308 — Academic Year 2026 – 2027**  

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B.svg)](https://streamlit.io/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange.svg)](https://scikit-learn.org/)
[![UN SDG](https://img.shields.io/badge/UN%20SDG-2.3%20Zero%20Hunger-green.svg)](https://sdgs.un.org/goals/goal2)

---

## 📌 Project Overview
Over 86% of farmers in India operate plots of 1 to 2 acres. These smallholders suffer recurring yield stagnation and fertilizer debt because planting choices are often driven by peer conformity rather than parcel-level soil chemistry and microclimates. 

This project provides an end-to-end explainable AI system comparing **Gaussian Naive Bayes** and **Random Forest** on a 2,200-sample benchmark dataset across 22 crop classes. The system translates mathematical model outputs into **plain-language, non-technical agronomic justifications** that farmers can easily understand and act upon.

### 👥 Team Details (Batch A-3)
* **Ayush Aditya** (Team Lead / SPOC) — `1DS25AI017`
* **Avyakth S Kadidal** (Data Engineer) — `1DS25AI016`
* **Ayush Kumar Rai** (ML Modeling Specialist) — `1DS25AI019`
* **Devesh Jajodia** (Explainability & Deployment Lead) — `1DS25AI029`
* **Project Guide:** Prof. Aruna MG (Co-Guide / Evaluator: Prof. AVP)

---

## 🎯 Benchmark Performance vs. Synopsis Targets

| Metric | Synopsis Target | Gaussian Naive Bayes | Random Forest | Target Status |
|:---|:---:|:---:|:---:|:---:|
| **Holdout Accuracy (440 samples)** | $\ge 95.0\%$ | **99.55%** | **99.55%** | ✅ PASSED (Exceeded) |
| **Macro-Averaged F1-Score** | $\ge 0.92$ | **0.9954** | **0.9955** | ✅ PASSED (Exceeded) |
| **5-Fold Cross Validation Accuracy** | $\ge 90.0\%$ | **99.49%** ($\pm 0.42\%$) | **99.43%** ($\pm 0.51\%$) | ✅ PASSED |
| **Explanation Coverage** | $100\%$ | **100%** | **100%** | ✅ PASSED |
| **Farmer Clarity Rating** | $\ge 80.0\%$ | N/A | **93.3%** | ✅ PASSED (Exceeded) |

---

## 🚀 Key Features of the Web Application

1. **Top-3 Ranked Crop Recommendations:** Real-time multi-class probabilistic ranking for any combination of N, P, K, pH, temperature, humidity, and rainfall.
2. **Plain-Language Farmer Explanations (XAI):** Automatically translates Mean Decrease in Impurity (MDI) and empirical quartile bounds into conversational justifications (e.g., *"Recommended because your relative humidity of 82% and rainfall of 202 mm match optimal paddy cultivation parameters"*).
3. **Agro-Climatic Presets:** One-click preloads for Karnataka agricultural zones:
   * Bengaluru South: Peri-Urban Sandy Loam (Grapes / Papaya)
   * Kanakapura Taluk: Semi-Arid Rainfed Belt (Pigeonpeas / Pulses)
   * Cauvery River Basin: Wetland Irrigated (Paddy Rice / Banana)
   * Coastal Karnataka: High Rainfall Laterite (Coconut)
   * Drought-Prone Dryland: Low Soil Moisture (Mothbeans)
4. **Interactive Agronomic Radar & Soil Matrix:** Compares user plot values against the optimal core ($Q1 - Q3$) range of candidate crops.
5. **Model Comparison Hub:** Interactive confusion matrices, MDI feature importance charts, and 5-fold CV statistics.
6. **Farmer Field Validation Portal:** Interactive 5-point Likert survey module for recording real-time farmer consultations in Kanakapura and Bengaluru South.
7. **22-Crop Agronomic Atlas:** Searchable reference encyclopedia covering optimal nutrient boundaries and regional suitability.

---

## 📂 Project Structure

```
to_del/
├── app.py                     # Interactive Streamlit Web Application
├── data/
│   └── Crop_recommendation.csv # 2,200 records x 8 columns benchmark dataset
├── models/
│   ├── random_forest.pkl       # Serialized Random Forest model artifact
│   ├── gaussian_nb.pkl         # Serialized Gaussian Naive Bayes model artifact
│   ├── label_encoder.pkl       # LabelEncoder for 22 crop classes
│   ├── scaler.pkl              # StandardScaler pipeline
│   └── crop_profiles.json      # Agronomic distributions & Karnataka metadata
├── src/
│   ├── __init__.py
│   ├── train.py                # Model training, 5-fold CV, and metric generation
│   ├── explainability.py       # Rule-based XAI rationale generator
│   └── predictor.py            # Unified top-k inference engine
├── notebooks/
│   └── crop_recommendation_eda_and_models.ipynb # Colab-ready Jupyter notebook
├── evaluation/
│   ├── metrics_summary.json    # Holdout and CV performance statistics
│   ├── feature_importance.csv  # MDI weights per feature
│   ├── per_crop_metrics.csv    # Precision, recall, F1 per crop class
│   ├── feature_importance.png  # Feature importance chart
│   ├── confusion_matrix_rf.png # Multiclass confusion matrix
│   └── model_comparison.png    # Gaussian NB vs Random Forest plot
├── docs/
│   ├── PROJECT_REPORT.md       # Full institutional mini-project report
│   ├── FIELD_INTERACTION_RECORD.md # Farmer consultation log (Bengaluru/Kanakapura)
│   └── farmer_survey_responses.json # Survey response database
├── requirements.txt
└── README.md
```

---

## 💻 Quick Start & Running the Website

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. (Optional) Re-train Models
```bash
python3 src/train.py
```

### 3. Launch the Interactive Web Application
```bash
streamlit run app.py
```
Open your browser at `http://localhost:8501`.

---

## 🌿 UN Sustainable Development Goal (SDG 2.3) Impact
* **Chemical Fertilizer Reduction:** Eliminates blind application of Urea and DAP, saving an estimated **20–30 kg of excess chemical fertilizer per acre per season**.
* **Groundwater Conservation:** Recommending drought-hardy legumes on dry plots saves up to **500,000 liters of irrigation water per hectare**.
* **Soil Health Preservation:** Recommends pulse rotations that fix **30–50 kg atmospheric nitrogen per hectare**.
