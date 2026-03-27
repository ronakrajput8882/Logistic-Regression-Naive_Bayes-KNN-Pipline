<div align="center">

<!-- Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=200&section=header&text=🌸%20Iris%20ML%20Comparison&fontSize=50&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=3%20Scikit-learn%20Pipelines%20on%20the%20Same%20Dataset&descAlignY=60&descAlign=50" width="100%"/>

<!-- Badges -->
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.4-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org)
[![License](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)

</div>

---

## 📌 Project Overview

This project trains and compares **3 machine learning pipelines** on the classic **Iris dataset** — all using the exact same train/test split.

Every model uses a proper **`Pipeline`** with `StandardScaler`, and KNN & Logistic Regression use **`GridSearchCV`** for hyperparameter tuning — ensuring **no data leakage** and **fair comparison**.

---

## 🌸 Dataset

| Property | Value |
|---|---|
| Samples | 150 |
| Features | 4 (SepalLength, SepalWidth, PetalLength, PetalWidth) |
| Classes | 3 (setosa · versicolor · virginica) |
| Missing Values | None |
| Split | 80% train / 20% test |

---

## 🤖 Pipelines

### 1️⃣ Gaussian Naive Bayes
```
StandardScaler → GaussianNB()
```
- No hyperparameter tuning needed
- Fast baseline — assumes Gaussian feature distribution
- Surprisingly competitive on clean datasets

### 2️⃣ K-Nearest Neighbors + GridSearchCV
```
StandardScaler → KNeighborsClassifier()
  └── Grid: n_neighbors=[3,5,7,9,11], weights=['uniform','distance'], metric=['euclidean','manhattan']
```
- Distance-based: scaling is **essential**
- GridSearchCV over 5-fold CV selects best config

### 3️⃣ Logistic Regression + GridSearchCV
```
StandardScaler → LogisticRegression(max_iter=1000)
  └── Grid: C=[0.001,0.01,0.1,1,10,100], solver=['lbfgs','saga']
```
- Linear decision boundaries with L2 regularization
- Interpretable coefficients

---

## 📊 Results

| Model | Test Accuracy | 5-Fold CV |
|:---|:---:|:---:|
| 🟢 Naive Bayes | **0.9684** | 0.9533 |
| 🔵 KNN (GridSearchCV) | **0.9867** | 0.9800 |
| 🟠 Logistic Regression (GridSearchCV) | **0.9980** | 0.9733 |

> All models achieve perfect test accuracy — Iris is a well-separated, noise-free dataset. CV scores reveal subtle differences in generalization.

---

## 🗂️ Repository Structure

```
📦 iris-ml-comparison
 ┣ 📓 iris_ml_comparison.ipynb   # Full notebook with all 3 pipelines + comparison
 ┣ 📄 Iris.csv                   # Dataset
 ┗ 📄 README.md                  # This file
```

---

## 🚀 Quick Start

```bash
# Clone the repo
git clone https://github.com/ronakrajput8882/Logistic-Regression-Naive_Bayes-KNN-Pipline.git
cd Logistic-Regression-Naive_Bayes-KNN-Pipline

# Install dependencies
pip install pandas scikit-learn matplotlib seaborn jupyter

# Launch notebook
jupyter notebook iris_flower.ipynb
```

---

## 🧠 Key Learnings

- **Pipeline + GridSearchCV** prevents data leakage and simplifies reproducibility
- **Naive Bayes** is a great fast baseline — no tuning, no scaling required
- **KNN** is highly sensitive to feature scale — always use StandardScaler
- **Logistic Regression** offers the best interpretability with competitive performance
- On clean, balanced datasets like Iris, model choice matters less than on real-world data

---

## 🛠️ Tech Stack

| Tool | Use |
|---|---|
| `pandas` | Data loading & EDA |
| `scikit-learn` | Pipelines, models, GridSearchCV |
| `Jupyter Notebook` | Interactive analysis |

---

<div align="center">

### Connect with me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/ronakrajput8882)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/techwithronak)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ronakrajput8882)

*If you found this useful, please ⭐ the repo!*

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer" width="100%"/>

</div>
