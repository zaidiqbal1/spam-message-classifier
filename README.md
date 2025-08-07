# 📩 Spam Message Classifier using Machine Learning (Intermediate Level)

This project demonstrates a machine learning-based spam detection system that classifies SMS messages as **Spam** or **Not Spam (Ham)**. It uses natural language processing (NLP) techniques, text vectorization, and supervised learning algorithms.

---

## 🧠 Objective

To apply machine learning and text preprocessing techniques on a real-world SMS dataset to classify messages as spam or ham, evaluate the model, and optionally deploy it for user input.

---

## ✅ Features

- Classifies SMS messages as Spam or Not Spam (Ham)
- Text preprocessing: cleaning, stopwords removal, vectorization
- Model training using Naive Bayes or Logistic Regression
- Accuracy and confusion matrix evaluation
- Displays sample predictions
- Bonus Features:
  - Save model using `joblib` or `pickle`
  - User input via CLI to predict new messages
  - Bar graph of frequent spam words using `matplotlib` or `seaborn`

---

## ⚙️ Technologies Used

- **Python**
- `pandas` – for data handling
- `scikit-learn` – for ML models and preprocessing
- `nltk` or `re` – for text cleaning
- `matplotlib` / `seaborn` – for visualizations (optional)
- `joblib` or `pickle` – for model persistence (optional)

---

## 📂 Dataset

- **SMS Spam Collection Dataset**
  - Available on the [UCI ML Repository](https://archive.ics.uci.edu/ml/datasets/sms+spam+collection) or [Kaggle](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset)
  - Format: A `.tsv` or `.csv` file with `label` (spam/ham) and `message` columns

---

## 🛠 Steps Implemented

1. Load dataset using `pandas`
2. Preprocess text:
   - Convert to lowercase
   - Remove punctuation and stopwords
3. Feature Extraction:
   - `CountVectorizer` or `TfidfVectorizer`
4. Train-test split
5. Train ML model:
   - Naive Bayes or Logistic Regression
6. Predict on test set
7. Evaluate:
   - Accuracy score
   - Confusion matrix (optional)
   - Show 5+ sample predictions
8. (Bonus) Save model, CLI input, word frequency graph

---

## 📝 Example Output

```text
Message: "Congratulations! You've won a $1,000 gift card. Click now!"
Prediction: Spam

Message: "Hey, what time is the meeting today?"
Prediction: Not Spam

Test Accuracy: 94%
