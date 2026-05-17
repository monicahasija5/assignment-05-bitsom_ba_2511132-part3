# Part 3 - NLP and Sequence Modeling Mini Project

## Project Overview

This project focuses on basic Natural Language Processing (NLP) and sequence modeling techniques using a customer support text classification dataset.

The objective of the project is to understand how text data is cleaned, converted into numerical vectors, and used for machine learning and deep learning models.

The project includes:
- Text preprocessing
- TF-IDF vectorization
- Logistic Regression baseline model
- LSTM sequence model
- Sentiment classification
- Attention and Transformer concepts

---

## Dataset Information

Dataset: Customer Support Text Classification Dataset

Target Column:
- sentiment_label

Classes:
- positive
- neutral
- negative

Important columns used:
- customer_message
- sentiment_label

---

## Tasks Performed

### Task 1 - Dataset Understanding
- Loaded dataset using pandas
- Checked dataset shape and columns
- Verified missing values
- Analyzed class distribution
- Calculated average text length

### Task 2 - Text Preprocessing
Performed:
- Lowercasing
- Removing special characters
- Tokenization
- Stopword removal

### Task 3 - Text Vectorization
Used:
- TF-IDF Vectorization
- Tokenizer-based sequences for LSTM

Text data was converted into numerical vectors because machine learning models cannot directly process raw text.

### Task 4 - Baseline Model
Model used:
- Logistic Regression with TF-IDF

Evaluation:
- Classification report
- Confusion matrix

### Task 5 - Sequence Model
Built an LSTM-based sequence model using:
- Embedding layer
- LSTM layer
- Dense output layer

### Task 6 - Attention and Transformer Reflection
Included explanations about:
- RNN limitations
- LSTM memory handling
- Attention mechanism
- Importance of Transformers in modern NLP

---

## Results

The baseline Logistic Regression model achieved strong sentiment classification performance using TF-IDF features.

The LSTM sequence model also learned text patterns effectively and achieved high validation accuracy.

Generated outputs:
- Confusion matrix
- Sentiment distribution graph
- Sample predictions text file

---

## Folder Structure

part-3-nlp-sequence-modeling/

├── README.md  
├── notebook.ipynb  
├── requirements.txt  
└── results/  
  ├── model_evaluation.png  
  └── sample_predictions.txt

---

## Libraries Used

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- nltk
- tensorflow
