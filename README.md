# 📧 Email Spam Detection

This project focuses on building a Machine Learning model to classify emails as **Spam** or **Not Spam (Ham)** using Natural Language Processing (NLP) techniques. The solution demonstrates end-to-end workflow including data preprocessing, feature extraction, model training, and evaluation.

---

## 🧠 Problem Statement

Email spam is a major problem that affects productivity and security. The goal of this project is to automatically detect spam emails based on their textual content using supervised machine learning.

---

## 📊 Dataset

The dataset consists of labeled email messages with the following columns:

- `label` → spam / ham  
- `text` → email message content  

The dataset is preprocessed to remove unnecessary columns, handle duplicates, and clean text data before model training.

---

## 🛠️ Tech Stack & Libraries

- Python  
- Pandas & NumPy  
- Scikit-learn  
- NLTK  
- Matplotlib & Seaborn  
- TF-IDF Vectorizer  

---

## 🔄 Workflow

### 1. Data Loading
- Load email dataset using Pandas
- Inspect structure and distribution of spam vs ham

### 2. Data Preprocessing
- Drop irrelevant columns
- Rename columns for clarity
- Convert text to lowercase
- Remove punctuation and stopwords
- Remove duplicate entries

### 3. Feature Engineering
- Convert text data into numerical form using **TF-IDF Vectorization**
- Capture important word patterns from email content

### 4. Train-Test Split
- Split dataset into training and testing sets
- Ensure reproducibility using a fixed random state

### 5. Model Training
- Train a **Multinomial Naive Bayes** classifier
- Suitable for text-based probabilistic classification

### 6. Model Evaluation
- Evaluate performance using:
  - Accuracy
  - Precision
  - Recall
  - F1-Score
  - Confusion Matrix

---

## 📈 Results

The trained model performs well in distinguishing spam from legitimate emails, achieving **high accuracy and balanced precision-recall**, demonstrating the effectiveness of TF-IDF with Naive Bayes for text classification problems.

---

## 📊 Visualizations

- Distribution of Spam vs Ham emails
- Confusion Matrix for model performance
- Text-based insights after preprocessing

---

## 💾 Model Saving

The trained model can be saved using `pickle` for future inference and deployment.

---

## 📌 Key Takeaways

- Text preprocessing plays a crucial role in NLP problems
- TF-IDF effectively captures important word patterns
- Naive Bayes is highly effective for spam detection tasks
- Simple models can deliver strong performance with proper feature engineering

---

## 👨‍💻 Author

**Saket Jasuja**

---

## 🚀 Future Improvements

- Experiment with models like Logistic Regression, SVM, or Random Forest
- Use n-grams for better context capture
- Deploy the model using Flask or FastAPI
- Apply deep learning approaches such as LSTM or BERT

---
