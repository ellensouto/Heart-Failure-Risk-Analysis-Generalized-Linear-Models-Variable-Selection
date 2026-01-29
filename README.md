```markdown
# Heart Failure Risk Analysis: Generalized Linear Models & Variable Selection

## 1. Business Problem
Heart failure remains a leading cause of mortality worldwide. Identifying which clinical biomarkers and demographic factors are the primary drivers of death (Event) is essential for developing predictive tools and clinical decision-support systems. The goal of this project is to build a robust, parsimonious statistical model to explain patient outcomes using a dataset of 298 clinical records.

## 2. Context
The analysis is based on the `Heart.txt` dataset, which includes 299 patients (reduced to 298 after data cleaning). 
* **Target Variable:** `Event` (Binary: 1 = Death, 0 = Survival).
* **Predictors:** Age, Ejection Fraction, Serum Creatinine, Serum Sodium, CPK, Platelets, and categorical factors (Diabetes, Smoking, Gender, Anaemia, High Blood Pressure).

## 3. Analysis Assumptions
To conduct this analysis, the following assumptions were made:
* **Distributional Family:** The response variable follows a **Binomial distribution**.
* **Link Function:** The **Logit link function** is used to model the log-odds of mortality.
* **Independence:** Observations are independent.
* **Linearity:** Continuous predictors have a linear relationship with the log-odds of the outcome.

## 4. Solution Strategy
The project follows a rigorous statistical modeling workflow:

| Step | Description |
| :--- | :--- |
| **Exploratory Data Analysis (EDA)** | Distribution analysis via boxplots and Chi-squared tests for categorical associations. |
| **Saturated Model Fitting** | Fitting a GLM with all available predictors to understand global dynamics. |
| **Variable Selection (Stepwise)** | Automatic selection using the AIC (Akaike Information Criterion) to find a local optimum. |
| **Variable Selection (LASSO)** | Regularized regression using cross-validation (1-se criterion) to handle complexity and potential multicollinearity. |
| **Model Comparison** | Likelihood Ratio Tests (ANOVA) were performed to justify the reduction in dimensionality. |
| **Diagnostic Validation** | Residual analysis using Half-Normal plots (simulated envelopes) and Cook’s Distance. |



## 5. Key Insights
* **Primary Risk Drivers:** Age, Ejection Fraction, and Serum Creatinine are the only statistically significant predictors at the 5% level.
* **Ejection Fraction as Protection:** Every 1% increase in ejection fraction reduces the odds of death by **6.7%** ($OR = 0.933$).
* **Creatinine as Severity Marker:** An increase of 1 mg/dL in serum creatinine is associated with a **93.8%** increase in the odds of death ($OR = 1.938$).
* **Model Parsimony:** Variable selection proved that factors like Diabetes and Smoking, while clinically interesting, did not add significant explanatory power to this specific sample.

## 6. Technical Implementation (R Code)

### Logistic Regression & LASSO Selection
```r
# GLM fitting with Logit link
model_final <- glm(Event ~ Age + Ejection.Fraction + Creatinine, 
                   family = binomial(link = "logit"), data = heart_data)

# LASSO Regularization using glmnet
library(glmnet)
x <- as.matrix(heart_data[, -target_index])
y <- heart_data$Event
cv_lasso <- cv.glmnet(x, y, family = "binomial")
best_lambda <- cv_lasso$lambda.1se
coef(cv_lasso, s = "lambda.1se")

```

### Model Performance (AUC/ROC)

The final model achieved an **AUC of 0.78**, indicating good discriminative power.

## 7. Results Summary

The final estimated equation for the log-odds of death is:
$$ \ln\left(\frac{\pi_i}{1-\pi_i}\right) = -2.381 + 0.052 \cdot \text{Age} - 0.069 \cdot \text{Ejection Fraction} + 0.662 \cdot \text{Creatinine} $$

## 8. Model Diagnostics

* **Half-Normal Plot:** 100% of the deviance residuals remained within the 95% simulated envelopes, confirming a perfect fit for the Binomial assumption.
* **Influence:** No observations exceeded a Cook's Distance of 0.5, ensuring the coefficients are robust and not skewed by outliers.

## 9. Next Steps

* **Calibration Analysis:** Perform a Hosmer-Lemeshow test to verify the calibration of predicted probabilities.
* **External Validation:** Test the model's coefficients against other heart failure datasets (e.g., UCI Machine Learning Repository).

```

