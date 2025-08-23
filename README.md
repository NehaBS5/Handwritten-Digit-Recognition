# 🖋️ MNIST Linear Classifier with TensorFlow

A simple implementation of a **linear classifier** (single-layer neural network) trained on the **MNIST handwritten digits dataset** using **TensorFlow/Keras**.  
This project demonstrates the fundamentals of image classification, data preprocessing, model training, evaluation, and visualization.

---

## 📌 Project Overview
- Dataset: [MNIST handwritten digits](http://yann.lecun.com/exdb/mnist/) (28×28 grayscale images of digits 0–9).
- Model: Linear classifier with **softmax activation**.
- Optimizer: `Adam`.
- Loss Function: `categorical_crossentropy`.
- Accuracy achieved: ~92–93% on the test set.

This project is intentionally simple and serves as a stepping stone toward more complex deep learning models like CNNs.

---

## 🚀 Features
- Loads and preprocesses MNIST data (normalization + one-hot encoding).
- Trains a **single dense layer** softmax classifier.
- Evaluates model performance on the test dataset.
- Makes predictions on individual test samples.
- Visualizes predictions alongside true labels.

---

## 🛠️ Requirements

Make sure you have the following installed:

- Python 3.8+
- TensorFlow 2.x
- NumPy
- Matplotlib

You can install dependencies with:

```bash
pip install tensorflow numpy matplotlib
