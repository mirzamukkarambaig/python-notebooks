# Linear Regression

Two takes on simple linear regression:

- [linear-regression.ipynb](linear-regression.ipynb) fits scikit-learn's
  `LinearRegression` to a CSV dataset and plots the fitted line on the training
  and test sets. It reads `train.csv` from this folder: every column except the
  last is a feature, and the last column is the target. The dataset isn't included.
- [regression.py](regression.py) does it by hand on a small built-in dataset. It
  works out the slope from the correlation coefficient (using z-scores) and the
  ratio of standard deviations, then prints the percentage error of each point.

Needs `numpy`, `pandas`, `matplotlib`, `scipy` and `scikit-learn`.
