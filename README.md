## **Variance Inflation Factor (VIF) Calculation**

This snippet calculates the **Variance Inflation Factor (VIF)** for selected features in the dataset.  
**VIF** is a measure of **multicollinearity** between independent variables in a regression model. High VIF values indicate that a feature is highly correlated with other features, which can lead to unstable estimates in regression analysis.

**How it works:**
- Selected features: `'Mileage'`, `'Year'`, `'EngineV'`.
- Compute VIF for each feature using `variance_inflation_factor` from **statsmodels**.
- Results are stored in a **DataFrame** showing each feature's VIF value.

**Interpretation:**
- **VIF = 1** → No correlation with other variables  
- **1 < VIF < 5** → Moderate correlation, usually acceptable  
- **VIF > 5 (or 10)** → High correlation, consider removing or investigating  

This helps identify **multicollinearity issues** before building regression models.
