# 🧠 Deep Learning Practical Exam – Set B

## 📌 Project Overview

This project covers five practical areas of Deep Learning and Computer Vision, including Artificial Neural Networks, OpenCV image processing, Convolutional Neural Networks, Recurrent Neural Networks, and Transformer-based NLP.

The experiments demonstrate data preprocessing, model building, training, evaluation, visualization, and inference using Python.

## 🛠️ Technologies Used

- 🐍 Python
- 📓 Jupyter Notebook
- 🧮 NumPy and Pandas
- 📊 Matplotlib and Seaborn
- 👁️ OpenCV
- 🤖 TensorFlow / Keras
- 🤗 Hugging Face Transformers
- 📈 Scikit-learn

## 🧪 Experiments Performed

### 1️⃣ ANN – Breast Cancer Classification
- **Dataset:** Breast Cancer Wisconsin Dataset
- **Samples:** 569
- **Features:** 30
- **Task:** Binary classification (Malignant / Benign)
- **Architecture:** Dense layers with ReLU and Sigmoid activation, including Dropout.
- **Result:** 95.61% test accuracy.
- **Precision:** 91.11%
- **Recall:** 97.62%
- **F1-Score:** 94.25%

### 2️⃣ OpenCV – Image Processing
- **Input:** 5 custom images (Car, Bottle, Chair, Coin, Person).
- **Operations performed:**
  - Image loading and display
  - Resizing to 200 × 200
  - Grayscale conversion
  - Median blurring
  - Otsu thresholding
  - Contour detection
  - Color histogram analysis
  - Image flipping and rotation
- **Result:** Successfully loaded and processed all 5 images.

### 3️⃣ CNN – Fashion-MNIST Classification
- **Dataset:** Fashion-MNIST
- **Training samples:** 20,000
- **Testing samples:** 4,000
- **Image size:** 28 × 28 grayscale
- **Architecture:** Conv2D, MaxPooling2D, Flatten, Dense and Dropout layers.
- **Training:** 8 epochs, batch size 64.
- **Test Accuracy:** 88.90%
- **Test Loss:** 0.3212

### 4️⃣ RNN / LSTM – IMDB Sentiment Classification
- **Dataset:** IMDB Movie Reviews
- **Training reviews:** 10,000
- **Testing reviews:** 5,000
- **Vocabulary size:** 10,000 words
- **Sequence length:** 100 tokens
- **Architecture:** Embedding → LSTM → Dense.
- **Training:** 5 epochs, batch size 64.
- **Test Accuracy:** 80.42%
- **Test Loss:** 0.6378

### 5️⃣ Transformers – Hugging Face NLP
- **Sentiment model:** `cardiffnlp/twitter-roberta-base-sentiment-latest`
- **NER model:** `dslim/bert-base-NER`
- **Sentiment dataset:** 20 custom product reviews.
  - 8 Positive
  - 8 Negative
  - 4 Neutral / Mixed
- **Tokenizer:** `distilbert-base-uncased`
- **Sentiment result:** 16/16 correct predictions (100% agreement on clearly positive and negative reviews).
- Neutral/mixed reviews were analysed separately. Only 1 of the 4 was classified as neutral.
- NER was tested on 5 custom sentences to identify people, organizations, and locations.

## 📊 Overall Results

| Experiment | Key Result |
|---|---|
| ANN | 95.61% Accuracy |
| OpenCV | 5 Images Processed |
| CNN | 88.90% Accuracy |
| RNN/LSTM | 80.42% Accuracy |
| Transformer | 100% on 16 clear reviews |

**Note:** The Transformer result is based on custom examples and is not directly comparable to test accuracy on the ANN, CNN, or RNN datasets.

## 📂 Project Files

The notebook saves the following model and result files:

| File | Description |
|---|---|
| `ann_cancer_model.h5` | Trained ANN model |
| `cnn_fashion_model.h5` | Trained CNN model |
| `rnn_imdb_model.h5` | Trained LSTM model |
| `product_sentiment_results.csv` | Sentiment prediction results |
| `product_ner_results.csv` | Named Entity Recognition results |

**Required custom images for OpenCV:**
- `Car.JPG`
- `Bottle.JPG`
- `Chair.JPG`
- `Coin.JPG`
- `Person.JPG`

Keep these images in the notebook's working directory before running the OpenCV section.

### 📦 Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn opencv-python scikit-learn tensorflow transformers torch
```

Internet access may be required on the first run to download datasets and pretrained Hugging Face models.

## 🎯 Learning Outcomes

- Understanding ANN, CNN, and RNN/LSTM architectures.
- Performing image preprocessing using OpenCV.
- Building and evaluating deep learning classification models.
- Understanding tokenization and Transformer-based sentiment analysis.
- Performing Named Entity Recognition using Hugging Face.
- Visualizing model performance and interpreting evaluation metrics.

---
