# Analysis of ECG Variations to Detect Arrhythmia in Patients with Hypertension

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)
![License](https://img.shields.io/badge/License-MIT-green)

## 📌 Project Overview
This project implements a **Clinical Decision Support System (CDSS)** designed to detect early-stage arrhythmia in high-risk hypertensive patients. Unlike generic models, this system is specifically optimized for the hypertensive cohort, addressing the "Generalization Bias" and "Accuracy Paradox" often found in medical AI.

The core of the system is a **1D-Residual Neural Network (1D-ResNet)** that processes raw 12-lead ECG signals to identify morphological abnormalities (e.g., P-wave dispersion, QRS widening) associated with Left Ventricular Hypertrophy (LVH) and atrial instability.

## 👥 Authors
* **Neelambari P** (DL.AI.U4AID24026)
* **Arunima Krishna** (DL.AI.U4AID24008)
* **Arpit Baral** (DL.AI.U4AID24007)

*Submitted to Amrita School of Artificial Intelligence, Amrita Vishwa Vidyapeetham.*

## 🚀 Key Features
* **Cohort-Specific Analysis:** Filters PTB-XL database for patients with confirmed hypertension (HYP).
* **Signal Processing Pipeline:**
    * 3rd-order Butterworth Bandpass Filter (0.5–40 Hz).
    * Z-Score Normalization per lead for amplitude invariance.
* **Deep Learning Architecture:** Custom 1D-ResNet with skip connections to capture temporal dependencies in 10-second ECG strips.
* **Cost-Sensitive Learning:** Implements Inverse Class Weighting to prioritize Recall (Sensitivity) for high-risk cases.
* **Clinical Triage Dashboard:** A prototype interface that categorizes risk into Low, Moderate, High, and Critical.

## 📊 Performance Benchmarks
We benchmarked the 1D-ResNet against traditional ML models (XGBoost, SVM, Random Forest).

| Model | Accuracy | AUC-ROC | F1-Score |
|-------|----------|---------|----------|
| **1D-ResNet (Proposed)** | **88.64%** | **0.8967** | **0.88** |
| XGBoost | 83.00% | 0.8250 | 0.82 |
| Random Forest | 81.20% | 0.7980 | 0.81 |
| SVM | 77.00% | 0.8010 | 0.76 |

## 🛠️ Installation & Usage

### Prerequisites
* Python 3.8+
* Jupyter Notebook

### Installation
1. Clone the repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/ECG-Arrhythmia-Detection.git](https://github.com/YOUR_USERNAME/ECG-Arrhythmia-Detection.git)

```
```text
ECG-Arrhythmia-Detection/
├── data/                  # (Do not commit large data files here, just the folder)
├── notebooks/
│   └── analysis.ipynb     # Rename 'finaleothcab (2).ipynb' to this
├── docs/
│   └── Project_Report.pdf # Rename 'othcabreport.pdf' to this
├── src/                   # (Optional) If you extract python scripts from the notebook
├── .gitignore
├── README.md
├── requirements.txt
└── LICENSE
