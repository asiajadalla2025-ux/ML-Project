# Red Wine Quality Prediction

## Project Overview

This machine learning project aims to classify red wine samples into two quality categories based on their physicochemical properties.

## Dataset

- Source: [Kaggle – Red Wine Quality](https://www.kaggle.com/datasets/uciml/red-wine-quality-cortez-et-al-2009)
- Original samples: 1,599
- Samples after removing duplicates: 1,359
- Input features: 11
- Target: Binary wine quality classification

### Target Classes

- Class 0: Quality score below 7.
- Class 1: Quality score of 7 or higher.

## Machine Learning Algorithms

1. K-Nearest Neighbors (KNN)
2. Decision Tree

## Methodology

- Dataset understanding and exploratory data analysis.
- Duplicate removal and data preprocessing.
- Stratified 80/20 train-test split.
- Feature scaling using StandardScaler for KNN.
- Stratified 5-fold cross-validation.
- Hyperparameter experiments and GridSearchCV.
- Final model evaluation and comparison.

## Best Hyperparameters

| Parameter | KNN | Decision Tree |
|---|---|---|
| Number of neighbors | 1 | — |
| Distance metric | Manhattan | — |
| Weights | Uniform | — |
| Criterion | — | Entropy |
| Maximum depth | — | 15 |
| Minimum samples split | — | 10 |

## Hyperparameter Tuning Results

| Model | Initial CV F1 | Tuned CV F1 |
|---|---:|---:|
| KNN | 0.3815 | 0.4593 |
| Decision Tree | 0.3940 | 0.4477 |

## Final Test Results

| Metric | KNN | Decision Tree |
|---|---:|---:|
| Accuracy | 86.76% | 84.56% |
| Precision | 51.35% | 43.59% |
| Recall | 51.35% | 45.95% |
| F1-score | 51.35% | 44.74% |
| ROC-AUC | 71.85% | 73.03% |
| Balanced Accuracy | 71.85% | 68.29% |

## Conclusion

KNN was selected based on its higher cross-validation F1-score and achieved better test performance in most evaluation metrics. Hyperparameter tuning improved both classifiers.

Class imbalance remains a limitation of the project.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## How to Run

1. Clone the repository.
2. Create and activate a Python virtual environment.
3. Install the required libraries:

   `pip install -r requirements.txt`

4. Open `notebooks/wine_quality_prediction.ipynb`.
5. Select the Python environment as the notebook kernel.
6. Run all cells.

## Project Structure

- `data/`: Original dataset.
- `notebooks/`: Machine learning implementation.
- `results/`: Exported experimental results.
- `requirements.txt`: Project dependencies.
- `README.md`: Project documentation.

## Academic Information

Machine Learning Course Project

College of Information Technology

Palestine Polytechnic University (PPU)