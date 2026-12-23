# Student Dropout Prediction Using Machine Learning

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Knocller/student-dropout-prediction/blob/main/Student_Dropout_Prediction.ipynb)

## Project Overview

This project uses machine learning to predict student withdrawal from courses, comparing classification models and evaluating the impact of class imbalance.

## Dataset

- **Source:** Open University Learning Analytics Dataset (OULAD)
- **Records:** 32,593 student-course records
- **Columns:** 12
- **Task:** Binary classification
- **Target:** Student withdrawal

## Technologies Used

Python | Pandas | Matplotlib | Seaborn | Scikit-learn | Google Colab

## Project Workflow

- Exploratory data analysis
- Missing value handling
- Feature selection and categorical encoding
- Student-group-aware train/test splitting
- Class imbalance handling
- Model training and evaluation
- Five-fold grouped cross-validation

## Model Performance

| Model | Accuracy | Recall | F1-Score |
|---|---:|---:|---:|
| Logistic Regression | 69.99% | 10.23% | 17.08% |
| Balanced Logistic Regression | 63.02% | 56.68% | 48.08% |
| Decision Tree | 58.80% | 62.40% | 47.79% |

Recall and F1-score refer to the withdrawal class.

## Key Findings

- Class balancing improved withdrawal recall from 10.23% to 56.68%.
- Decision Tree achieved the highest withdrawal recall at 62.40%.
- Balanced Logistic Regression achieved the highest withdrawal F1-score at 48.08%.
- Zero student overlap was verified between training and testing sets.

## How to Run

1. Open the notebook using the Colab badge above.
2. Download the OULAD dataset.
3. Upload studentInfo.csv when prompted.
4. Run all notebook cells in sequence.

## Limitations

The models use demographic and academic background information. Further validation is required before real-world educational use.

## Future Improvements

- Incorporate student engagement data.
- Explore Random Forest and gradient boosting.
- Perform hyperparameter tuning.
- Evaluate fairness across demographic groups.

## Author

**Rohan**

Computer Science Undergraduate | Data Science & AI

[GitHub Profile](https://github.com/Knocller)
