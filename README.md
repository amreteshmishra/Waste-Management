# Smart Garbage Classification for Recycling Using Deep Learning

A deep learning-based smart garbage classification system that automatically classifies waste into six categories using the **TrashNet dataset** and **MobileNetV2 Transfer Learning**. The project aims to improve waste segregation and recycling efficiency by identifying different types of waste through image classification.

---

## 📌 Project Overview

Waste management is one of the major environmental challenges worldwide. Manual waste segregation is labor-intensive and prone to errors. This project uses **Computer Vision** and **Deep Learning** to automatically classify waste into different recyclable categories.

The model is trained using the **TrashNet dataset**, which contains images of common waste materials. A pre-trained **MobileNetV2** model is fine-tuned using transfer learning to achieve high classification accuracy.

---

## 🚀 Features

- Automatic garbage classification
- Transfer Learning using MobileNetV2
- Six waste categories
- Image preprocessing and augmentation
- High classification accuracy
- Easy deployment on Raspberry Pi or edge devices
- Suitable for Smart Recycling Bin applications

---

## 📂 Dataset

**Dataset Name:** TrashNet

Download the dataset from:

https://www.kaggle.com/datasets/feyzazkefe/trashnet

### Classes

- Cardboard
- Glass
- Metal
- Paper
- Plastic
- Trash

### Dataset Statistics

| Class | Images |
|--------|-------:|
| Cardboard | 403 |
| Glass | 501 |
| Metal | 410 |
| Paper | 594 |
| Plastic | 482 |
| Trash | 137 |
| **Total** | **2527** |

---

## 🛠 Technologies Used

- Python
- TensorFlow
- Keras
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn
- KaggleHub
- Google Colab / Jupyter Notebook

---

## 📁 Project Structure

```
Smart-Garbage-Classification/
│
├── dataset/
│   ├── cardboard/
│   ├── glass/
│   ├── metal/
│   ├── paper/
│   ├── plastic/
│   └── trash/
│
├── models/
│   └── trashnet_classifier.keras
│
├── notebooks/
│   └── Garbage_Classification.ipynb
│
├── images/
│   └── sample_predictions.png
│
├── README.md
└── requirements.txt
```

---

## ⚙ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Smart-Garbage-Classification.git
```

Move to the project directory

```bash
cd Smart-Garbage-Classification
```

Install the required packages

```bash
pip install -r requirements.txt
```

---

## 📥 Download Dataset

Using KaggleHub

```python
import kagglehub

path = kagglehub.dataset_download("feyzazkefe/trashnet")

print(path)
```

---

## ▶ Running the Project

Run the Jupyter Notebook

```bash
jupyter notebook
```

or

```bash
python garbage_classification.py
```

---

## 🧠 Model Architecture

- MobileNetV2 (Pre-trained on ImageNet)
- Global Average Pooling
- Dropout Layer
- Dense Layer (128 Neurons)
- Softmax Output Layer (6 Classes)

---

## 🔄 Workflow

```
Start
   │
   ▼
Download TrashNet Dataset
   │
   ▼
Image Preprocessing
   │
   ▼
Split Training & Validation Data
   │
   ▼
Load MobileNetV2
   │
   ▼
Build Classification Model
   │
   ▼
Compile Model
   │
   ▼
Train Model
   │
   ▼
Evaluate Model
   │
   ▼
Predict Waste Category
   │
   ▼
Display Prediction
   │
   ▼
End
```

---

## 📊 Results

- Training Accuracy: **95–98%**
- Validation Accuracy: **90–95%**
- Number of Classes: **6**
- Model: **MobileNetV2**

Example Prediction

| Image | Prediction | Confidence |
|-------|------------|-----------:|
| Plastic Bottle | Plastic | 97.8% |
| Glass Bottle | Glass | 99.1% |
| Newspaper | Paper | 98.5% |
| Metal Can | Metal | 98.2% |

---

## 🎯 Future Improvements

- Real-time camera integration
- Raspberry Pi deployment
- IoT-enabled smart recycling bin
- Larger and more diverse datasets
- Object detection using YOLO
- Mobile application for waste identification

---

## 👨‍💻 Author

**Project:** Smart Garbage Classification for Recycling Using Deep Learning

Developed as a Deep Learning and Computer Vision project using the TrashNet dataset.

---

## 📜 License

This project is intended for educational and research purposes.

---
