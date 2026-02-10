# Linear Regression & Polynomial Fitting

Manual and NumPy/SciPy linear regression & polynomial curve fitting on small datasets — with step-by-step math, Matplotlib visualizations, and R² evaluation.

## What's Inside

| Section | Description |
|---------|-------------|
| **Manual Least-Squares** | Computes Sxx, Syy, Sxy, slope, intercept, and Pearson correlation `r` by hand using raw sums |
| **NumPy polyfit/polyval** | Fits polynomials of degree 1–6 and evaluates predicted values |
| **Matplotlib Plots** | Scatter plots, fitted curves, and visual comparison of polynomial degrees |
| **Residuals & R²** | Calculates residual sum of squares and coefficient of determination to assess fit quality |
| **SciPy Validation** | Uses `scipy.stats.linregress` and `pearsonr` to cross-check manual results |

## Datasets

- **Example 1:** 7 data points — used for manual formula walkthrough and higher-degree polynomial comparison
- **Example 2:** 11 data points with periodic/noisy pattern — demonstrates how polynomial degree affects fit and overfitting risk

## Key Concepts Covered

- Pearson correlation coefficient (`r`) and its interpretation
- Coefficient of determination (`R²`) and model comparison
- Overfitting with high-degree polynomials on small datasets
- Vectorized computation with NumPy vs. manual loops

## Requirements

```
numpy
matplotlib
scipy
```

Install with:

```bash
pip install numpy matplotlib scipy
```

## Usage

```bash
jupyter notebook "linear regression.ipynb"
```

Run cells sequentially — each section builds on variables from previous cells.

## License

MIT
