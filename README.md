# 📧 Email Spam Detection using Machine Learning (NLP + TF-IDF)

This project focuses on identifying whether an email message is **spam** or **not spam** using Machine Learning and Natural Language Processing (NLP).  
The model reads raw email text, extracts important words, converts text into numerical features using **TF-IDF**, and then classifies the message using a machine-learning algorithm.

Spam detection is one of the most common NLP applications used in real-world email systems.

---

## 🚀 Project Overview

This project includes:

- Cleaning and preprocessing email text  
- Removing punctuation, stopwords, and noise  
- Converting text to vectors using **TF-IDF**  
- Training ML models (Naïve Bayes / Logistic Regression)  
- Evaluating model performance  
- Making predictions on new unseen email text  

The goal is to understand how NLP techniques work for text classification and how classical ML models detect spam patterns.

---

## 📦 Prerequisites

You need the following libraries (all included in `requirements.txt`):

- Python 3.x  
- Pandas  
- NumPy  
- Scikit-learn  
- NLTK  

Install all dependencies:
Dataset

The dataset contains 5,728 email records, each labeled as:

spam — unwanted / promotional / fraudulent email

ham — legitimate email

Each row contains:

message → email text

spam → classification label (1 = spam, 0 = ham)
Section 1 — Data Preparation

Load dataset

Explore and visualize distributions

Clean text (remove stopwords, lowercase, remove punctuation)

Split into training & testing sets

🔹 Section 2 — Model Building

Use TF-IDF Vectorizer

Train Naïve Bayes or Logistic Regression classifier

Evaluate using:

Accuracy

Precision, Recall, F1-score

Confusion Matrix

🔹 Section 3 — Prediction

Predict spam for custom email messages

Save model for future use
Useful resources for understanding the techniques used:

Introduction to Spam Detection
https://bit.ly/3nwiKtA

Naïve Bayes Classifier
https://bit.ly/3zc9SLH

Model Evaluation Metrics
https://bit.ly/3B12VOO
```sh
pip install -r requirements.txt
