# 💬 Sentiment Analysis using LSTM

<p align="center">

<img src="https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python"/>
<img src="https://img.shields.io/badge/TensorFlow-2.x-FF6F00?style=for-the-badge&logo=tensorflow"/>
<img src="https://img.shields.io/badge/Keras-Deep%20Learning-D00000?style=for-the-badge&logo=keras"/>
<img src="https://img.shields.io/badge/NLP-Sentiment%20Analysis-4CAF50?style=for-the-badge"/>
<img src="https://img.shields.io/badge/LSTM-Neural%20Network-8E44AD?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge"/>

</p>

---

# 📖 Project Overview

This project focuses on **Sentiment Analysis** using **Natural Language Processing (NLP)** and **Deep Learning** techniques.

The model is built using an **LSTM (Long Short-Term Memory)** neural network to classify customer reviews into **Positive** and **Negative** sentiments.

The project demonstrates an end-to-end NLP workflow, including text preprocessing, tokenization, sequence padding, model training, evaluation, and sentiment prediction.

---

# 🎯 Objectives

- Build a Deep Learning model for sentiment classification.
- Perform text preprocessing and feature preparation.
- Train an LSTM network for binary classification.
- Evaluate model performance.
- Predict sentiment for unseen text.

---

# 🧰 Technologies Used

| Technology | Purpose |
|------------|---------|
| 🐍 Python | Programming Language |
| 🤖 TensorFlow | Deep Learning Framework |
| 🔥 Keras | Neural Network API |
| 📊 Pandas | Data Processing |
| 🔢 NumPy | Numerical Computing |
| 📈 Matplotlib | Data Visualization |
| 📚 Scikit-learn | Model Evaluation & Data Splitting |

---

# 📂 Dataset

The project uses an **E-Commerce Sentiment Dataset** consisting of customer reviews labeled according to their sentiment.

### Sentiment Labels

- 😀 Positive
- 😞 Negative

---

# 🧹 Data Preprocessing

The following preprocessing techniques were applied:

- ✅ Lowercase Conversion
- ✅ Removing URLs
- ✅ Removing HTML Tags
- ✅ Removing Special Characters
- ✅ Removing Numbers
- ✅ Removing Extra Spaces
- ✅ Tokenization
- ✅ Sequence Padding

---

# 🏗️ Model Architecture

The Deep Learning model consists of:

- 📌 Embedding Layer
- 📌 LSTM Layer
- 📌 Dropout Layer
- 📌 Dense Layer
- 📌 Sigmoid Output Layer

---

# ⚙️ Training Configuration

| Parameter | Value |
|-----------|-------|
| Optimizer | Adam |
| Loss Function | Binary Crossentropy |
| Output Activation | Sigmoid |
| Model Type | LSTM |
| Task | Binary Classification |

---

# 🔄 Project Workflow

```text
Customer Reviews
        │
        ▼
Text Cleaning
        │
        ▼
Tokenization
        │
        ▼
Sequence Padding
        │
        ▼
Embedding Layer
        │
        ▼
LSTM Network
        │
        ▼
Prediction
        │
        ▼
Positive 😊 / Negative 😞
```

---

# 📊 Model Results

The LSTM model was trained for **5 epochs** on the preprocessed sentiment dataset.

| Metric | Value |
|--------|-------|
| 🎯 Final Training Accuracy | **86.60%** |
| 📈 Final Validation Accuracy | **76.15%** |
| 📉 Final Training Loss | **0.2953** |
| 📉 Final Validation Loss | **0.6325** |

### 📌 Training Summary

| Epoch | Training Accuracy | Validation Accuracy |
|------:|------------------:|--------------------:|
| 1 | 66.44% | 76.97% |
| 2 | 80.78% | 76.79% |
| 3 | 83.63% | 76.66% |
| 4 | 84.70% | 76.77% |
| 5 | **86.60%** | **76.15%** |

> **Observation:** The training accuracy steadily increased from **66.44%** to **86.60%**, while the validation accuracy remained around **76–77%**. The increase in validation loss during later epochs suggests the model begins to overfit after several training epochs.

---

# 🚀 Future Improvements

- Improve text preprocessing.
- Hyperparameter tuning.
- Use Bidirectional LSTM.
- Experiment with GRU networks.
- Deploy using Streamlit or Flask.
- Extend to Multi-Class Sentiment Analysis.

---

# 📂 Repository Structure

```text
📦 ecommerce-sentiment-analysis-lstm
│
├── 📄 Sentiment_analysis_e_commerce.ipynb
├── 📄 README.md
├── 📄 requirements.txt
└── 📄 LICENSE (Optional)
```

---

# 💡 Key Skills Demonstrated

- Natural Language Processing (NLP)
- Deep Learning
- LSTM Networks
- Text Classification
- TensorFlow & Keras
- Data Preprocessing
- Machine Learning Workflow

---

# 🎓 Internship Project

This project was completed as part of my **Data Science Internship**, demonstrating practical experience in:

- Natural Language Processing
- Deep Learning
- TensorFlow
- Keras
- LSTM Networks
- Sentiment Analysis

---

# 👨‍💻 Author

## Vivek M D

🎓 Data Science Enthusiast

💻 Passionate about Artificial Intelligence, Machine Learning, Deep Learning, and NLP.

⭐ **If you found this project useful, consider giving it a Star!**
