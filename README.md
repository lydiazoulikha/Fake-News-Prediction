
# Fake News Detection Using Machine Learning

## Project Overview

The objective of this project is to develop a Machine Learning model capable of classifying news articles as either **fake or authentic**.

This is a binary classification problem because the target variable contains two possible classes:

- **1** = Fake News
- **0** = Authentic News

A **Logistic Regression** model was selected because it is well suited to binary classification tasks. It learns patterns from textual features and predicts which of the two categories a news article belongs to.

## NLP & Text Preprocessing

Since the dataset contains textual information, an NLP preprocessing pipeline was implemented to prepare the data for classification.

The pipeline includes:

- **Text Cleaning:** Removing special characters, punctuation, and unnecessary symbols using Regular Expressions.
- **Lowercasing:** Converting all text into lowercase for consistency.
- **Stop Word Removal:** Removing common words that provide limited information for classification.
- **Stemming:** Using the Porter Stemmer to reduce words to their root forms.
- **TF-IDF Vectorization:** Using `TfidfVectorizer` to transform processed text into numerical features based on the importance of words in the dataset.

The author and title of each article were combined to create the textual input used by the model.

## Model & Evaluation

- **Algorithm:** Logistic Regression
- **Task:** Binary Classification
- **Feature Extraction:** TF-IDF Vectorization
- **Data Splitting:** 80% training / 20% testing
- **Evaluation Metrics:** Accuracy and Confusion Matrix

The model was evaluated on unseen test data to assess its ability to distinguish between fake and authentic news articles.

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Regular Expressions (re)
- Matplotlib
- Pickle

## Dataset & Attribution

The dataset used in this project was obtained through a YouTube tutorial for educational and learning purposes.

I do not claim ownership of the dataset or its contents. All rights, ownership, and intellectual property associated with the original dataset remain with their respective owners and creators.

This project is an independent educational implementation and is not affiliated with or endorsed by the original tutorial creator.

For information about the dataset's original source, licensing, and usage permissions, please refer to the original tutorial and the dataset's applicable terms and conditions.

## Disclaimer

This project was developed strictly for educational purposes as part of my learning journey in Machine Learning and Natural Language Processing (NLP).

It is not intended to serve as a definitive fact-checking system or to replace professional journalism and independent verification.
