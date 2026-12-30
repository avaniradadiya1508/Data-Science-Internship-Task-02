# Task 02: Train and Compare Machine Learning Models

## Internship
Data Science and Machine Learning Internship – UpStartInterns

## Objective
The objective of this task was to train and compare three different machine learning algorithms on the same dataset and evaluate their performance using multiple metrics.

## Dataset
Breast Cancer Wisconsin Dataset from Scikit-learn.

- Total records: 569
- Features: 30
- Training records: 455
- Testing records: 114
- Train-test split: 80:20

## Machine Learning Models
The following algorithms were trained:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

All three models used the same training and testing datasets.

## Evaluation Metrics
The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score

## Results

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.9825 | 0.9825 | 0.9825 | 0.9825 |
| Decision Tree | 0.9123 | 0.9161 | 0.9123 | 0.9130 |
| Random Forest | 0.9561 | 0.9561 | 0.9561 | 0.9560 |

## Conclusion
Logistic Regression achieved the best performance among the three models, with 98.25% accuracy and an F1-score of 98.25%.

Random Forest achieved 95.61% accuracy, while Decision Tree achieved 91.23%.

## Tools and Libraries
- Python
- Jupyter Notebook / Google Colab
- Pandas
- Scikit-learn
- Matplotlib

## How to Run
1. Download or clone this repository.
2. Open `Task02_Train_and_Compare_Models.ipynb` in Google Colab or Jupyter Notebook.
3. Run the notebook cells from top to bottom.

The dataset is loaded directly from Scikit-learn, so no separate dataset download is required.
