# 🎬 Sentiment Analysis on Movie Reviews with K-Means Clustering

## 📄 Project Overview
This project performs sentiment analysis on the NLTK Movie Reviews dataset. It involves a complete Natural Language Processing (NLP) pipeline, from text preprocessing to model training, evaluation, and clustering. The primary goal is to build classification models that can accurately predict whether a movie review is positive or negative and to use unsupervised clustering to group similar reviews.

---

## ✨ Key Features
- **Text Preprocessing:** Implemented a robust text cleaning pipeline including lowercasing, tokenization, stopword removal, and lemmatization.
- **Feature Engineering:** Converted cleaned text data into numerical features using the TF-IDF (Term Frequency-Inverse Document Frequency) technique.
- **Sentiment Classification:** Trained and evaluated two different machine learning models:
  - Multinomial Naive Bayes
  - Logistic Regression
- **Unsupervised Clustering:** Applied K-Means clustering to group the reviews into two distinct clusters, demonstrating an unsupervised approach to text data.
- **Model Evaluation:** Assessed model performance using accuracy, a confusion matrix, and a detailed classification report.
- **Prediction Function:** Created a simple function to predict the sentiment of any custom movie review text.
- **Model Persistence:** Saved the trained Logistic Regression model, Naive Bayes model, and the TF-IDF vectorizer using `joblib` for future use.

---

## 📊 Models & Performance
The project compares two classification models. The Logistic Regression model slightly outperformed the Naive Bayes model.

| Model | Accuracy |
| :--- | :---: |
| Multinomial Naive Bayes | 81.0% |
| **Logistic Regression** | **82.0%** |

Below is the confusion matrix for the Logistic Regression model, showing its performance on the test set.

![Confusion Matrix](confusion_matrix.png)

---

## 💻 Technologies Used
- **Python 3**
- **Libraries:**
  - NLTK (Natural Language Toolkit)
  - Scikit-learn
  - Pandas
  - NumPy
  - Matplotlib & Seaborn (for visualization)
  - Joblib (for model saving)
- **Jupyter Notebook**

---

## 🚀 How to Run This Project
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/YourUsername/YourRepositoryName.git](https://github.com/YourUsername/YourRepositoryName.git)
