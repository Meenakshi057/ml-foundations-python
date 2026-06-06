# 🤖 ML Foundations — Python from Scratch

> Core Machine Learning concepts implemented in pure Python — no NumPy, no Scikit-learn, no shortcuts.
> Built as part of my preparation for **Amazon ML Summer School 2026**.

**Author:** Meenakshi Mamidala
**Program:** B.Tech CSE — Sumathi Reddy Institute of Technology for Women (SRITW), 2nd Year
**Goal:** Build ML intuition from the ground up before using high-level libraries

---

## 📌 Why This Project?

Most ML beginners jump straight to `sklearn.fit()` without understanding what's happening underneath.

This project does the opposite — every algorithm is written **line by line in Python**, with no external dependencies, so the math and logic are fully visible. This is the foundation you need before tackling deep learning frameworks like PyTorch or TensorFlow.

---

## 📂 What's Inside

| File | Concepts Covered |
|------|-----------------|
| `ml_search_analysis.py` | Search algorithms, Statistics, KNN, Linear Regression |

---

## 🧠 Concepts Covered

### Part 1 — Search Algorithms
| Algorithm | Time Complexity | Space Complexity |
|-----------|----------------|-----------------|
| Linear Search | O(n) | O(1) |
| Binary Search | O(log n) | O(1) |

- Step-by-step comparison on a 200-element dataset
- ASCII bar charts to visualize efficiency gap
- **ML connection:** Binary search's divide-and-conquer logic underlies Decision Trees and kd-Trees used in KNN

---

### Part 2 — Statistics & Feature Scaling
Built from scratch (no NumPy):
- Mean, Variance, Standard Deviation
- **Z-score Normalization** → scales data to mean=0, std=1
- **Min-Max Normalization** → scales data to [0, 1] range

**ML connection:** Feature scaling is a mandatory preprocessing step before training Linear Regression, SVM, Neural Networks, and KNN. Without it, features with larger ranges dominate gradient updates and models train poorly.

---

### Part 3 — K-Nearest Neighbours (KNN) Classifier
```
New point → compute distance to all training points
         → sort by distance
         → pick K nearest neighbours
         → majority vote → predicted class
```
- Euclidean distance from scratch
- Demo: classifies students as Pass/Fail using study hours + attendance
- Shows the effect of normalization on predictions
- Experiments with different values of K

**ML connection:** KNN is a lazy learner — no training phase. Used in recommendation systems, anomaly detection, and image recognition (pixel similarity).

---

### Part 4 — Linear Regression (Least Squares)
```
y = m·x + c
```
- Slope and intercept calculated using the closed-form Least Squares formula
- **R² Score** — measures what % of variance the model explains
- **MSE (Mean Squared Error)** — the loss function minimized during training
- Demo: predicts exam scores from study hours (R² = 0.997)

**ML connection:** Linear Regression is the foundation of Deep Learning. Neural networks are stacked linear transformations with non-linear activations. Gradient Descent minimizes MSE — the same loss function used here.

---

## 🚀 How to Run

**Requirements:** Python 3.x only — no pip installs needed.

```bash
# Clone the repo
git clone https://github.com/meenakshi-mamidala/ml-foundations-python.git
cd ml-foundations-python

# Run the script
python ml_search_analysis.py
```

**Expected output:**
```
=======================================================
  ML Foundations — Search, Stats, KNN & Regression
  Author : Meenakshi Mamidala
  Purpose: Amazon ML Summer School 2026 Prep
=======================================================

  PART 1: Search Algorithm Comparison
  ...
  PART 2: Statistics & Feature Scaling
  ...
  PART 3: K-Nearest Neighbours (KNN) Classifier
  ...
  PART 4: Linear Regression from Scratch
  ...
```

---

## 📊 Sample Results

### Search Algorithm — Steps Comparison (200-element dataset)
```
Linear Search — up to 200 steps
Binary Search — maximum   8 steps   ← log₂(200) ≈ 7.6
```

### Linear Regression — Study Hours vs Exam Score
```
Model     : y = 9.95x + 24.79
R² Score  : 0.9972  (99.7% variance explained)
MSE Loss  : 0.63
```

### KNN — Student Pass/Fail Prediction (k=3)
```
[2.5 hrs, 58% attendance] → Fail
[4.0 hrs, 78% attendance] → Pass
[6.5 hrs, 92% attendance] → Pass
```

---

## 🗺️ Learning Roadmap

This project is **Step 1** of my ML journey:

```
Step 1 ✅  Pure Python — algorithms & math from scratch  ← YOU ARE HERE
Step 2 🔜  NumPy — vectorized operations & matrix math
Step 3 🔜  Pandas — data loading, cleaning, EDA
Step 4 🔜  Scikit-learn — model training & evaluation
Step 5 🔜  PyTorch / TensorFlow — deep learning
```

---

## 🔗 Related Projects

- [data-compression-rle](https://github.com/meenakshi-mamidala/data-compression-rle) — Lossless RLE compression in C with full test suite
- [responsive-web-portfolio](https://github.com/meenakshi-mamidala/responsive-web-portfolio) — FreeCodeCamp certified responsive website

---

## 📬 Connect

- **Email:** mamidalameenakshi33@gmail.com
- **GitHub:** [github.com/meenakshi-mamidala](https://github.com/meenakshi-mamidala)

---

*"Understanding the math behind ML is what separates engineers who use tools from engineers who build them."*
