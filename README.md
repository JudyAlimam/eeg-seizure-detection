# EEG-Based Epileptic Seizure Detection

**Judy Al Imam · Dana Al Mounayer · Dr. Passent Elkafrawy (Effat University)**

📄 [Research paper](docs/eeg_seizure_detection_paper.pdf) · 📊 [Full project report](docs/eeg_seizure_detection_report.pdf) · 📓 [Notebook](notebooks/eeg_seizure_detection.ipynb)

> **SVM: 97.8% accuracy · 98% seizure recall · 0.95 F1.** This analysis feeds the [Smart Wearable Seizure Monitoring](https://github.com/JudyAlimam/smart-wearable-seizure-monitoring) system design.

A data science project focused on analyzing EEG signal data to identify patterns associated with epileptic seizures through exploratory data analysis, preprocessing, feature engineering, signal analysis, and predictive modeling.

## Project Overview

Electroencephalography (EEG) records electrical activity in the brain and can provide valuable information for analyzing epileptic seizure patterns.

This project applies a complete data science workflow to EEG data to explore differences between seizure and non-seizure signals and evaluate predictive models for seizure detection.

The original dataset contains 178 EEG signal measurements per sample. For predictive analysis, the target was reformulated as a binary classification problem:

- `0` — Non-Seizure
- `1` — Seizure

The project combines exploratory data analysis, signal-based feature analysis, preprocessing, class balancing, predictive modeling, and performance evaluation.

---

## Data Science Workflow

The project followed these main stages:

1. Data understanding and exploration
2. Data cleaning and preprocessing
3. Exploratory data analysis (EDA)
4. EEG signal visualization
5. Binary target transformation
6. Feature engineering and signal-based analysis
7. Handling class imbalance
8. Predictive model development
9. Model evaluation and comparison
10. Interpretation of results

---

## Exploratory Data Analysis

EDA was used to investigate the structure and behavior of the EEG data and identify differences between seizure and non-seizure observations.

### EEG Signal Distribution

The signal distributions show differences in the spread and behavior of EEG values between seizure and non-seizure samples.

![EEG Signal Distribution](results/eeg_signal_distribution.png)

### Peak Signal Analysis

Peak EEG signal values were compared between the two classes. Seizure samples showed substantially higher peak signal values, providing a useful distinction during exploratory analysis.

![Peak Signal Comparison](results/peak_signal_comparison.png)

---

## Predictive Modeling

Following the exploratory and preprocessing stages, three classification algorithms were evaluated:

- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)

The models were compared using:

- Accuracy
- Seizure Recall
- F1-Score

### Model Performance Comparison

![Model Performance Comparison](results/model_performance_comparison.png)

| Model | Accuracy | Seizure Recall | F1-Score |
|---|---:|---:|---:|
| Logistic Regression | 0.71 | 0.46 | 0.39 |
| Random Forest | 0.97 | 0.91 | 0.93 |
| **SVM** | **0.98** | **0.98** | **0.95** |

---

## Key Results

The **Support Vector Machine (SVM)** achieved the strongest overall performance:

- **Accuracy:** 97.8%
- **Seizure Recall:** 98%
- **F1-Score:** 0.95

Random Forest also performed strongly, achieving approximately **97% accuracy** and **91% seizure recall**.

The results demonstrate how data exploration, preprocessing, feature analysis, and predictive modeling can be combined to distinguish seizure from non-seizure EEG samples.

---
## Tools & Technologies

### Data Analysis
- Python
- Pandas
- NumPy

### Data Visualization
- Matplotlib

### Predictive Modeling
- scikit-learn
- Support Vector Machine (SVM)
- Random Forest
- Logistic Regression

### Development Environment
- Jupyter Notebook
- Google Colab

---

## Repository Structure

- `data/` — EEG dataset used for analysis
- `docs/` — Research paper and final Data Science project report
- `notebooks/` — Data analysis, EDA, preprocessing, feature analysis, and modeling notebook
- `results/` — Selected data visualizations and model results
- `.gitignore` — Git ignore configuration
- `README.md` — Project documentation

---

## Skills Demonstrated

This project demonstrates practical experience in:

- Exploratory Data Analysis (EDA)
- Data preprocessing and cleaning
- Data visualization
- EEG signal analysis
- Feature engineering
- Class imbalance handling
- Predictive modeling
- Classification
- Model evaluation
- Data-driven interpretation of results
- Technical documentation

---

## Documentation

- [Research paper](docs/eeg_seizure_detection_paper.pdf): *Data-Driven Analysis of EEG Signals for Epileptic Seizure Detection*
- [Full project report](docs/eeg_seizure_detection_report.pdf)

The full analysis workflow and implementation are available in the [`notebooks`](notebooks/) directory.

---

## Project Context

This project was developed as an academic **Data Science project at Effat University**.

The repository documents the complete workflow from understanding and exploring EEG data through preprocessing, signal analysis, predictive modeling, and evaluation.

---

## Academic Disclaimer

This project was developed for academic and research purposes. The analysis and predictive results are based on the project dataset and should not be interpreted as a clinically validated medical diagnostic system.
