# Colon Cancer Histopathology Classification using Inception Architecture

## 📌 Project Overview
This project aims to detect and classify colon cancer from histopathological images using Deep Learning. Instead of using pre-trained weights, I implemented the **Inception (GoogLeNet)** architecture from scratch to understand the complexity of feature extraction in medical imaging.

The model classifies images into two categories:
1.  **Colon Adenocarcinoma** (Malignant)
2.  **Colon Benign Tissue** (Non-cancerous)

## 📂 Dataset
The dataset used is the **Lung and Colon Cancer Histopathological Images**, specifically the colon cancer subset.
* **Total Images:** 10,000 (5,000 per class)
* **Image Size:** Resized to 224x224 pixels


## 🛠 Tech Stack
* **Language:** Python 3.x
* **Framework:** TensorFlow / Keras
* **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
* **Environment:** Jupyter Notebook / Kaggle Kernel

## 🧠 Model Architecture
I constructed the **Inception (GoogLeNet)** architecture manually without using Transfer Learning.
* **Core Components:** Custom Inception modules (combinations of 1x1, 3x3, 5x5 Convolutions and MaxPooling).
* **Optimization:** * Optimizer: SGD (Stochastic Gradient Descent)
    * Loss Function: Binary Crossentropy
    * Regularization: Dropout layers to prevent overfitting.
    * Callbacks: ModelCheckpoint to save the best weights based on validation loss.


## 🚀 How to Run
1.  Clone the repository:
    ```bash
    git clone [https://github.com/ngochnn7/Transfer-Learning-Methods-for-Colon-Cancer-Classification]
    ```
2.  Install dependencies:
    ```bash
    pip install tensorflow pandas numpy matplotlib scikit-learn
    ```
3.  Run the notebook:
    ```bash
    jupyter notebook notebook9fa00f265d.ipynb
    ```


---
