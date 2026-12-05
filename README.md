HI 2022 Term Project: Breast Cancer Prediction
1. Project Overview
This project aims to tackle common steps in predictive supervised machine learning using a health-related dataset. The publicly available Breast Cancer Wisconsin (Diagnostic) dataset was selected. The objective is to predict whether a breast mass is malignant (M) or benign (B) based on features computed from a digitized image of a fine needle aspirate (FNA).

2. Dataset
Source: Kaggle - Breast Cancer Wisconsin (Diagnostic) Data Set
Shape: 569 rows, 32 columns (including ID and target)
Features: 30 numeric features (e.g., radius, texture, perimeter).
Target: diagnosis (M = Malignant, B = Benign).
3. Methodology
Data Cleaning: Removed irrelevant columns (id and empty Unnamed: 32 column).
Data Visualization: Utilized bar chart, scatter chart, pie chart, and heatmap to understand data distribution and feature correlations.
Data Preprocessing:
Encoded target variable (B -> 0, M -> 1).
Applied StandardScaler for data normalization.
Implemented Stratified 10-Fold Cross-Validation.
### 4. Model Evaluation & Results
| Model | Accuracy | Precision | Recall |
| :--- | :--- | :--- | :--- |
| Decision Tree | 92.62% | 92.64% | 92.00% |
| Naïve Bayes | **93.15%** | **93.35%** | **92.41%** |
5. Conclusion & Limitations (Step 7)
Conclusion: Both Decision Tree and Naïve Bayes are effective for this classification task. The Decision Tree provides interpretability (clear decision rules), which is valuable in clinical settings, while Naïve Bayes is computationally efficient. Based on the results, the Naïve Bayes model performed slightly better with an accuracy of 93.15%.

Limitations:

Single Dataset: The models were only tested on the Wisconsin dataset. Generalization to other patient populations requires further validation.
Feature Independence Assumption: Naïve Bayes assumes all features are independent. However, in this dataset, features like radius_mean, perimeter_mean, and area_mean are highly correlated, which slightly limits the Naïve Bayes performance.
No Hyperparameter Tuning: Default parameters were used for both models. Future work could include GridSearchCV to optimize tree depth or smoothing parameters.
Clinical Cost: In medical diagnosis, False Negatives (missing a malignant tumor) are far more costly than False Positives. Future models should prioritize optimizing Recall for the malignant class.
