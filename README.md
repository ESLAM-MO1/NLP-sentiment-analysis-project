#  NLP Sentiment Analysis Project

Sentiment analysis on 50,000 IMDB movie reviews using Python and NLP techniques.

# Dataset
- **Source:** [IMDB Dataset - Kaggle](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)
- **Size:** 50,000 reviews (25k Positive + 25k Negative)

# Tools & Libraries
- Python, pandas, NLTK
- scikit-learn (TF-IDF, Logistic Regression, Naive Bayes, LinearSVC)
- Matplotlib, Seaborn, joblib

# Project Steps
- Text cleaning & preprocessing (tokenization, stopwords, lemmatization)
- TF-IDF feature extraction (20,000 features + bigrams)
- Model training & comparison (3 models)
- Evaluation (accuracy, confusion matrix, cross-validation)
- Feature importance (top positive & negative words)
- Model saving for deployment

# Results
| Model | Accuracy |
|-------|----------|
| Logistic Regression | ~90% |
| Naive Bayes | ~87% |
| Linear SVM | ~89% |

**Best Model:** Logistic Regression with TF-IDF

# Author
islam mohamed