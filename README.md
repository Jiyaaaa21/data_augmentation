# 📈 Radiation Dataset – Data Augmentation & Analysis

A structured and modular workflow on radiation dataset analysis, preprocessing, EDA, and data augmentation using Gaussian noise for robust machine learning applications. Designed for academic and research use on Kaggle, Colab, or local systems.

---

## 📘 Project Overview

> **Objective:** Boost the volume of clean radiation data to enhance ML model training by preserving core distributions while synthetically expanding the dataset.

---

## 🧾 Notebook Workflow

| Notebook | Description |
|---------|-------------|
| `01_Data_cleaning_and_exploration.ipynb` | Initial cleanup, type corrections, and basic insights |
| `02_Data_Preprocessing_and_FeatureEngineering.ipynb` | Date-time conversion, feature extraction, label encoding |
| `03_EDA_Visualization.ipynb` | Seaborn/Matplotlib visualizations, outlier detection |
| `04_Data_Augmentation.ipynb` | Adds Gaussian noise to numeric features and shuffles categorical encodings |

---

## 🧪 Augmentation Strategy

| Feature Type     | Method                            |
|------------------|-----------------------------------|
| Numerical Values | 5% Gaussian noise                 |
| Dates            | Preserved                        |
| Encoded Labels   | Shuffled while preserving groups |

### 🔢 Columns Augmented:
- `Longitude`, `Latitude`
- `I_131_(Bq/m3)`, `Cs_134_(Bq/m3)`, `Cs_137_(Bq/m3)`
- `Total_Radiation`

### 🕒 Columns Preserved:
- `Date`, `Year`, `Month`, `Day`, `DayOfWeek`

### 🏷️ Group Columns:
- `PAYS`, `Location`, `PAYS_encoded`, `Location_encoded`

---

## 📁 Dataset Files

| File Name               | Description                        |
|-------------------------|------------------------------------|
| `preprocessed_data.csv` | Cleaned and feature-engineered     |
| `augmented_dataset.csv` | Final output with augmented rows   |
| `cleaned_dataset.csv`   | After initial cleaning & merging   |
| `chernobyl_augmented.csv` | Region-specific augmentation      |

---

## 📦 Installation & Usage

### 🐍 Install Requirements
```bash
pip install -r requirements.txt


👩‍💻 Author
Jiya – B.Tech Artificial Intelligence
Focused on using AI for healthcare, safety & global development
📬 Feel free to connect or contribute!
