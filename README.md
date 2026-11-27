# 🧠 First_Principles_of_ML

Welcome to the official repository for the **First_Principles_of_ML** Guided Project under **WiDS 7.0**! 

In this 4-week guided project, we strip away high-level black-box libraries to understand the core mathematics powering classical Machine Learning algorithms. Instead of just calling `.fit()` and `.predict()`, you will derive the math and build these algorithms **from scratch using Python and NumPy**, culminating in a benchmark against `scikit-learn`.

---

## 🎯 Project Overview
* **Domain:** Theoretical Machine Learning
* **Category:** Guided Project (4 Weeks | ~6 Hours/Week)
* **Prerequisites:** None! Basic high-school math (slopes/derivatives, basic algebra) and curiosity are enough. A **Day 0 Starter Kit** is included to get you comfortable with Python, NumPy, and Matplotlib.

---

## 🗺️ 4-Week Learning Roadmap

| Week | Module & Mathematical Focus | Hands-On Deliverable (From Scratch) |
| :--- | :--- | :--- |
| **Week 0** | **Tooling & Math Warmup**<br>Python functions, NumPy vectorization, matrix shapes, and plotting. | Complete `Day_0_NumPy_Crash_Course.ipynb` |
| **Week 1** | **Linear Algebra, Loss Functions & Linear Regression**<br>Dot products, matrix calculus, MSE/MAE loss, Normal Equation vs. iterative learning. | Build a `LinearRegression` class in pure NumPy and test it on a multi-feature dataset. |
| **Week 2** | **Gradient Function, Optimizers & Regularization**<br>Partial derivatives, Gradient vector, Batch/SGD/Mini-Batch GD, Momentum, Adam intuition, and L1/L2 (Lasso/Ridge) regularization. | Upgrade Week 1's model with Mini-Batch GD, Momentum, and L2 regularization; plot loss curves across learning rates ($\alpha$). |
| **Week 3** | **Classification: Logistic Regression & KNN**<br>Sigmoid function, Binary Cross-Entropy (Log-Loss), Euclidean/Manhattan distances, curse of dimensionality, and feature scaling. | Implement `LogisticRegression` and `KNNClassifier` from scratch; visualize how unscaled features affect distance metrics. |
| **Week 4** | **Decision Trees, Ensembles & Model Evaluation**<br>Information Theory (Entropy, Gini Impurity, Information Gain), recursive splitting, pruning (`max_depth`), Random Forest intuition, and Confusion Matrix / F1-Score. | Build a `DecisionTreeClassifier` from scratch and benchmark all your models against `scikit-learn`. |

---

## 📁 Repository Structure

```text
First_Principles_of_ML/
├── Week_0_Starter_Kit/
│   └── Week_0_NumPy_Crash_Course.ipynb
├── Week_1_Linear_Regression/
│   ├── notes_linear_regression.md
│   └── week1_linear_regression_starter.ipynb
├── Week_2_Gradient_and_Optimizers/
│   ├── notes_optimization.md
│   └── week2_optimizers_starter.ipynb
├── Week_3_Logistic_and_KNN/
│   ├── notes_classification.md
│   └── week3_classifiers_starter.ipynb
├── Week_4_Decision_Trees_and_Capstone/
│   ├── notes_decision_trees.md
│   └── week4_capstone_benchmark.ipynb
├── datasets/
│   └── sample_data.csv
├── requirements.txt
└── README.md
```

---

## 🚀 Getting Started

### Option 1: Google Colab (Recommended for Beginners)
No local setup required! Simply open any `.ipynb` notebook in this repository, click **"Open in Colab"**, and save a copy to your Google Drive.

### Option 2: Local Setup
1. **Clone the repository:**
   ```bash
   git clone https://github.com/Gururaj-Sajjan/First_Principles_of_ML
   cd First_Principles_of_ML
   ```
2. **Create a virtual environment & install dependencies:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```

---

## ⏱️ Weekly Workflow (6 Hours/Week)
* **Hours 1–2 (Theory & Intuition):** Read the weekly math notes and watch the linked visual guides (3Blue1Brown / StatQuest).
* **Hours 3–5 (Guided Coding):** Fill in the `TODO` math blocks in the starter Jupyter Notebooks and pass the built-in unit assertions.
* **Hour 6 (Weekly Mentor Sync):** Group check-in to review loss curves, debug matrix dimension mismatches, and discuss edge cases.

---

## 📚 Recommended Free Resources
* **Linear Algebra & Calculus Intuition:** [3Blue1Brown - Essence of Linear Algebra & Calculus](https://www.youtube.com/@3blue1brown)
* **ML Concepts & Statistics:** [StatQuest with Josh Starmer](https://www.youtube.com/@statquest)
* **NumPy Quickstart:** [Official NumPy Documentation](https://numpy.org/doc/stable/user/quickstart.html)

---

## 🤝 Submission Guidelines for Mentees
1. Fork this repository to your own GitHub account.
2. Complete each week's notebook and push your solutions to your fork.
3. Include clear plots (e.g., loss convergence curves, decision boundaries) and brief markdown explanations of your observations.

Happy Coding & Happy Learning! 🚀