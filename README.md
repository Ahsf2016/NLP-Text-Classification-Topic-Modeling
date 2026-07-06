## Overview

This project investigates Natural Language Processing (NLP) techniques for text classification and topic detection. It combines traditional machine learning algorithms, transformer-based language models, and unsupervised topic modeling approaches to analyze textual data.

The project covers:

- Text preprocessing and cleaning
- Feature extraction using TF-IDF
- Text classification
- Transformer-based learning (BERT & ALBERT)
- Topic modeling
- Clustering analysis
- Model comparison and evaluation

---

## Project Objectives

1. Preprocess raw textual data.
2. Build classification models using TF-IDF features.
3. Fine-tune transformer models for text classification.
4. Discover hidden topics within the dataset.
5. Compare traditional machine learning and deep learning approaches.

---

## Technologies Used

- Python
- Pandas
- NumPy
- NLTK
- Scikit-learn
- TensorFlow
- Hugging Face Transformers
- BERTopic
- Gensim
- Matplotlib
- Seaborn

---

## Text Preprocessing

The preprocessing pipeline includes:

- Punctuation removal
- Digit removal
- Lowercase conversion
- Stopword removal
- Spelling correction
- Lemmatization

---

## Classification Models

### Traditional Machine Learning Models

- Logistic Regression
- Naive Bayes
- Support Vector Machine (SVM)
- Random Forest

### Feature Extraction

- TF-IDF Vectorization

### Model Evaluation

Models are evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Classification Report

---

## Transformer Models

### Small BERT

The project fine-tunes a Small BERT model for text classification and evaluates its performance on the dataset.

### ALBERT

A lightweight transformer architecture used for efficient text classification and comparison with BERT.

---

## Topic Modeling

### Latent Dirichlet Allocation (LDA)

An unsupervised topic modeling technique used to discover latent themes within the text corpus.

### BERTopic

A transformer-based topic modeling framework that generates coherent and interpretable topics using contextual embeddings.

---

## Clustering

### K-Means Clustering

Applied to identify patterns and group similar documents within the dataset.

---

## Project Structure

```
IDTA_Coursework_2.ipynb
README.md
data/
```

---

## Workflow

1. Data Collection
2. Text Preprocessing
3. TF-IDF Feature Extraction
4. Traditional ML Classification
5. Transformer Fine-Tuning (BERT & ALBERT)
6. Topic Modeling (LDA & BERTopic)
7. Clustering Analysis
8. Performance Evaluation

---

## How to Run

### Clone the Repository

```bash
git clone https://github.com/yourusername/nlp-text-classification-topic-modeling.git
```

### Install Dependencies

```bash
pip install pandas numpy nltk scikit-learn transformers tensorflow bertopic gensim matplotlib seaborn
```

### Launch Jupyter Notebook

```bash
jupyter notebook IDTA_Coursework_2.ipynb
```

### Run All Cells

Execute all notebook cells sequentially to reproduce the analysis.

---

## Key NLP Techniques

- TF-IDF Vectorization
- Logistic Regression
- Naive Bayes
- Support Vector Machine
- Random Forest
- BERT
- ALBERT
- LDA Topic Modeling
- BERTopic
- K-Means Clustering

---

