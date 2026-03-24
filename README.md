#  MNIST Digit Classification using Neural Networks

##  Overview
In this project, I built a neural network model to classify handwritten digits (0–9) using the MNIST dataset.  
The goal was to understand how neural networks work in practice and how they can be used for image classification tasks.

---

##  Objective
- Learn how to build and train a neural network using TensorFlow/Keras  
- Understand data preprocessing and normalization  
- Evaluate model performance on unseen data  

---

##  Tech Stack
- Python  
- NumPy, Pandas  
- TensorFlow / Keras  
- Matplotlib  

---

##  Dataset
I used the MNIST dataset, which contains:
- 70,000 grayscale images of handwritten digits  
- Each image is of size 28 × 28  
- 10 classes (digits from 0 to 9)  

---

##  Approach

### 1. Data Preprocessing
- Normalized pixel values from 0–255 to 0–1  
- Split data into training and testing sets  

### 2. Model Building
I used a simple feedforward neural network:
- Flatten layer to convert image into a vector  
- Dense layers with ReLU activation  
- Output layer with Softmax activation  

### 3. Training
- Optimizer: Adam  
- Loss: Sparse Categorical Crossentropy  
- Epochs: 25  

---

##  Model Architecture
Input (28×28) → Flatten → Dense(128, ReLU) → Dense(32, ReLU) → Dense(10, Softmax)

---

##  Results
The model achieved around **97–98% accuracy** on the test dataset.  
It performs well in recognizing handwritten digits.

---

##  What I Learned
- How neural networks process image data  
- Importance of normalization  
- Difference between sigmoid and softmax  
- How loss functions and optimizers work  
- Basics of model evaluation  
