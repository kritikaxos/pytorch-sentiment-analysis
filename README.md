# 🧪 Sentiment Analysis using PyTorch (RNN, CNN & Transformers)

## 📌 Project Overview
This project demonstrates how to build and train Sentiment Analysis models using PyTorch. It covers multiple deep learning architectures including Neural Bag-of-Words (NBOW), Recurrent Neural Networks (RNN/LSTM), Convolutional Neural Networks (CNN), and Transformer-based models.

The goal is to classify text (e.g., movie reviews) into sentiment categories such as Positive or Negative using different neural network architectures and compare their performance.

---

## 🚀 Key Features
- Text preprocessing using TorchText
- Implementation of multiple deep learning models for NLP
- Neural Bag-of-Words (NBOW) model
- LSTM-based Recurrent Neural Network
- CNN for text classification
- Transformer-based sentiment model (BERT)
- Modular Jupyter notebooks for step-by-step implementation
- Clean and structured PyTorch training pipeline

---

## 📂 Project Structure

pytorch-sentiment-analysis/
- 1 - Neural Bag of Words.ipynb          → Basic NBOW model
- 2 - Recurrent Neural Networks.ipynb    → LSTM-based model
- 3 - Convolutional Neural Networks.ipynb → CNN for text classification
- 4 - Transformers.ipynb                 → Transformer/BERT implementation
- assets/                                → Supporting visuals and images
- legacy/                                → Older torchtext compatible code
- requirements.txt                       → Required libraries
- README.md                              → Documentation

---

## 🧾 Dataset
The models are trained on standard sentiment analysis datasets (e.g., IMDB movie reviews), where:

- Input: Text review
- Output: Binary sentiment (Positive / Negative)

---

## 🏗️ Models Implemented

### 1️⃣ Neural Bag of Words (NBOW)
- Uses embedding layer
- Averages word embeddings
- Fully connected output layer

### 2️⃣ Recurrent Neural Network (LSTM)
- Embedding layer
- LSTM layer for sequence modeling
- Fully connected output layer

### 3️⃣ Convolutional Neural Network (CNN)
- Embedding layer
- 1D convolution filters for feature extraction
- Max pooling
- Fully connected output layer

### 4️⃣ Transformer Model
- Pretrained BERT model
- Fine-tuning for sentiment classification
- Uses attention mechanism for contextual understanding

---

## 🔄 Workflow
1. Text Cleaning & Tokenization  
2. Vocabulary Building  
3. Numericalization of text  
4. Padding sequences  
5. Model Building using PyTorch  
6. Training & Validation  
7. Performance Evaluation  
8. Model Comparison  

---

## 💻 Installation & Setup

### 1. Clone Repository
git clone https://github.com/kritikaxos/pytorch-sentiment-analysis.git  
cd pytorch-sentiment-analysis  

### 2. Install Dependencies
pip install -r requirements.txt  

### 3. Run Notebooks
Open Jupyter Notebook or Google Colab and execute each notebook step-by-step.

---

## 🛠️ Technologies Used
- Python  
- PyTorch  
- TorchText  
- HuggingFace Transformers  
- NumPy  
- Jupyter Notebook  

---

## 📊 Skills Demonstrated
- Natural Language Processing (NLP)
- Deep Learning for Text Classification
- Sequence Modeling (LSTM)
- CNN for NLP
- Transformer Fine-Tuning
- Model Training & Evaluation in PyTorch

---

## 🎯 Applications
- Review sentiment analysis
- Social media opinion mining
- Customer feedback classification
- Text classification systems

---
