<div align="center">

# ⚙️ End-to-End ML Pipeline using Scikit-Learn

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.x-orange?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

A comprehensive, production-style **end-to-end machine learning pipeline** built with Scikit-Learn, demonstrating industry best practices for data preprocessing, feature engineering, model training, hyperparameter tuning, and evaluation — all within a single, well-structured notebook.

</div>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Pipeline Stages](#-pipeline-stages)
- [Tech Stack](#-tech-stack)
- [Installation](#-installation)
- [Usage](#-usage)
- [Results](#-results)
- [Project Structure](#-project-structure)
- [License](#-license)

---

## 🔍 Overview

This project demonstrates how to construct a **robust, reusable machine learning pipeline** from raw data through to a deployment-ready model using Scikit-Learn's `Pipeline` and `ColumnTransformer` APIs. The goal is to encapsulate every transformation and modeling step into a clean, reproducible workflow that avoids data leakage and ensures consistent preprocessing between training and inference.

This is ideal as a reference implementation for anyone looking to apply ML engineering best practices in real-world projects.

---

## ✨ Key Features

- **Scikit-Learn Pipelines**: Chains preprocessing and modeling steps to prevent data leakage
- **ColumnTransformer**: Handles numerical and categorical features simultaneously with different transformation strategies
- **Automated Preprocessing**: Imputation, scaling, and encoding built into the pipeline
- **Model Comparison**: Evaluates multiple algorithms (e.g., Linear Regression, Random Forest, Gradient Boosting) under identical conditions
- **Hyperparameter Tuning**: Uses `GridSearchCV` / `RandomizedSearchCV` for systematic optimization
- **Cross-Validation**: Robust model evaluation with k-fold cross-validation
- **Performance Metrics**: Reports MAE, RMSE, R², and accuracy (for classification tasks)

---

## 🔄 Pipeline Stages

```
Raw Data
   │
   ▼
1. Exploratory Data Analysis (EDA)
   │
   ▼
2. Data Cleaning & Missing Value Imputation
   │
   ▼
3. Feature Engineering & Encoding
   │── Numerical  ──► SimpleImputer + StandardScaler
   │── Categorical ──► SimpleImputer + OneHotEncoder
   ▼
4. ColumnTransformer (parallel branches merged)
   │
   ▼
5. Model Training (inside Pipeline)
   │── Linear Regression
   │── Random Forest
   └── Gradient Boosting
   ▼
6. Hyperparameter Tuning (GridSearchCV)
   │
   ▼
7. Final Evaluation & Model Selection
```

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Language | Python 3.8+ |
| ML Framework | Scikit-Learn |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Environment | Jupyter Notebook |

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Haroon-Ashraf-Chaudhry/End-to-End-ML-Pipeline-using-Scikit-Learn.git
cd End-to-End-ML-Pipeline-using-Scikit-Learn
```

### 2. Create a Virtual Environment (Recommended)

```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook End_to_End_ML_Pipeline_Using_Scikit_Learn.ipynb
```

---

## 🚀 Usage

Run the notebook cells sequentially to walk through the full pipeline:

1. **Data Loading** — Load the dataset and perform initial inspection
2. **EDA** — Visualize distributions, correlations, and missing values
3. **Pipeline Construction** — Build `ColumnTransformer` and chain with the estimator
4. **Model Training** — Fit multiple models through the pipeline
5. **Hyperparameter Tuning** — Run `GridSearchCV` to find optimal parameters
6. **Evaluation** — Compare models on held-out test data
7. **Best Model Export** — Save the final pipeline using `joblib` for deployment

---

## 📈 Results

Model performance is compared across algorithms after hyperparameter tuning:

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Linear Regression | — | — | — |
| Random Forest | — | — | — |
| Gradient Boosting | — | — | — |
| **Best Model** | **—** | **—** | **—** |

> Specific metric values are generated inside the notebook upon execution.

---

## 📁 Project Structure

```
End-to-End-ML-Pipeline-using-Scikit-Learn/
│
├── End_to_End_ML_Pipeline_Using_Scikit_Learn.ipynb   # Main pipeline notebook
├── README.md                                         # Project documentation
└── LICENSE                                           # MIT License
```

---

## 💡 Key Learnings

- How to use `Pipeline` to encapsulate transformations + model into a single object
- How `ColumnTransformer` enables parallel feature processing for mixed-type data
- Why fitting transformers on the training set only prevents data leakage
- How `GridSearchCV` integrates seamlessly with pipelines for end-to-end tuning

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 👤 Author

**Haroon Ashraf Chaudhry**

[![GitHub](https://img.shields.io/badge/GitHub-Haroon--Ashraf--Chaudhry-181717?style=flat-square&logo=github)](https://github.com/Haroon-Ashraf-Chaudhry)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/haroon-ashraf-chaudhry)

---

<div align="center">

⭐ **If you find this repository useful, please consider giving it a star!** ⭐

</div>
