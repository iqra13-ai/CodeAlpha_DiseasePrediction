# CodeAlpha Disease Prediction

Machine Learning internship project at CodeAlpha.

## Objective
Predict whether a tumor is malignant or benign from patient measurements.

## Dataset
Breast Cancer Wisconsin dataset (569 samples, 30 features), loaded from scikit-learn.

## Approach
1. Exploratory data analysis (class balance, correlation heatmap)
2. Train/test split (80/20, stratified)
3. Feature scaling with StandardScaler
4. Trained Logistic Regression, Random Forest, and SVM
5. Evaluated with Accuracy, Precision, Recall, F1-Score, and ROC-AUC

## Results
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.982 | 0.986 | 0.986 | 0.986 | 0.995 |
| Random Forest | 0.956 | 0.959 | 0.972 | 0.966 | 0.993 |
| SVM | 0.982 | 0.986 | 0.986 | 0.986 | 0.995 |

## Key Findings
- Logistic Regression and SVM tied as the best models; Random Forest was slightly behind.
- Random Forest correctly classified 109 of 114 test patients (3 malignant cases missed, 2 false alarms).
- The model relied most on worst perimeter, worst area, and worst concave points, all of which describe tumor size or shape irregularity.

## How to Run
1. Open the notebook in Google Colab or Jupyter
2. Run all cells

## Tools
Python, pandas, scikit-learn, matplotlib, seaborn