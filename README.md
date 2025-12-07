# SentimentFlow-RNN-and-LSTM-Powered-Tweet-Analysis
![Project Status](https://img.shields.io/badge/Project_Status-Completed-brightgreen.svg)
![Models](https://img.shields.io/badge/Models-RNN_|_LSTM-orange.svg)
![Framework](https://img.shields.io/badge/Framework-TensorFlow_|_Keras-yellow.svg)
![Language](https://img.shields.io/badge/Language-Python-blue.svg)
![License](https://img.shields.io/badge/License-MIT-lightgrey.svg)

People share opinions on Twitter every second. Companies, governments, and researchers want to know what people feel about products, events, or topics in real time. Reading tweets manually is impossible at scale.  SentimentFlow is a deep learning based sentiment analysis project for tweets. It trains two models like a basic RNN and an LSTM network. **SentimentFlow** is a deep learning based sentiment analysis project that uses two architectures

* a Simple RNN model
* an LSTM model
* 
Both models classify tweets as **positive** or **negative**, allowing easy comparison of their performance.

<img width="1876" height="1013" alt="Image" src="https://github.com/user-attachments/assets/1d6e9df9-a486-481b-acc3-33e056d4cf83" />

<img width="1881" height="1023" alt="Image" src="https://github.com/user-attachments/assets/cd282b74-d23b-484c-87fc-baa273f18337" />

---

## Table of Contents

1. Features
2. Dataset
3. Preprocessing
4. Model Architectures
5. Training Details
6. Results
7. Confusion Matrices
9. Future Work
10. License

---

## Features

* Text sentiment classification for tweets
* Comparison between RNN and LSTM models
* Clean preprocessing pipeline
* Metrics including accuracy, F1 score, and confusion matrix
* Simple and clear notebooks for learning deep NLP
* Works in Jupyter Notebook environment

---

## Dataset

This project uses a tweet sentiment dataset (negative vs positive).

Typical columns include:

* `text` – tweet content
* `label` – sentiment (0 = negative, 1 = positive)

You can replace this section with your exact dataset link.

---

## Preprocessing

Both notebooks include standard NLP preprocessing steps:

* Lowercasing
* Removing URLs, mentions, hashtags and extra symbols
* Tokenization using Keras Tokenizer
* Padding sequences to fixed length
* Splitting into train, validation and test sets

---

## Model Architectures

### 1. RNN Model

A simple Recurrent Neural Network that processes text word by word.

Components:

* Embedding layer
* Simple RNN layer
* Dense layer
* Softmax or sigmoid output layer

Strengths: easy to train, fewer parameters
Weaknesses: struggles with long term dependencies

<img width="1878" height="1007" alt="Image" src="https://github.com/user-attachments/assets/81382c0c-7807-4ba2-bf75-27ae592c5903" />

---

### 2. LSTM Model

A Long Short Term Memory model designed to retain long term information.

Components:

* Embedding layer
* LSTM layer
* Dense layer(s)
* Output layer

Strengths: handles long text patterns better, avoids vanishing gradients
Weaknesses: higher computation cost

<img width="1875" height="1016" alt="Image" src="https://github.com/user-attachments/assets/04a58d4c-e91a-4f88-9e7e-ed08bb0aecfd" />

<img width="1871" height="1007" alt="Image" src="https://github.com/user-attachments/assets/be0bc5d4-1e2b-481a-a55b-e1c465b42185" />

---

## Training Details

* 10 epochs for both models
* Adam optimizer
* Binary cross entropy loss
* Validation performance monitored each epoch

---

## Results

### LSTM Model

* Train Accuracy: **86.12 percent**
* Val Accuracy: **83.29 percent**
* Val F1 Score: **0.8325**
* Final Loss: **0.3211**

<img width="1873" height="998" alt="Image" src="https://github.com/user-attachments/assets/5affb3a1-6bf5-4f0c-aafc-1059011096e9" />


### RNN Model

* Train Accuracy: **81.06 percent**
* Val Accuracy: **79.55 percent to 79.7 percent**
* Val F1 Score: **0.7917 to 0.7935**
* Final Loss: **0.4248**

### Summary

The LSTM model performs better in every metric.
It learns long term dependencies in tweets more effectively and shows stronger generalization.

---

## Confusion Matrices

### LSTM Confusion Matrix

| True Label | Predicted Negative | Predicted Positive |
| ---------- | ------------------ | ------------------ |
| Negative   | 100225             | 19600              |
| Positive   | 20501              | 99674              |

### RNN Confusion Matrix

| True Label | Predicted Negative | Predicted Positive |
| ---------- | ------------------ | ------------------ |
| Negative   | 65046              | 15005              |
| Positive   | 17727              | 62222              |

LSTM shows fewer misclassifications and more consistent predictions.

<img width="1873" height="1004" alt="Image" src="https://github.com/user-attachments/assets/0e02331b-6cfa-42b1-896d-10db4d79c05f" />

<img width="1871" height="1007" alt="Image" src="https://github.com/user-attachments/assets/33d0beef-a59f-4084-b955-f6dbe78b30b6" />

<img width="1871" height="1013" alt="Image" src="https://github.com/user-attachments/assets/292669f2-cc5b-49d2-8a73-5c45c7720010" />

---


## Future Work

* Add GRU or Bidirectional LSTM models
* Use pretrained embeddings like GloVe
* Add attention mechanism
* Extend project to 3 class sentiment (positive, negative, neutral)
* Use transformer models such as BERT for modern NLP performance

<img width="1875" height="1016" alt="Image" src="https://github.com/user-attachments/assets/270c3e73-76df-4ee4-9c24-6c53319f9e88" />

---

## License

MIT License (Modify if needed)

---
