# IMDB Sentiment Analysis using NLP

This project performs sentiment analysis on IMDB movie reviews.

## Dataset

- **Dataset Name:** IMDB Dataset of 50K Movie Reviews
- **Source Repository:** Ankit152/IMDB-sentiment-analysis
- **Original Dataset:** IMDB Large Movie Review Dataset
- **File Used:** IMDBDataset.csv

## Dataset Description

The dataset contains 50,000 movie reviews from IMDB.

It has two columns:

- `review` — text written by users about a movie
- `sentiment` — review label: `positive` or `negative`

The dataset contains:

- 25,000 positive reviews
- 25,000 negative reviews

## Project Steps

1. Load the IMDB dataset
2. Clean the text
3. Perform tokenization
4. Remove stop words
5. Apply stemming using Porter Stemmer
6. Convert text into TF-IDF vectors
7. Train a Multinomial Naive Bayes classifier
8. Evaluate the model using accuracy and classification report

## Libraries Used

- Python
- NLTK
- Scikit-learn
- Pandas

## Model

- **Vectorization:** TF-IDF
- **Classifier:** Multinomial Naive Bayes
- **Task:** Positive or Negative sentiment classification

## Dataset Credit

This project uses the IMDB Dataset of 50K Movie Reviews for educational purposes.

Dataset source:
https://github.com/Ankit152/IMDB-sentiment-analysis