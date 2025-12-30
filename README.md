# ML Algorithms From Scratch

This repository contains machine learning algorithms implemented from scratch
using pure Python and NumPy, with the goal of understanding the mathematics
behind popular ML models rather than relying on libraries like scikit-learn.

---

## Implemented Algorithms

### 1. Linear Regression (From Scratch)

This implementation uses the **closed-form solution** derived from minimizing
Mean Squared Error (MSE).

#### Mathematical Formulation

Slope (m):
m = Σ(xᵢ − x̄)(yᵢ − ȳ) / Σ(xᵢ − x̄)²

Intercept (b):
b = ȳ − m x̄

Where:
- x̄ = mean of input feature
- ȳ = mean of target values

---

## Key Concepts Covered
- Mean Squared Error minimization
- Covariance and variance
- Closed-form analytical solution
- Difference between analytical solution and gradient descent

---

## Example Usage

An example is included in the repository demonstrating:
- Training the model
- Making predictions
- Visualizing actual vs predicted values

---

## Limitations
- Supports only single-feature linear regression
- Not optimized for large datasets
- No regularization (L1/L2)

---

## Future Work
- Logistic Regression from scratch
- K-Nearest Neighbors (KNN)
- Decision Tree (basic implementation)

---

## Purpose of This Repository
This project is intended for **learning and demonstration purposes** to build
a strong conceptual foundation in machine learning fundamentals.
