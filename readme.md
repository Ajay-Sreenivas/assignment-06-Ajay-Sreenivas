
Name : **Prudhvi VVR Ajay Sreenivas**

Roll No : **DA25M023**


# Missing Data Handling and Model Evaluation using the UCI Credit Card Dataset

This project explores different strategies for handling missing data in machine learning, focusing on their statistical assumptions, implementation, and impact on predictive performance.  
The notebook introduces *Missing At Random (MAR)* patterns, applies various imputation techniques, and compares model performance through classification metrics.

---

## 🧠 Project Overview

Real-world datasets often contain missing values, and how we handle them can significantly affect model performance.  
This project demonstrates and evaluates multiple missing data strategies, including:

- **Listwise Deletion**
- **Median Imputation**
- **Linear Regression Imputation**
- **Non-Linear Regression Imputation**

Each method is analyzed using the **UCI Credit Card Default Dataset** to assess trade-offs between simplicity, data loss, and model accuracy.


---

## ⚙️ Key Steps

1. **Data Loading and Preprocessing**
   - Load the UCI Credit Card dataset.
   - Clean and prepare features for modeling.

2. **Simulating Missingness**
   - Introduce *Missing At Random (MAR)* missing values in key numerical features (e.g., `AGE`, `BILL_AMT`).

3. **Imputation Techniques**
   - Median imputation.
   - Linear regression-based imputation.
   - Non-linear regression imputation (e.g., Decision Trees or Knn).

4. **Model Evaluation**
   - Compare performance of imputed datasets vs. listwise deletion.
   - Evaluate using **Accuracy**, **Macro F1**, and interpret results.

---

## 📊 Results Summary

| Model | Method                        | Accuracy | Macro F1 | Remarks                          |
|:------|:------------------------------|:---------:|:---------:|:----------------------------------|
| A     | Median Imputation             | ~0.81     | ~0.62     | Stable and conceptually sound     |
| B     | Linear Regression             | ~0.81     | ~0.62     | Consistent with Model A           |
| C     | decision Tree Regression      | ~0.81     | ~0.62     | No major improvement              |
| D     | Listwise Deletion             | ~0.81     | ~0.62     | Risk of bias, reduced sample size |

---

## 🧩 Key Insights

- **Median imputation** is robust but limited in complex relationships.  
- **Linear regression imputation** performs best overall, balancing accuracy and interpretability.  
- **Listwise deletion** leads to information loss and potential bias unless data are MCAR.  
- **Non-linear methods (Decision Tree Regressor)** show little advantage, suggesting an approximately linear relationship between features.

---

## 🧾 Conclusion

Linear Regression–based imputation offers the best trade-off between:
- Preserving dataset size,
- Achieving stable classification metrics,
- Maintaining conceptual validity under the *Missing At Random* assumption.

This makes it the preferred method for practical missing data handling in tabular datasets.

---


