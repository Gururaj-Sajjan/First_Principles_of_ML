# 📈 Week 1: Linear Regression from Scratch

Welcome to **Week 1** of **FIRST PRINCIPLES OF ML (WiDS 6.0)**! 

This week, we transition from NumPy array operations to building our first Machine Learning algorithm completely from scratch—**without Scikit-Learn**. You will learn the statistical foundations of regression, derive the analytical and iterative solutions, and implement them in Python.

---

## 🎯 Learning Objectives
By the end of this week, you should be able to:
1. Understand the statistical assumptions behind Simple and Multiple Linear Regression.
2. Formulate the Linear Regression hypothesis in vectorized matrix form: $\hat{y} = Xw + b$.
3. Implement the **Mean Squared Error (MSE)** loss function.
4. Derive and code the gradients $\frac{\partial J}{\partial w}$ and $\frac{\partial J}{\partial b}$ for **Batch Gradient Descent**.
5. Solve Linear Regression analytically in one step using the **Normal Equation** and compare it with Gradient Descent.

---

## 📚 Study Material & Resources (~2 Hours)

Complete the readings and watch the lectures before diving into the coding notebook:

### 📖 Textbook Readings (*Sheldon M. Ross — Introduction to Probability and Statistics for Engineers and Scientists*)
* **Section 5.5:** Normal Random Variables
* **Section 9.1:** Introduction to Regression
* **Section 9.2:** Least Squares Estimators of the Regression Parameters
* **Section 9.3 *(Optional / Extra)*:** Distribution of the Estimators *(Read this only if you are already comfortable with Normal Distributions)*

### 🎥 Video Lectures
* **Video:** [Normal Distribution](https://youtu.be/CjF_yQ2N638?si=A2DPeV485On7wt_w)
* **Playlist:** [Linear Regression & Math Foundations Playlist](https://youtube.com/playlist?list=PLzMw_44KVqI9EYeGmNO-W9O1PgXReaanW&si=nzHEEKeLEC--rU3B)
* **Required Viewing:** **Videos 1 to 8 + 7 Tutorials**
* **PlayList:** [Gradient Descent](https://youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi&si=aBo8uEGC0OCxUBXl)
* **Required Viewing:** **Videos 1 to 4**

---

## 🧮 Quick Math Cheat Sheet

| Concept | Vectorized Formula | Shape / Notes |
| :--- | :--- | :--- |
| **Prediction (Forward Pass)** | $\hat{y} = Xw + b$ | $X \in \mathbb{R}^{N \times D}$, $w \in \mathbb{R}^{D \times 1}$, $\hat{y} \in \mathbb{R}^{N \times 1}$ |
| **MSE Loss Function** | $J(w, b) = \frac{1}{N} \sum_{i=1}^{N} (\hat{y}^{(i)} - y^{(i)})^2$ | Scalar value measuring prediction error |
| **Weight Gradient** | $\frac{\partial J}{\partial w} = \frac{2}{N} X^T (\hat{y} - y)$ | Same shape as $w$: $(D, 1)$ |
| **Bias Gradient** | $\frac{\partial J}{\partial b} = \frac{2}{N} \sum_{i=1}^{N} (\hat{y}^{(i)} - y^{(i)})$ | Scalar value |
| **Gradient Descent Step** | $w \leftarrow w - \alpha \frac{\partial J}{\partial w}, \quad b \leftarrow b - \alpha \frac{\partial J}{\partial b}$ | $\alpha$ is the learning rate |
| **Normal Equation** | $\theta = (X_b^T X_b)^{-1} X_b^T y$ | Exact closed-form solution ($X_b$ includes a column of `1`s) |

---

## 💻 Hands-On Deliverable (~4 Hours)

1. Open **`Week_01_Linear_Regression.ipynb`** in Google Colab or Jupyter Notebook.
2. Complete all **4 `TODO` blocks** inside the `LinearRegressionGD` class (`predict`, `compute_loss`, gradient computation, and parameter updates).
3. Uncomment and run the **Unit Tests** to verify that your learned weights ($w \approx 3.5$) and bias ($b \approx 4.0$) match the synthetic ground truth.
4. *(Bonus Challenge)* Complete **`TODO 5`** to implement the closed-form `normal_equation()` function and compare its output with your Gradient Descent model.

---

## ✅ Week 1 Submission Checklist
- [ ] Read Sheldon M. Ross Sections 9.1 & 9.2
- [ ] Watched Videos 1–8 from the playlist
- [ ] Passed all unit test assertions in `Week_01_Linear_Regression.ipynb`
- [ ] Generated the **Regression Fit** and **MSE Loss Curve** plots
- [ ] Pushed your completed notebook to your forked GitHub repository before our weekly mentor sync
- [ ] Homework should be Completed.