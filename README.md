# Duplicate Question Detection – Quora Dataset

A machine learning project to detect duplicate questions on the **Quora Question Pairs dataset**, combining classical NLP techniques with modern ML models.  

## 🚀 Features
- Preprocessing: text cleaning, tokenization, stemming, and stopword removal.
- Feature engineering:
  - TF-IDF vectors
  - Word2Vec embeddings
  - Linguistic, fuzzy, and length-based similarity features
- Model: XGBoost classifier achieving:
  - **Accuracy**: 89%
  - **F1-score**: 85%
- Deployed a **Flask web application** for real-time duplicate question prediction.

## 📊 Dataset
- [Quora Question Pairs](https://www.kaggle.com/c/quora-question-pairs)  
- 400K+ question pairs labeled as duplicate / not duplicate.

## ⚙️ Tech Stack
- **Python**
- **scikit-learn**, **XGBoost**, **gensim**
- **Flask** for deployment
- **pandas**, **NumPy**, **matplotlib** for EDA

## 🛠️ Setup
```bash
# Clone repo
git clone https://github.com/your-username/TwinQ-DuplicateQuestionDetection.git
cd TwinQ-DuplicateQuestionDetection

# Install dependencies
pip install -r requirements.txt
