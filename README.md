# NLP Mini Project: Fake News Classifier

## Overview
This project applies **Natural Language Processing (NLP)** techniques to build a machine learning model that can classify news headlines as **real** or **fake**.  
It was designed as a hands-on exercise to practice text preprocessing, feature engineering, and model training.

## Dataset
- **Training data:** `training_data.csv` (news headlines with labels: 0 = fake, 1 = real)  
- **Testing data:** `testing_data.csv` (headlines with label = 2 to be predicted)  

## Steps Performed
1. **Data Loading & Exploration**
   - Inspected dataset structure and label distribution.  
2. **Text Preprocessing**
   - Lowercasing, stopword removal, lemmatization/stemming, punctuation & number cleaning.  
3. **Feature Extraction**
   - Converted text to numerical features using **Bag-of-Words** and **TF-IDF**.  
4. **Model Training**
   - Implemented machine learning classifiers such as:
     - Logistic Regression  
     - Naive Bayes  
     - Support Vector Machines (SVM)  
5. **Evaluation**
   - Compared accuracy, precision, recall, and F1-score across models.  
   - Visualized confusion matrices for model performance.  
6. **Prediction on Test Set**
   - Replaced label `2` with predicted values (`0` = fake, `1` = real).  
   - Saved final predictions in required CSV format.  

## Results
- The best-performing model achieved high accuracy in distinguishing fake vs. real headlines.  
- Logistic Regression and SVM showed strong and stable results.  

## Requirements
Install dependencies with:
```bash
pip install -r requirements.txt
