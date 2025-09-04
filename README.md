# Fake News Prediction using Logistic Regression

## 📌 Description
This repository contains a machine learning project that uses a **Logistic Regression** model to classify news articles as either **real** or **fake**.  

The primary goal of this project is to showcase a complete workflow for a **Natural Language Processing (NLP) classification problem**, from **text preprocessing** to **model training** and **evaluation**.  
The full process is documented in the provided **Jupyter Notebook**.

---

## 📂 Dataset
The dataset contains the following columns:  
- **id** – Unique identifier for each news article  
- **title** – Title of the article  
- **author** – Author’s name  
- **text** – Full text of the article (may be incomplete)  
- **label** – Target variable (`1 = Fake News`, `0 = Real News`)  

---

## 🚀 Project Highlights
The notebook provides a detailed workflow covering:  

- **Libraries**: Imported essential libraries – `numpy`, `pandas`, `re`, `nltk`, and `sklearn`.  

- **Data Preprocessing**:  
  - Loaded dataset and replaced missing values in `title`, `author`, and `text` with empty strings.  
  - Created a new **content** column by merging `author` and `title`.  

- **Text Preprocessing (Stemming)**:  
  - Built a custom stemming function to reduce words to root form (e.g., *actor, actress, acting → act*).  
  - Removed stopwords (e.g., *a, an, the*) for cleaner text features.  
  - Applied preprocessing to the **content** column.  

- **Feature Extraction (TF-IDF)**:  
  - Converted text into numerical vectors using **TfidfVectorizer** (Term Frequency–Inverse Document Frequency).  

- **Model Training**:  
  - Split data into training & testing sets with **stratification** to balance labels.  
  - Trained a **Logistic Regression** classifier on the training set.  

- **Model Evaluation**:  
  - Measured accuracy on training and testing sets.  
  - **Training Accuracy**: ~ **98.66%**  
  - **Testing Accuracy**: ~ **97.91%**  

---

## 🛠️ Technologies Used
- **Python** – Core programming language  
- **Jupyter Notebook / Google Colab** – Development environment  
- **Pandas** – Data handling and manipulation  
- **NumPy** – Numerical operations  
- **NLTK (Natural Language Toolkit)** – Stopwords & stemming  
- **Scikit-learn (Sklearn)** – Machine learning tools  
  - `TfidfVectorizer` – Text feature extraction  
  - `train_test_split` – Data splitting  
  - `LogisticRegression` – Model training  
  - `accuracy_score` – Evaluation  

---

## ▶️ How to Run the Notebook
You can run this project in **Google Colab** or Jupyter Notebook:

1. **Environment**: Open in [Google Colab](https://colab.research.google.com/) or Jupyter Notebook.  
2. **Dataset**: Upload `train.csv` into your Colab environment or place it in the same local directory.  
3. **Execution**: Open `5_Fake_News_Prediction.ipynb` and run all cells sequentially.  

---

## 📊 Results
- **Training Accuracy**: ~ **98.66%**  
- **Testing Accuracy**: ~ **97.91%**  

✅ The model demonstrates **high accuracy** in distinguishing between **fake** and **real** news articles.  

---

## 👨‍💻 Author
- **Name**: Anurag Lende  
- **LinkedIn**: [LinkedIn Profile](https://www.linkedin.com/in/anuraglende/)  

---
