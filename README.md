# EEG-Based Epileptic Seizure Detection

Machine learning project for detecting epileptic seizures from EEG signal data using exploratory data analysis, signal-based features, preprocessing, and classification models.

## Project Overview

Epileptic seizures produce abnormal electrical activity in the brain that can be captured through electroencephalography (EEG).

This project investigates the use of machine learning to distinguish seizure from non-seizure EEG samples. The original EEG dataset contains 178 signal measurements per sample and was reformulated as a binary classification problem:

- `0` — Non-Seizure
- `1` — Seizure

The project includes exploratory data analysis, preprocessing, feature engineering, class balancing, model training, and performance evaluation.

---

## Machine Learning Pipeline

The project followed the following workflow:

1. EEG data exploration and visualization
2. Binary target transformation
3. Data preprocessing
4. Feature engineering
5. Handling class imbalance
6. Model training
7. Model evaluation and comparison

Three classification models were evaluated:

- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)

---

## EEG Signal Analysis

Exploratory analysis showed clear differences between seizure and non-seizure EEG signal behavior.

### EEG Signal Distribution

![EEG Signal Distribution](results/eeg_signal_distribution.png)

### Peak Signal Comparison

Seizure samples demonstrated substantially larger peak signal values than non-seizure samples, highlighting differences in EEG signal intensity.

![Peak Signal Comparison](results/peak_signal_comparison.png)

---

## Model Performance

The three classification models were compared using accuracy, seizure recall, and F1-score.

![Model Performance Comparison](results/model_performance_comparison.png)

| Model | Accuracy | Seizure Recall | F1-Score |
|---|---:|---:|---:|
| Logistic Regression | 0.71 | 0.46 | 0.39 |
| Random Forest | 0.97 | 0.91 | 0.93 |
| **SVM** | **0.98** | **0.98** | **0.95** |

### Best Model — Support Vector Machine

SVM achieved the strongest overall performance:

- **Accuracy:** 97.8%
- **Seizure Recall:** 98%
- **F1-Score:** 0.95

The high seizure recall is particularly important for this classification task because it reflects the model's ability to correctly identify seizure samples.

---
## Repository Structure

- `data/` — EEG dataset
- `docs/` — Final project report
- `notebooks/` — Complete machine learning analysis notebook
- `results/` — Selected analysis and model-performance visualizations
- `.gitignore` — Git ignore configuration
- `README.md` — Project documentation

---

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- scikit-learn
- Jupyter Notebook / Google Colab
- Support Vector Machine (SVM)
- Random Forest
- Logistic Regression

---

## Documentation

The complete project report is available in the [`docs`](docs/) directory.

The full machine learning analysis and implementation are available in the [`notebooks`](notebooks/) directory.

---

## Project Status

This project was developed as an academic machine learning and data science project at **Effat University**.

The repository contains the dataset, analysis notebook, final documentation, and selected results from the completed project.

---

## Academic Disclaimer

This project was developed for academic and research purposes. The machine learning results are based on the project dataset and should not be interpreted as a clinically validated diagnostic system.
