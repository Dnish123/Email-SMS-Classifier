# 📩 Email/SMS Spam Classifier

A machine learning project that classifies messages (emails or SMS) as **Spam** or **Not Spam (Ham)**. This project uses Natural Language Processing (NLP) techniques to clean and process text data, then applies machine learning models for classification.

## 📌 Features

- Classify messages into Spam or Ham
- Text preprocessing with tokenization, stemming, and stopword removal
- TF-IDF vectorization for feature extraction
- Trained with multiple ML models (Naive Bayes, Logistic Regression, etc.)
- Interactive interface using Streamlit

## 🧠 How It Works

1. **Data Cleaning** – Remove punctuation, convert text to lowercase, remove stopwords, apply stemming/lemmatization  
2. **Feature Extraction** – Convert text into numerical vectors using TF-IDF  
3. **Model Training** – Train a classifier (e.g., Multinomial Naive Bayes) on labeled dataset  
4. **Prediction** – Given a new message, the model predicts whether it is Spam or Ham  

## 🛠 Tech Stack

- Python
- Pandas
- Numpy
- Scikit-learn
- NLTK
- Streamlit

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/Email-SMS-Spam-Classifier.git
   cd Email-SMS-Spam-Classifier
2. Install dependencies:
   pip install -r requirements.txt
3.Run the app:
   streamlit run app.py
## 📁 File Structure
   Movie_Recommender_SystemDA/
├── app.py
├── data/
│   └── movies.csv
├── similarity.pkl
├── README.md
└── requirements.txt
