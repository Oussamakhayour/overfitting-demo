# Overfitting Demo: Polynomial Regression, Ridge & Lasso

## Description

This project demonstrates the concept of **overfitting** in polynomial regression and explores how **Ridge** and **Lasso** regularization techniques can help mitigate it.  

We generate a synthetic dataset based on a sinusoidal function:

$$
y = \sin(4x) + \epsilon
$$

where \( \epsilon \) is Gaussian noise. The project shows how high-degree polynomials can overfit the data and produce extreme coefficient values, and how regularization can stabilize the model.

---

## Dataset

- The dataset consists of **30 points**.
- Input: `X1` (random values in [0,1)).
- Output: `Y` (sinusoidal values with Gaussian noise).
- Data is generated synthetically within the notebook.

---

## Features

1. **Polynomial Regression**
   - Fit polynomials of degree 2, 4, and 16.
   - Visualize overfitting effects with high-degree polynomials.
   - Print learned polynomial coefficients.

2. **Ridge Regression (L2 Regularization)**
   - Adds a penalty proportional to the square of the coefficients.
   - Stabilizes high-degree polynomial fits.
   - Explore different penalty strengths (lambda).
   - Use Leave-One-Out (LOO) cross-validation to select optimal lambda.

3. **Lasso Regression (L1 Regularization)**
   - Adds a penalty proportional to the absolute value of the coefficients.
   - Shrinks some coefficients exactly to zero, performing feature selection.
   - Compare different penalty strengths and their effect on sparsity.

---

## Implementation

- **Language:** Python 3
- **Libraries Used:**
  - `numpy`
  - `pandas`
  - `matplotlib`
  - `scikit-learn`
- **Notebook:** `overfitting_demo.ipynb` contains:
  - Data generation
  - Polynomial feature creation
  - Polynomial regression
  - Ridge regression with LOO CV
  - Lasso regression exploration
  - Visualization of fits and coefficients

---

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/overfitting-demo.git
cd overfitting-demo
