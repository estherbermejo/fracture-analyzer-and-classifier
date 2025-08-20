# 🩻 Medical Image Fracture Detection using CNNs

This project implements a **Convolutional Neural Network (CNN)** to classify medical images and detect fractures. The model is built with **Keras** (high-level API) running on **TensorFlow**, an open-source library for Machine Learning developed by Google.

The project explores different CNN architectures, training strategies, and regularization techniques to improve classification accuracy while avoiding overfitting.

---

## ⚙️ Model Architecture

The model is a **Sequential CNN**, consisting of:

- **Input Layer**:  
  `keras.layers.Input(shape=(IMG_SIZE, IMG_SIZE, 3))` → Input images resized to `(IMG_SIZE x IMG_SIZE)` with 3 RGB channels.  

- **Convolutional Layers (Conv2D)**:  
  - `Conv2D(32, 3, activation='relu')` → 32 filters of size 3x3.  
  - `Conv2D(64, 3, activation='relu')` → 64 filters of size 3x3.  

- **Pooling Layers (MaxPooling2D)**:  
  - `MaxPool2D(2x2)` → Dimensionality reduction while retaining important features.  

- **Flatten**:  
  Converts 2D feature maps into a 1D vector.  

- **Dropout**:  
  - `Dropout(0.5)` → Randomly disables 50% of neurons during training to reduce overfitting.  

- **Dense Layers**:  
  - `Dense(6, activation='softmax')` → Output layer with 6 classes (multi-class classification).  

---

## 🛠️ Compilation

- **Loss Function**: `categorical_crossentropy` (multi-class classification).  
- **Optimizer**: `Adam`.  
- **Metric**: Accuracy.  

---

## 📊 Experiments

### 🔹 Experiment 1: Baseline CNN
- **Epochs**: 10  
- **Train Accuracy**: ↑ from 21.89% → 98.58%  
- **Validation Accuracy**: max 55.68% (Epoch 4), but decreased afterwards.  
- **Observation**: High overfitting. The model learns training data but generalizes poorly.  

---

### 🔹 Experiment 2: Regularization
- **Added Dropout layers** → reduced overfitting.  
- **Introduced ImageDataGenerator** → improved convergence.  
- **Result**: More stable validation accuracy, slower but better generalization.  

---

### 🔹 Experiment 3: Advanced Optimization
- Focused on **localizing fracture areas** within medical images.  
- The model highlights the relevant image fragment containing the fracture.  
- **Improved interpretability** for clinical use.  

---

## 📈 Results Summary

- ✅ Training accuracy improved significantly (up to ~98%).  
- ⚠️ Validation accuracy plateaued (~55-60%), highlighting the challenge of generalization in medical imaging.  
- 🔧 Regularization techniques (Dropout, Data Augmentation) improved robustness.  
- 🩻 Experiment 3 achieved fracture localization for better diagnostic support.  

---
## 🤝 Collaborators
This project was developed in collaboration with classmates as part of a coursework assignment.

🔗 Google Colab Link
You can run and explore the notebook using the following link:
👉 [Open in Google Colab](https://colab.research.google.com/drive/1uJjXF1dLpNti4Nit3BEN-C_nzTR3uUm9?usp=drive_link)

## 📂 Technologies Used

- **Python 3**  
- **TensorFlow / Keras**  
- NumPy, Pandas  
- Matplotlib / Seaborn  

---

## 🚀 Future Work

- Explore deeper CNN architectures (ResNet, VGG, EfficientNet).  
- Implement transfer learning with pre-trained models.  
- Apply Grad-CAM or saliency maps for better fracture localization.  
- Expand dataset for better generalization.  

---
## 📚 Academic Project

Academic project developed during the Bachelor's Degree in Biomedical Engineering.
Subject: medical image analysis and processing
Author: Esther Bermejo Martinez.
