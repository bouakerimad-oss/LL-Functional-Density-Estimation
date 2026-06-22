# Ridge-Regularised Local Linear Estimator for Functional Conditional Density

This repository contains the complete R code for the simulation study presented in the paper:

**"Local Linear Conditional Density Estimation for Quasi-Associated Functional Data: Theory, Numerical Instability, and Practical Remedies"**
*Imed Bouaker*, Babylonian Journal of Mathematics, 2026.

---

## Overview

The code implements:
- **Nadaraya–Watson (NW)** kernel estimator
- **Standard Local Linear (LL)** estimator (which fails numerically)
- **Ridge-regularised Local Linear (ridge LL)** estimator that restores numerical stability

---

## Requirements

- R (version 3.6 or higher)
- No additional packages required for the core simulation.
- For plotting: `patchwork`, `ggpubr`, `ggplot2`, `dplyr`, `tidyr`

---

## Files

| File | Description |
|------|-------------|
| `simulation_LL_NW_ridge.R` | Main simulation script (500 replications) |
| `plot_panel.R` | Creates the integrated figure panel |
| `density_plot.png` | Example density plot (n=200, ρ=0.6) |
| `boxplot_ise.png` | Boxplot of ISE for ridge LL and NW |
| `simulation_results_panel.png` | Full 2x2 panel of results |

---

## Usage

### 1. Run the simulation:
```r
source("simulation_LL_NW_ridge.R")
