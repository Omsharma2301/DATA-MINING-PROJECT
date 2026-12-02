# Telecom Customer Churn Prediction System

## 1. Introduction
Customer churn is an important business problem for telecom companies because
losing existing customers can affect revenue and long-term customer relationships.
This project uses data mining and classification techniques to predict whether a
telecom customer is likely to churn.

## 2. Problem Statement
To develop a classification-based Telecom Customer Churn Prediction System using
WEKA-compatible data and compare different machine learning algorithms.

## 3. Objectives
- Prepare telecom customer data for classification.
- Predict the customer churn class.
- Apply J48, Random Forest, Naive Bayes and Logistic Regression.
- Compare model performance using accuracy, precision, recall and F1-score.
- Identify a suitable model for churn prediction.

## 4. Dataset
The dataset contains **2,000 customer records** and 21 attributes.

The target attribute is **Churn**, with two classes:
- Yes
- No

Main attributes include tenure, internet service, contract, payment method,
monthly charges, total charges, technical support, security services and
customer demographic information.

## 5. Data Mining Process
**Dataset → Preprocessing → Feature Selection/Inspection → Classification →
10-Fold Cross Validation → Performance Comparison → Conclusion**

## 6. Algorithms Used
### J48
A decision-tree classifier that creates rules by splitting the data into
different groups.

### Random Forest
An ensemble method that combines multiple decision trees to make predictions.

### Naive Bayes
A probabilistic classification method based on Bayes' theorem.

### Logistic Regression
A statistical classification method used to estimate the probability of a
binary outcome.

## 7. Experimental Setup
- Dataset: Telecom Customer Churn
- Records: 2,000
- Target: Churn
- Validation: 10-fold cross-validation
- Classifiers: J48, Random Forest, Naive Bayes, Logistic Regression

## 8. Results

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| J48 | 82.00% | 0.246 | 0.288 | 0.265 |
| RandomForest | 88.75% | 0.517 | 0.066 | 0.118 |
| NaiveBayes | 64.40% | 0.204 | 0.739 | 0.319 |
| Logistic | 88.70% | 0.500 | 0.084 | 0.144 |

## 9. Best Model
Based on the F1-score in this experiment, **NaiveBayes** provides the
strongest balance between precision and recall among the tested models.

## 10. Confusion Matrix
The individual confusion-matrix result files are available in the
`weka_results` folder.

## 11. Business Interpretation
The model can be used as a decision-support tool to identify customers who may
be at higher risk of leaving. Telecom companies can use such predictions to
prioritize retention campaigns, review contracts and improve customer support.

## 12. Conclusion
This project demonstrates the use of data mining classification algorithms for
telecom customer churn prediction. Four classification methods were compared
using the same dataset and 10-fold validation. The comparison provides a basis
for selecting a model for customer-retention analysis.

## 13. Future Scope
- Use a larger real-world telecom dataset.
- Tune classifier parameters.
- Apply cost-sensitive learning because missing a churn customer may be more
  costly than incorrectly flagging a non-churn customer.
- Develop a dashboard for customer-risk monitoring.
