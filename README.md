# 🦴 Bone Fracture Detection using CNN

This project implements a Convolutional Neural Network (CNN) to classify bone X-ray images into **fractured** and **non-fractured** cases.

## 📌 Project Overview
- Binary classification of medical X-ray images
- Deep learning model based on CNN architecture
- Achieved **99.8% accuracy on the test set**

## 🧠 Model Architecture
- Convolutional layers with ReLU activation
- MaxPooling layers for spatial downsampling
- Fully connected (Dense) layers
- Dropout regularization to reduce overfitting
- Sigmoid activation for binary classification

## ⚙️ Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- OpenCV

## 📊 Results
- **Training Accuracy:** ~99%
- **Validation Accuracy:** ~98%
- **Test Accuracy:** **99.8%**
- **Test Loss:** 0.022

## 📁 Dataset
The dataset consists of bone X-ray images collected from a public Kaggle dataset.  
Due to size limitations, the dataset is not included in this repository.

## 🚀 How to Run
1. Install the required dependencies:
```bash
pip install tensorflow numpy matplotlib opencv-python
