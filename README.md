# 🧠 Profanity Detection & Text Classification using Machine Learning

## 📌 Overview
This project focuses on building a **text classification system** that detects whether a given comment is **bullying/profane or clean**. It also includes a **real-time profanity censoring feature** using NLP techniques.

The model is trained using **TF-IDF vectorization + Logistic Regression**, combined with a profanity filtering library for text sanitization.

---

## 🎯 Objective
- Detect bullying or profane text from user input
- Classify text into categories: **Bullying / Not Bullying**
- Apply profanity censoring before prediction
- Build a simple NLP-based moderation system

---

## 🛠️ Technologies Used
- Python
- Pandas, NumPy
- Scikit-learn
- TF-IDF Vectorizer
- Logistic Regression
- better-profanity (text censoring library)

---

## ⚙️ Project Workflow

### 1. Data Preprocessing
- Loaded dataset from Excel file
- Extracted features (`Text`) and labels (`Label`)
- Converted text into numerical vectors using **TF-IDF**

### 2. Model Training
- Split dataset into training and testing sets (80/20)
- Trained **Logistic Regression model**
- Learned patterns from text features

### 3. Evaluation
- Evaluated using:
  - Precision
  - Recall
  - F1-score
- Observed class imbalance and label inconsistencies

### 4. Profanity Filtering
- Used `better-profanity` library
- Censored offensive words before prediction
- Combined rule-based + ML approach

---

## 🔍 Model Pipeline
1. User input text
2. Profanity censoring applied
3. TF-IDF vectorization
4. Logistic Regression prediction
5. Output: **Clean / Bullying**

---

## 📊 Results Summary
- Model Accuracy: ~71%
- Performance affected by:
  - Inconsistent label formats
  - Class imbalance
  - Noisy text data

---

## ⚠️ Challenges
- Label inconsistency (multiple variations of same class)
- Class imbalance in dataset
- Some labels were incorrectly formatted
- Model struggles with rare classes

---

## 🚀 Future Improvements
- Clean and standardize dataset labels
- Use advanced models like:
  - Naive Bayes
  - SVM
  - BERT / Transformer-based models
- Improve text preprocessing (stemming, lemmatization)
- Deploy as a real-time moderation system (web app)

---

## 💡 Key Learning
- Importance of clean and consistent labels in NLP
- TF-IDF is effective for basic text classification
- Combining rule-based + ML improves moderation systems
- Real-world NLP requires heavy preprocessing

---
