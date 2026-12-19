# Rotten Tomatoes Sentiment Classification

## Project Overview

This machine learning final project aims to classify movie reviews as positive or negative using Natural Language Processing (NLP).

## Dataset

- Dataset: Rotten Tomatoes
- Training: 8,530 samples
- Validation: 1,066 samples
- Testing: 1,066 samples

## Machine Learning Models

- Naive Bayes
- Logistic Regression
- Linear SVM
- K-Nearest Neighbors (kNN)

## Validation Results

| Model | Accuracy | F1 Score |
|---|---:|---:|
| Naive Bayes | 78.05% | 77.63% |
| Linear SVM | 76.27% | 76.64% |
| Logistic Regression | 75.89% | 76.18% |
| kNN | 69.89% | 69.92% |

## Final Test Results

- Best Model: Naive Bayes
- Test Accuracy: 81.61%
- Test F1 Score: 81.04%

## Technologies

- Python
- Scikit-learn
- TF-IDF
- Pandas
- Matplotlib

## Dataset Source

https://huggingface.co/datasets/cornell-movie-review-data/rotten_tomatoes

## Course

Machine Learning Final Project  
NTUST CSIE  
Fall 2026
## How to Run

### 1. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 2. Start Jupyter Notebook

```bash
jupyter notebook
```

### 3. Run the experiment

Open `sentiment_analysis.ipynb` and run all cells in order.
