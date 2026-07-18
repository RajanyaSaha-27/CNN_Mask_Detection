
# 😷 Face Mask Detection using CNN

A deep learning-based image classification project that detects whether a person is **wearing a face mask** or **not wearing a face mask** using a **Convolutional Neural Network (CNN)** built with TensorFlow/Keras.

## 📌 Project Overview

This project performs **binary image classification** on facial images to determine:

- 😷 **With Mask**
- ❌ **Without Mask**

The model is trained using a CNN on labeled face images and can classify unseen images after training.

---

## 🚀 Features

- Binary Image Classification
- Convolutional Neural Network (CNN)
- Image Preprocessing & Data Augmentation
- Train/Test Dataset Split
- Model Training using TensorFlow/Keras
- Accuracy & Loss Visualization
- Single Image Prediction
- Model Saving and Loading

---

## 🛠️ Tech Stack

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- OpenCV
- Google Colab

---

## 📂 Dataset Structure

```
dataset/
│
├── train/
│   ├── with_mask/
│   └── without_mask/
│
└── test/
    ├── with_mask/
    └── without_mask/
```

---

## 🧠 CNN Architecture

The model consists of:

- Conv2D (32 Filters)
- MaxPooling2D
- Conv2D (64 Filters)
- MaxPooling2D
- Conv2D (128 Filters)
- MaxPooling2D
- Flatten Layer
- Dense Layer (128 Units)
- Dropout (0.5)
- Output Layer (Sigmoid)

---

## ⚙️ Training Configuration

| Parameter | Value |
|-----------|-------|
| Image Size | 128 × 128 |
| Batch Size | 32 |
| Optimizer | Adam |
| Loss Function | Binary Crossentropy |
| Activation | ReLU & Sigmoid |
| Epochs | 5 |

---

## 📈 Training Results

The model was trained for **5 epochs** and evaluated using validation data.

Generated outputs include:

- Training Accuracy
- Validation Accuracy
- Training Loss
- Validation Loss

---

## 📊 Visualizations

The notebook generates:

- Accuracy vs Epoch Graph
- Loss vs Epoch Graph

These graphs help analyze model performance and detect overfitting or underfitting.

---

## 🔍 Prediction

After training, the saved model can classify a new face image as:

- 😷 With Mask
- ❌ Without Mask

---

## ▶️ How to Run

1. Clone the repository

```bash
git clone https://github.com/your-username/your-repository.git
```

2. Install dependencies

```bash
pip install tensorflow numpy matplotlib opencv-python
```

3. Organize the dataset as shown above.

4. Open the notebook in Google Colab or Jupyter Notebook.

5. Run all cells to train the CNN model.

6. Use the prediction section to classify new images.

---

## 📁 Project Structure

```
Face-Mask-Detection/
│
├── dataset/
│   ├── train/
│   └── test/
│
├── Face_Mask_Detection.ipynb
├── README.md
```

---

## 🎯 Future Improvements

- Transfer Learning (MobileNetV2 / ResNet50)
- Real-time Face Mask Detection using Webcam
- Live Video Stream Prediction
- Model Deployment using Streamlit or Flask
- TensorFlow Lite for Mobile Devices

---

## 👨‍💻 Author

**Rajanya Saha**

B.Tech CSE (AI & ML)

---

⭐ If you found this project helpful, consider giving it a star!
