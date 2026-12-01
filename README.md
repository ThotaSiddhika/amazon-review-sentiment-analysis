# 💬 Amazon Review Sentiment Analysis
### Turning Customer Reviews into Meaningful Insights with NLP

Every customer review tells a story. Some express satisfaction, others highlight problems, and some simply share an opinion.

But when there are hundreds of reviews to read, understanding the overall customer experience becomes difficult.

This project uses **Natural Language Processing (NLP) and Machine Learning** to automatically classify Amazon mobile product reviews into three sentiment categories: Positive, Neutral, and Negative.

I also built an interactive Streamlit application where users can analyze individual reviews or upload multiple reviews for bulk sentiment classification.

## 🌐 Try the Application

https://amazon-review-sentiment-analysis-nlp.streamlit.app/


## 🎯 What I Built

The project combines text preprocessing, feature extraction, and machine learning to understand the sentiment expressed in customer reviews.

Key features include:

- Classifying reviews as Positive, Neutral, or Negative.
- Analyzing individual reviews using their title and review text.
- Processing multiple reviews through CSV or Excel uploads.
- Displaying sentiment counts and distribution.
- Viewing detailed classification results.
- Downloading processed results as a CSV file.

## 🔬 From Raw Text to Sentiment

Before a machine learning model can understand customer reviews, the text needs to be converted into a numerical representation.

Here's the approach I followed:

**1. Text Preprocessing**

Cleaned the review text by:
- Converting text to lowercase.
- Removing URLs and HTML tags.
- Removing unnecessary special characters.
- Removing stopwords while preserving important negation words such as "not" and "never".
- Applying lemmatization to reduce words to their base forms.

**2. Feature Extraction – TF-IDF**

Used Term Frequency–Inverse Document Frequency (TF-IDF) to convert cleaned review text into numerical features.

The implementation uses unigrams and bigrams, allowing the model to consider both individual words and two-word combinations.

**3. Model Development**

Experimented with different machine learning classifiers, including:

- Multinomial Naive Bayes
- Linear Support Vector Machine (Linear SVM)

After comparing the approaches, I used Linear SVM as the classifier in the deployed application.

**4. Sentiment Classification**

The model predicts one of three sentiment categories:

| Sentiment | Meaning |
|---|---|
| Positive | Expresses satisfaction or a favorable opinion |
| Neutral | Expresses a relatively neutral opinion |
| Negative | Expresses dissatisfaction or an unfavorable opinion |

## 📊 Model Evaluation

During experimentation, I evaluated different classifiers using classification metrics.

- **Linear SVM:** Macro F1-score of 64.49%.
- **Naive Bayes:** Accuracy of 78.82%.

These are different evaluation metrics, so they should not be compared directly. Linear SVM was used in the final application.

## 🖥️ Inside the Streamlit Application

The application provides two ways to analyze reviews.

**Single Review Analysis**

- Enter a review title and review description.
- Click the Analyze Sentiment button.
- View the predicted sentiment.
- View the model's relative confidence score when available.

**Bulk Review Analysis**

- Upload a CSV or Excel file.
- Select the review title column (optional).
- Select the review text column.
- Process all uploaded reviews.
- View Positive, Neutral, and Negative review counts.
- Explore the sentiment distribution and detailed predictions.
- Download the classified results as a CSV file.

## 🗂️ Project Files

```text
amazon-review-sentiment-analysis/
│
├── NLP_Sentiment_Analysis.ipynb
├── dataset.xlsx
├── app.py
├── linear_svm_model.pkl
├── tfidf_vectorizer.pkl
├── label_encoder.pkl
├── requirements.txt
└── README.md
```

| File | Purpose |
|---|---|
| `NLP_Sentiment_Analysis.ipynb` | Data analysis, text preprocessing, model experimentation and evaluation |
| `dataset.xlsx` | Amazon mobile review dataset |
| `app.py` | Streamlit application for sentiment prediction |
| `linear_svm_model.pkl` | Saved Linear SVM classifier |
| `tfidf_vectorizer.pkl` | Saved TF-IDF feature extractor |
| `label_encoder.pkl` | Converts encoded predictions back into sentiment labels |
| `requirements.txt` | Required Python libraries |

## 🧰 Technologies Used

- **Python** – Main programming language
- **Pandas & NumPy** – Data handling and numerical operations
- **NLTK** – Text preprocessing, stopword removal and lemmatization
- **Scikit-learn** – TF-IDF, machine learning models and evaluation
- **Linear SVM** – Final sentiment classification model
- **Streamlit** – Interactive application
- **Joblib** – Saving and loading trained model components
- **OpenPyXL** – Reading Excel files

## ⚡ Run It Locally

### 1. Clone the repository

```bash
git clone https://github.com/ThotaSiddhika/amazon-review-sentiment-analysis.git
```

### 2. Open the project folder

```bash
cd amazon-review-sentiment-analysis
```

### 3. Install the dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
streamlit run app.py
```

The application will open in your browser at the local Streamlit address shown in the terminal.

## 💡 What This Project Taught Me

Through this project, I gained practical experience in NLP workflows, especially converting unstructured text into machine learning features.

I explored text cleaning, TF-IDF vectorization, sentiment classification, model evaluation, and deploying a trained model through Streamlit.

I also learned how to make an NLP solution useful beyond a notebook by allowing users to analyze individual reviews and larger review files through an interactive application.

---

*Making customer opinions easier to understand, one review at a time.*
