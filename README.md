# Addressing Thyroid Diagnosis Prediction: Can we predict thyroid disease diagnosis? 

---

## Introduction & Business Need
Thyroid disorders affect approximately **200 million people worldwide**. Traditional diagnostic methods, which rely heavily on clinical expertise, can result in **high false-negative rates** and diagnostic delays.  

This project explores the use of **machine learning** to:  
- Provide **data-driven insights**.  
- Enhance diagnostic accuracy for **hyperthyroid**, **hypothyroid**, and **negative** classifications.  
- Potentially aid in **healthcare cost reductions**.

---

## Project Objectives
The key objectives of this project were to:

- **Develop a Predictive Model**  
  Design and implement machine learning models to classify patients into thyroid diagnostic categories with high accuracy.

- **Feature Importance Analysis**  
  Identify key diagnostic indicators (e.g., **TSH, T3, and T4U levels**) that significantly contribute to accurate predictions.

- **Performance Evaluation**  
  Compare the performance of various machine learning models using metrics such as **accuracy, precision, recall, and F1-score**.

- **Provide Business Insights**  
  Translate model results into actionable recommendations for healthcare providers, focusing on **efficiency**, **diagnostic consistency**, and **cost reduction**.

---

## Dataset
- **Source**: Thyroid disease dataset from the **UCI Machine Learning Repository**.  
- **Size**: 9,172 patient records with 31 attributes.  
- **Features**: Thyroid function tests, patient demographics, and medical history.  

### Key Challenges
- Class imbalance.  
- Overlapping indicators.  
- Missing values.  

---

## Methodology & Technical Approach
The project followed the **CRISP-DM (Cross-Industry Standard Process for Data Mining)** framework.

### Data Preparation
- **Data Cleaning**:  
  - Random imputation for numeric values.  
  - Mode-based imputation for categorical values.  
  - Dropped *TBG* column (96.2% missing).  
  - Ages >100 filtered as outliers.  

- **Feature Engineering**:  
  - Created *TSH_T3 interaction* and *FTI_Ratio* features to capture complex hormonal relationships.  

- **Scaling & Normalisation**:  
  - Applied **Z-score normalisation** to numeric features.  
  - Target variable consolidated into three groups: **Negative**, **Hyperthyroid**, **Hypothyroid**.  
  - Applied **downsampling** to mitigate class imbalance.  

- **Data Split**:  
  - 60% training, 20% testing, 20% validation.  

---

## Tools and Libraries
- **R**: Dataset loading, processing, and cleaning.  
- **Python**: Model training, evaluation, and visualisation.  
- **Scikit-learn**: Machine learning algorithms and hyperparameter optimisation.  

---

## Modelling
The following supervised learning models were implemented and compared:

- **Random Forest**: Ensemble method with hyperparameter optimisation strategies.  
- **Multi-Layer Perceptron (MLP)**: Neural network for non-linear relationships.  
- **Gradient Boost**: Strong performance in capturing subtle patterns.  
- **Support Vector Machine (SVM)**: Used kernel functions for complex separability.  
- **Logistic Regression**: Baseline model for multi-class classification.  
- **K-Nearest Neighbours (KNN)**: Instance-based learning approach.  

---

## Conclusion & Key Findings
- **Random Forest** was the best performer, achieving:  
  - **Precision**: 0.9586  
  - **Recall**: 0.9574  
  - Surpassed the project success criterion of **>90% accuracy**.  
- High **ROC-AUC scores (0.9693 – 0.9921)** confirmed strong discriminatory power across models.  

### Key Insights
- **Model Complexity**:  
  Random Forest and MLP delivered superior performance but required more computational resources. Logistic Regression and KNN provided acceptable baseline performance for constrained environments.  

- **Feature Importance**:  
  A reduced feature set of **15 variables** was sufficient for reliable predictions. *TSH, T3, and FTI* were the most influential predictors.  

- **Data Distribution**:  
  *TSH measurements* showed a **right-skewed distribution** with significant outliers, reflecting the variability in thyroid hormone levels.  

---

## Future Work Suggestions
- Enhanced feature parity in the JavaScript feature engineering pipeline.  
- More robust interaction with thyroid-related datasets.  
- Model updates and automated retraining to adapt to new medical data.  
- Improved **explainability features** to support healthcare practitioners.  
