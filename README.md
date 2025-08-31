# 🏡 Ames Housing Price Prediction
**Author:** Muhammad Usman  
**Supervisor:** Dr. Zeeshan Usmani\
**Dataset:** Kaggle Housing Price Dataset\
**Date:** 31-08-2025  

---

## 📑 Summary

This report presents the development of machine learning models to predict housing prices using the **Ames Housing Dataset**. The objective was to build a predictive model that achieves **RMSE < 10% of mean house price**, enabling reliable decision support for real estate stakeholders.  

- **Dataset:** ~29,30 properties with 82 features.  
- **Methods:** Data preprocessing, feature engineering, and multiple regression-based models.  
- **Models tested:** Linear Regression, Random Forest, XGBoost.
- **Best model:** **XGBoost**, RMSE ≈ 16441 (~9.6% of mean price).  
- **Key drivers:** Overall Quality, Living Area, Total Square Footage, Bathrooms, and Neighborhood.  
- **Insights:** Property size, quality, and neighborhood location dominate price determination.  

The final model demonstrates strong predictive power, suitable for guiding property valuation.

---

## 1. Introduction

### 1.1 Background  
Accurate housing price prediction is essential for buyers, sellers, and real estate agencies. Traditional valuation methods often rely on expert judgment, which may introduce subjectivity. Machine learning provides a data-driven alternative.  

### 1.2 Objective  
- Develop a predictive model for **Sale Price**.  
- Identify **key features** influencing house value.  
- Achieve RMSE < 10% of mean price.  

---

## 2. Dataset Overview

### 2.1 Description  
The **Ames Housing Dataset** contains detailed records of residential properties sold in Ames.  

- **Rows:** 2930 
- **Features:** 82 (numerical + categorical)  
- **Target Variable:** `SalePrice`  

### 2.2 Sample Features  
- **Lot Area, Neighborhood, Year Built**  
- **Overall Quality, Living Area, Garage Cars**  
- **Basement, Porch, Fireplace**  

### 2.3 Missing Values  
Columns with large missing percentages were removed.  

| Feature       | % Missing |
|---------------|-----------|
| Pool QC       | 99.6%     |
| Misc Feature  | 96.4%     |
| Alley         | 93.2%     |
| Fence         | 80.5%     |

Remaining missing values were imputed:  
- Numerical → median.  
- Categorical → mode.   

---

## 3. Data Preprocessing

### 3.1 Handling Outliers  
Extreme outliers (e.g., houses > 4,000 sq ft) were removed using ±3 standard deviations.  

### 3.2 Feature Engineering  
New variables were created:  
- `TotalSF = TotalBsmtSF + 1stFlrSF + 2ndFlrSF`  
- `TotalBath = FullBath + 0.5 * HalfBath + BsmtFullBath + 0.5 * BsmtHalfBath`  
- `PorchSF = WoodDeckSF + OpenPorchSF + EnclosedPorch + 3SsnPorch + ScreenPorch`  

### 3.3 Encoding Categorical Features  
- One-hot encoding applied to categorical variables.  
- Resulting feature set: >200 predictors.  

---

## 4. Exploratory Data Analysis (EDA)

### 4.1 Correlation Heatmap  
Top correlated features with Sale Price:  
- Overall Quality and Grliving Area (0.88)  
- Living Area (0.71)  
- Garage Cars (0.70)  
- Total Basement SF (0.63)  

**![alt text](image.png)**  

### 4.2 Distribution of Target Variable  
`SalePrice` was right-skewed → log transformation improved normality.  

**(Insert Histogram before & after log transform)**  

---

## 5. Model Development

### 5.1 Baseline: Linear Regression  
- RMSE: ~17164 
- Weak generalization, sensitive to multicollinearity.  

### 5.2 Random Forest  
- RMSE: ~18847 
- Captured nonlinear interactions.  

### 5.3 XGBoost (Tuned)  
- RMSE: ~16441
- ≈ 9.6% of mean Sale Price.  
- Best performing model.  

**Comparison Table**

| Model             | RMSE   | % Error of Mean |
|-------------------|--------|-----------------|
| Linear Regression | 17164 | ~ 10.06%          |
| Random Forest     | 18847 | ~ 11.05%          |
| XGBoost (Tuned)   | 16441 | ~ 9.64% ✅         |

---

## 6. Model Evaluation

### 6.1 Predictions vs Actuals  
Scatterplot shows predictions closely follow 45° reference line.  

**![alt text](image-1.png)**  

### 6.2 Residual Analysis  
Residuals are approximately centered, indicating unbiased predictions.  

**![alt text](image-2.png)**  

### 6.3 Feature Importance (SHAP)  
SHAP analysis revealed top 20 contributors. 

**![alt text](image-3.png)**  

---

## 7. Actionable Pricing Insights

From the model’s interpretability:  

- **Overall Quality** strongly drives value: upgrading build quality yields significant return.  
- **Living Area & Total SF**: every additional 100 sq ft adds ~2% to predicted price.  
- **Bathrooms**: more bathrooms → higher valuation, especially full baths.  
- **Neighborhood**: premium neighborhoods add up to 40% higher pricing.  
- **Outdoor Spaces (Porch, Garage)** add moderate value.  

👉 **Recommendation:** Sellers and agents should highlight property **quality, size, and location** in listings to maximize price. Renovations focusing on bathrooms, living space, and porches are financially justifiable.

---

## 8. Conclusion & Recommendations

- **Best Model:** XGBoost with RMSE ≈ 16,441 (~9.6% error).  
- **Business Impact:** Reliable within ±10% of mean price → practical for real estate valuation.  
- **Recommendations:**  
  - Deploy XGBoost model for real-time pricing guidance.  
  - Use feature insights to guide renovation and marketing strategies.  
- **Future Work:**  
  - Integrate external factors (interest rates, market demand).  
  - Test deep learning models for performance comparison.  

---

## 📎 Appendix

### A. Model Hyperparameters  
- XGBoost: `n_estimators=500, max_depth=6, learning_rate=0.05, subsample=0.8`.  
- Random Forest: `n_estimators=300, max_depth=12`.  

### B. Additional Visualizations  
- Correlation heatmap (all features).  
- SHAP dependence plots.  

### C. Repository Link  
Full code and notebooks available at:  
👉 [GitHub Repository](https://github.com/MuhaammadUsman/Ames-Housing-Prize-Prediction-Kaggle-Dataset)

---
