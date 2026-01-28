# 📌 ANN vs CNN on CIFAR-10: A Comparative Deep Learning Study

## 🧠 Project Overview
This project presents a comparative performance analysis between **Artificial Neural Networks (ANNs)** and **Convolutional Neural Networks (CNNs)** using the **CIFAR-10 image classification dataset**. The objective is to demonstrate why CNN architectures outperform traditional fully connected neural networks in computer vision tasks.

The notebook covers model design, training, evaluation, and performance comparison using standard deep learning metrics and visualizations.

---

## 📂 Dataset Information

- **Dataset:** CIFAR-10  
- **Total Images:** 60,000 color images  
- **Image Size:** 32 × 32 pixels  
- **Number of Classes:** 10  

**Classes:**  
Airplane, Automobile, Bird, Cat, Deer, Dog, Frog, Horse, Ship, Truck  

CIFAR-10 is a benchmark dataset widely used for image classification research.

<img width="1022" height="705" alt="Image" src="https://github.com/user-attachments/assets/b2f90def-c213-4e79-ab1c-958f98b77ef9" />

---

## 🎯 Project Objectives

- Understand architectural differences between ANN and CNN  
- Train both models on identical data conditions  
- Compare performance using evaluation metrics  
- Demonstrate CNN superiority for image-based tasks  

---

## 🏗️ Model Architectures

### 🔹 Artificial Neural Network (ANN)

A fully connected neural network where images are flattened before training.

**Structure:**
- Input layer (Flattened image)
- Dense layers with ReLU activation
- Output layer with Softmax

**Limitation:**  
Does not preserve spatial relationships between pixels.

---

### 🔹 Convolutional Neural Network (CNN)

Designed specifically for image processing using convolution operations.

**Structure:**
- Convolutional layers (feature extraction)
- ReLU activation
- MaxPooling layers
- Flatten layer
- Dense layers
- Output layer with Softmax

**Advantage:**  
Learns spatial hierarchies such as edges, shapes, and object features.

---

## ⚙️ Training Configuration

| Parameter        | Value |
|------------------|------|
| Optimizer        | Adam |
| Loss Function    | Categorical Crossentropy |
| Epochs           | *Your value* |
| Batch Size       | *Your value* |

---

## 📊 Evaluation Metrics

- Training Accuracy  
- Validation/Test Accuracy  
- Loss Curves  
- Performance Comparison Graphs  

---

## 📈 Results & Performance Comparison

| Model | Training Accuracy | Test Accuracy | Observation |
|-------|------------------|---------------|-------------|
| ANN   | Lower            | Lower         | Struggles with spatial features |
| CNN   | Higher           | Higher        | Strong feature extraction |

### 🔍 Key Finding
CNN significantly outperforms ANN because it:
- Detects local features  
- Preserves spatial structure  
- Shares parameters efficiently  
- Reduces overfitting  

---

## 🧩 Why CNN Performs Better

| Factor | ANN | CNN |
|--------|-----|-----|
| Understands image structure | ❌ | ✅ |
| Preserves spatial features | ❌ | ✅ |
| Feature extraction | Manual | Automatic |
| Suitability for vision tasks | Limited | Excellent |

---

## 🖼️ Visualizations Included

- Accuracy vs Epoch graph  



- Loss vs Epoch graph  
- Model performance comparison  

---

## 🛠️ Technologies Used

- Python  
- TensorFlow / Keras  
- NumPy  
- Matplotlib  
- Kaggle Notebook Environment  

---

## 🚀 Future Improvements

- Data Augmentation  
- Deeper CNN architectures  


---

## 👨‍💻 Author

**Md. Sadikujjaman**  
Aspiring Data & AI Professional  
Interested in Computer Vision, Machine Learning, and AI Applications
- [Kaggle](https://www.kaggle.com/mdsadikujjamanshihab)
- [GitHub](https://github.com/mdsadikujjaman)
