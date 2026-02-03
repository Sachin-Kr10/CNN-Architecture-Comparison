# 📊 Comparative Study of CNN Architectures for Handwritten Digit Recognition

This project presents a comparative analysis of multiple Convolutional Neural Network (CNN) architectures for handwritten digit recognition using the MNIST-Mix dataset.

The study evaluates the performance of CNN, ConvNet, LeNet-5, and ResNet models under identical experimental conditions to identify the most efficient architecture.

---

## 📌 Abstract

Handwritten digit recognition is an important application in computer vision and pattern recognition.  
This project analyzes four CNN-based architectures on the MNIST-Mix dataset, which contains multilingual and complex handwritten digits.

All models were trained using early stopping and adaptive learning rates.  
Experimental results show that ConvNet achieved the highest accuracy of 96.65%.

---

## 🎯 Objectives

- Compare different CNN architectures
- Evaluate performance on MNIST-Mix dataset
- Analyze accuracy, precision, and F1-score
- Identify the best-performing model
- Provide reproducible experimental results

---

## 🧠 Models Implemented

| Model   | Description |
|---------|-------------|
| CNN     | Basic Convolutional Neural Network |
| ConvNet | Optimized CNN variant |
| LeNet-5 | Classical CNN architecture |
| ResNet  | Deep residual network |

---

## 📂 Dataset

- Dataset: MNIST-Mix
- Total Images: 601,318
- Image Size: 28 × 28
- Languages: English, Arabic, Devanagari, Bangla, Kannada, Urdu, etc.

### Dataset Split
| Type  | Images |
|-------|---------|
| Train | 494,160 |
| Test  | 107,158 |

---

## ⚙️ Methodology

### Data Preprocessing
- Normalization (0–1 scaling)
- Reshaping to 28×28
- No data augmentation

### Training Techniques
- Early Stopping
- Adaptive Learning Rate
- Cross-Entropy Loss
- ReLU & Softmax Activations

### Evaluation Metrics
- Accuracy
- Precision
- F1-Score
- Confusion Matrix

---

## 📈 Results

| Model   | Accuracy | F1 Score | Precision |
|---------|----------|----------|-----------|
| CNN     | 90.11%   | 90.01%   | 90.65%    |
| ConvNet | 96.65%   | 96.63%   | 97.20%    |
| ResNet  | 96.64%   | 95.02%   | 94.90%    |
| LeNet-5 | 89.14%   | 88.96%   | 90.28%    |

### Best Performing Model
🏆 **ConvNet (96.65% Accuracy)**

---

## 🛠️ Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Google Colab
- Scikit-learn

---

## 📁 Project Structure

