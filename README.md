# imdb-sentiment-analysis
Sentiment analysis on the IMDB Movie Reviews dataset using NLP preprocessing, TF-IDF, and Logistic Regression.

#  IMDB Sentiment Analysis

This project performs sentiment analysis on the **IMDB Movie Reviews Dataset**, classifying reviews as **positive** or **negative** using natural language processing (NLP) techniques and machine learning.

---

## Project Overview
Movie reviews often reflect public opinion, and being able to automatically classify them is useful for businesses, recommendation systems, and trend analysis.  
In this project, we:
1. Preprocess raw text reviews.
2. Transform text into numerical features.
3. Train a machine learning model.
4. Evaluate its performance on unseen data.

---

## Workflow

### 1. Load & Explore Data
- Used **Pandas** to load the IMDB dataset.  
- Initial inspection of data structure and balance of labels.

### 2. Data Preprocessing
- Lowercased text.
- Removed HTML tags and special characters.
- Removed stopwords.
- Applied **lemmatization** for better word normalization.

### 3. Label Encoding
- Converted sentiment labels:  
  - `positive` → `1`  
  - `negative` → `0`

### 4. Text Vectorization
- Applied **TF-IDF Vectorization** (`max_features=5000`) to transform text into numerical features.

### 5. Train/Test Split
- Split the dataset into **80% training** and **20% testing**.

### 6. Model Training
- Trained a **Logistic Regression** classifier.  
- Simple yet effective baseline model for text classification.

### 7. Model Evaluation
- Calculated **Accuracy Score**.  
- Displayed **Classification Report** (precision, recall, F1-score).  
- Generated **Confusion Matrix** for detailed error analysis.

---

## Results
- The Logistic Regression model achieved competitive accuracy on the test set.  
- Balanced performance across positive and negative classes.  
- Demonstrated that with proper preprocessing, even simple models can perform well on text data.

---

## How to Run

### 1. Clone Repository
```bash
git clone https://github.com/your-username/imdb-sentiment-analysis.git
cd imdb-sentiment-analysis
```

### 2. Install Requirements
```bash
pip install -r requirements.txt
3. Run Jupyter Notebook
```
jupyter notebook IMDB_Sentiment_Analysis_Notebook.ipynb

##Requirements

Python 3.8+

pandas

numpy

scikit-learn

nltk

(You can install them with the command: pip install -r requirements.txt)

## Future Improvements
Try more advanced models (Naive Bayes, Random Forest, or Deep Learning).

Use Word2Vec or BERT embeddings instead of TF-IDF.

Add data visualization (word clouds, distribution plots).

Deploy the model as a simple web app.

## Acknowledgments
Dataset: IMDB Movie Reviews

Inspiration: Classic sentiment analysis tasks in NLP.
