# 🧠 Deep Learning Practical Exam – Set B

## 📌 Project Overview

This project demonstrates practical applications of Deep Learning, Computer Vision, and Natural Language Processing (NLP) using Python.

It consists of five experiments covering ANN, OpenCV, CNN, RNN/LSTM, and Transformer-based models, followed by a comparison of results and written reflection.

## 🛠️ Technologies & Libraries

- 🐍 Python
- 📓 Jupyter Notebook
- 🔢 NumPy & Pandas
- 📊 Matplotlib & Seaborn
- 👁️ OpenCV
- 🤖 TensorFlow / Keras
- 📈 Scikit-learn
- 🤗 Hugging Face Transformers
- 🔥 PyTorch

## 📚 Dataset Information

Most datasets are provided directly through Python libraries and are loaded programmatically.

| Dataset | Source | Usage |
|---|---|---|
| Breast Cancer Wisconsin | Scikit-learn | ANN Classification |
| Fashion-MNIST | TensorFlow/Keras | CNN Classification |
| IMDB Movie Reviews | TensorFlow/Keras | RNN/LSTM Sentiment Classification |
| Custom Images | External JPG files | OpenCV Image Processing |
| Custom Product Reviews | Created in notebook | Transformer Sentiment Analysis |
| Custom NER Sentences | Created in notebook | Named Entity Recognition |

**Note:** The three library-provided datasets are loaded through their respective APIs. Five custom JPG images must be placed in the working directory. Hugging Face pretrained models are downloaded when required.

## 🧪 Experiments & Results

### 1️⃣ ANN – Breast Cancer Classification

- **Dataset:** Breast Cancer Wisconsin
- **Samples:** 569
- **Features:** 30
- **Task:** Binary Classification (Malignant / Benign)
- **Architecture:** Dense layers with ReLU and Sigmoid activation, Dropout (0.3).
- **Training:** 40 epochs
- **Test Accuracy:** 95.61%
- **Precision (Malignant):** 91.11%
- **Recall (Malignant):** 97.62%
- **F1-Score (Malignant):** 94.25%

### 2️⃣ OpenCV – Image Processing

- **Input:** 5 custom images – Car, Bottle, Chair, Coin, Person.
- **Operations performed:**
  - Image loading and display
  - Resizing (200 × 200)
  - Grayscale conversion
  - Median blurring
  - Otsu thresholding
  - Contour detection
  - Color histogram analysis
  - Horizontal flipping
  - Image rotation (45°)
  - Image grid visualization
- **Result:** Successfully loaded and processed all 5 images.

### 3️⃣ CNN – Fashion-MNIST Classification

- **Dataset:** Fashion-MNIST
- **Training Samples:** 20,000
- **Testing Samples:** 4,000
- **Image Size:** 28 × 28 grayscale
- **Architecture:** Conv2D, MaxPooling2D, Flatten, Dense, Dropout.
- **Training:** 8 epochs, batch size 64.
- **Test Accuracy:** 88.90%
- **Test Loss:** 0.3212

### 4️⃣ RNN/LSTM – IMDB Sentiment Classification

- **Dataset:** IMDB Movie Reviews
- **Training Reviews:** 10,000
- **Testing Reviews:** 5,000
- **Vocabulary Size:** 10,000 words
- **Sequence Length:** 100 tokens
- **Architecture:** Embedding → LSTM → Dense.
- **Training:** 5 epochs, batch size 64.
- **Test Accuracy:** 80.42%
- **Test Loss:** 0.6378

### 5️⃣ Transformers – Hugging Face NLP

**Pretrained Models:**
- Sentiment Analysis: `cardiffnlp/twitter-roberta-base-sentiment-latest`
- Named Entity Recognition: `dslim/bert-base-NER`
- Tokenizer: `distilbert-base-uncased`

**Tasks Performed:**
- Created 20 custom e-commerce product reviews:
  - 8 Positive
  - 8 Negative
  - 4 Neutral / Mixed
- Performed tokenization and examined input IDs and word pieces.
- Predicted sentiment labels and confidence scores.
- Extracted people, organizations, and locations from 5 custom sentences using NER.
- Visualized sentiment confidence scores.

**Results:**
- Positive/Negative Reviews: 16/16 correct predictions.
- Agreement: 100% on the 16 clearly positive and negative reviews.
- Neutral/Mixed Reviews: 1 out of 4 classified as neutral.

**Note:** The 100% result is based on custom review examples, not a separate benchmark test dataset. Neutral/mixed predictions were evaluated separately.

## 📊 Overall Results Summary

| Experiment | Result |
|---|---|
| ANN | 95.61% Test Accuracy |
| OpenCV | 5 Images Successfully Processed |
| CNN | 88.90% Test Accuracy |
| RNN/LSTM | 80.42% Test Accuracy |
| Transformer | 100% Agreement on 16 Clear Reviews |

## 📂 Project Structure

```text
Deep-Learning-Practical-Exam-Set-B/
│
├── DL_Practical_Exam_SetB.ipynb
│
├── Car.JPG
├── Bottle.JPG
├── Chair.JPG
├── Coin.JPG
├── Person.JPG
│
├── ann_cancer_model.h5
├── cnn_fashion_model.h5
├── rnn_imdb_model.h5
│
├── product_sentiment_results.csv
├── product_ner_results.csv
│
└── README.md
```

*Model and CSV files are generated when the relevant notebook cells are executed.*

## 🚀 Installation & Setup

### 1. Install Required Libraries

```bash
pip install numpy pandas matplotlib seaborn opencv-python scikit-learn tensorflow transformers torch
```

### 2. Run the Notebook

1. Open `DL_Practical_Exam_SetB.ipynb` in Jupyter Notebook.
2. Keep all five custom JPG images in the notebook's working directory.
3. Run the notebook cells sequentially.
4. Observe the outputs, visualizations, evaluation metrics, and saved files.

**Requirements:** Internet access may be needed initially to download datasets and pretrained Hugging Face models.

## 🎯 Learning Outcomes

- Understanding Artificial Neural Network (ANN) architecture.
- Performing image preprocessing using OpenCV.
- Building and evaluating CNN image classification models.
- Understanding sequential text processing using RNN/LSTM.
- Exploring Transformer architecture and self-attention.
- Performing sentiment analysis and Named Entity Recognition.
- Working with pretrained Hugging Face models.
- Comparing model performance and interpreting evaluation metrics.
