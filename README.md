# AI_MI_Intern_T4
# Adult Income Dataset

This project involves the analysis and preprocessing of the **Adult Income** dataset, commonly used for binary classification tasks. The primary goal is to predict whether an individual's annual income exceeds **$50,000** based on various demographic and employment-related features.

# Dataset Overview
* **Total Samples:** 48,842
* **Number of Features:** 14 (6 numerical, 8 categorical)
* **Target Variable:** `income` (Categories: `<=50K`, `>50K`)
#  Features Information
## Numerical Features
* **age**: The age of the individual.
* **fnlwgt**: Final weight; the number of people the census believes the entry represents.
* **educational-num**: The number of years of education in total.
* **capital-gain**: Capital gains recorded.
* **capital-loss**: Capital losses recorded.
* **hours-per-week**: Hours worked per week.
## Categorical Features
* **workclass**: Private, Self-emp-not-inc, Self-emp-inc, Federal-gov, Local-gov, State-gov, Without-pay, Never-worked.
* **education**: Highest level of education achieved (Bachelors, HS-grad, etc.).
* **marital-status**: Marital status of the individual.
* **occupation**: Professional field (Tech-support, Craft-repair, Sales, etc.).
* **relationship**: Relationship status (Husband, Wife, Own-child, etc.).
* **race**: White, Black, Asian-Pac-Islander, Amer-Indian-Eskimo, Other.
* **gender**: Male, Female.
* **native-country**: Country of origin.
#  Data Preprocessing Steps
The following preprocessing steps were implemented to make the data model-ready:
1. **Cleaning**: Handling of missing values (represented as `?` in the raw data).
2. **Ordinal Encoding**: Mapping the `education` feature to numerical values to preserve the inherent hierarchy.
3. **One-Hot Encoding**: Transforming nominal categorical variables (e.g., `race`, `occupation`) into binary dummy variables.
4. **Feature Scaling**: Applying `StandardScaler` to numerical features to ensure zero mean and unit variance, which is essential for gradient-based models like Logistic Regression.

# Model Performance Insights
Initial testing shows that feature scaling significantly impacts performance:
* **Gradient-based models (Logistic Regression)**: Showed a massive reduction in training time (approx. 10x faster) and a slight boost in accuracy after scaling.
* **Tree-based models (Random Forest)**: Remained stable with or without scaling, maintaining a consistent accuracy of approximately 85%.

*File included:** `adult.csv` (Original Dataset)
