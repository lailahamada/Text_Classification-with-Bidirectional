# Text Classification with Bidirectional LSTM

## Overview
This project implements a **sentiment analysis model** using a **two-layer Bidirectional LSTM** on the **Large Movie Review Dataset (IMDB)**.  
The goal is to classify movie reviews as **positive or negative** based on their text.

---

## Dataset
- **Large Movie Review Dataset (IMDB)**:
  - 25,000 training reviews, 25,000 testing reviews
  - Balanced between positive and negative sentiments
  - Reviews are **raw text** with labels: `0 = Negative`, `1 = Positive`
- **Loaded using TensorFlow Datasets (tfds)**:
  - Data is provided as `tf.data.Dataset` objects
  - Each element is a tuple `(text, label)`
  - Efficient for preprocessing, batching, and feeding into TensorFlow models

---

## Model
- **Two-layer Bidirectional LSTM**:
  - First layer returns sequences to capture full context
  - Second layer outputs a single vector per review
- **Output layer** predicts the sentiment (positive or negative)
- Includes an **embedding layer** to convert words to dense vectors

---

## Training & Evaluation
- Trained on the training split and validated on the test split
- Performance measured using **Binary Crossentropy loss** and **accuracy**
- Capable of predicting sentiment of new, raw text reviews directly

---

## Notes
- The **embedding layer** uses masking to handle variable sequence lengths
- Raw text can be passed directly to the model because the **TextVectorization layer is included**
- The project focuses on a **straightforward LSTM-based approach**, making it simple and effective for sentiment classification
