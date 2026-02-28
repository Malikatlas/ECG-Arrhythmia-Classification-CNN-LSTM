# ECG Arrhythmia Classification using CNN-LSTM

Deep Learning based ECG Signal Classification using a hybrid Convolutional Neural Network (CNN) and Long Short-Term Memory (LSTM) architecture.

This project replicates and enhances the research paper:

**"Electrocardiogram Signals Classification Using Deep-Learning-Based Incorporated Convolutional Neural Network and Long Short-Term Memory Framework"**

---

## 📌 Project Overview

This project focuses on automated classification of ECG (Electrocardiogram) signals into multiple cardiac conditions using deep learning.

The implemented model combines:

- 1D Convolutional Neural Networks (CNN)
- Long Short-Term Memory (LSTM)
- FFT-based feature extraction
- Advanced class balancing strategy

The system was tested on two experimental scenarios:

- **5-Class Arrhythmia Classification**
- **3-Class (NSR, ARR, CHF) Classification**

---

## 🏫 Academic Information

- University: FAST-NUCES Islamabad
- Course: Deep Learning
- Project Title: Deep Learning for ECG Signal Classification
- Date: October 12, 2025

### Authors:
- Muhammad Atlas Malik
- Aieza Noor
- Aqdas Bibi

---

## 📊 Datasets Used

Public datasets from PhysioNet:

- MIT-BIH Arrhythmia Database
- MIT-BIH Normal Sinus Rhythm Database (NSRDB)
- BIDMC Congestive Heart Failure Database

---

## ⚙️ Data Preprocessing Pipeline

1. Resampling to 128 Hz
2. Segmentation into 500-sample windows
3. Standardization (mean=0, std=1)
4. FFT transformation (time → frequency domain)
5. Advanced class balancing (over + under sampling)

---

## 🧠 Model Architecture

The hybrid model includes:

- 5 Convolutional Blocks  
  (Conv1D + BatchNorm + MaxPooling)
- LSTM Layer (200 units)
- Fully Connected Dense Layer
- Softmax Output Layer

Optimizer: Adam  
Loss Function: Categorical Cross-Entropy  
EarlyStopping enabled (restore_best_weights=True)

---

## 📈 Results

### 🔹 5-Class Classification
- Accuracy: **99.12%**
- Weighted F1-Score: **0.9912**

### 🔹 3-Class Classification
- Accuracy: **99.79%**
- Weighted F1-Score: **0.9979**

The model demonstrates extremely low false positives and false negatives.

---

## 📂 Repository Structure
