# Insurance Claim Fraud Detection

## About the Project
This project uses machine learning to identify potentially fraudulent vehicle insurance claims. It explores how classification models can help identify suspicious insurance claims.

## Dataset
- Vehicle Insurance Claim Fraud Detection
- 15,420 records
- 33 columns
- Target variable: `FraudFound_P`

## Tools & Technologies
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Google Colab

## Machine Learning Models
- Logistic Regression
- Random Forest Classifier

## Project Workflow
1. Data loading and exploration
2. Data cleaning and preprocessing
3. Handling imbalanced data
4. Model training
5. Model evaluation
6. Precision-recall analysis
7. Threshold tuning
8. Feature importance analysis

## Final Model Results

Random Forest Classifier:

| Metric | Score |
|---|---:|
| Accuracy | 83.01% |
| Precision | 17.71% |
| Recall | 50.27% |
| F1 Score | 26.20% |
| ROC-AUC | 83.01% |

The model detected 93 out of 185 fraudulent claims in the test dataset.

## Project File
- `Insurance_Claim_Fraud_Detection.ipynb` – Complete notebook containing the code, analysis, experiments and model evaluation.

## Conclusion
Through this project, I explored machine learning classification, imbalanced datasets, model evaluation and threshold selection for insurance fraud detection.
