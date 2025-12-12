# 🧠 Brain Tumor Classification Using Deep Learning
## EfficientNetB3 & MobileNetV3-Large (Ensemble Model)

---

## 📌 Project Overview
This project aims to **classify brain MRI images** into four tumor categories using deep learning.
A complete **Computer Vision pipeline** is implemented following academic requirements:

1. **Acquisition**
2. **Enhancement**
3. **Segmentation (Implicit)**
4. **Recognition (Classification)**

Two pretrained CNN models are used:
- **EfficientNetB3**
- **MobileNetV3-Large**

Their predictions are combined using **Ensemble Learning** to improve accuracy and robustness.

---

## 🎯 Objective
- Build an accurate brain tumor classification system.
- Apply a full CV workflow from data acquisition to evaluation.
- Improve performance using ensemble learning instead of a single model.

---

## 📊 Dataset Description
- **Source:** Kaggle – Brain Tumor Classification MRI Dataset
- **Total Images:** 2870 MRI images
- **Image Size:** 224 × 224
- **Color Format:** RGB

### Dataset Structure

---

## 🧩 Classes
| Label | Class Name |
|------|------------|
| 0 | No Tumor |
| 1 | Glioma Tumor |
| 2 | Meningioma Tumor |
| 3 | Pituitary Tumor |

---

## 🔵 Phase 1: Acquisition
In this phase, MRI images are collected and prepared for processing.

### Steps:
- Read images using **OpenCV**
- Resize all images to **224 × 224**
- Convert color channels from **BGR → RGB**
- Store images and labels in NumPy arrays

📌 This phase ensures data consistency and standardization.

---

## 🟩 Phase 2: Enhancement
The goal of this phase is to improve image quality and increase dataset diversity.

### 🔧 Data Augmentation Techniques
- Rotation
- Width & height shifting
- Zooming
- Shearing
- Brightness adjustment
- Horizontal flipping

### 🔧 Preprocessing
- **EfficientNetB3:** EfficientNet-specific preprocessing
- **MobileNetV3:** MobileNetV3-specific preprocessing

📌 Data enhancement reduces overfitting and improves generalization.

---

## 🟨 Phase 3: Segmentation (Implicit)
No explicit segmentation model (e.g., U-Net) is used due to the absence of segmentation masks.

### Implicit Segmentation Explanation:
- CNN convolutional layers learn feature maps
- Tumor regions are automatically highlighted
- Irrelevant background information is suppressed

📌 Feature-based localization satisfies the segmentation requirement.

---

## 🟥 Phase 4: Recognition (Classification)

### Models Used
#### ✔ EfficientNetB3
- Strong feature extractor
- Pretrained on ImageNet
- Fine-tuned for medical images

#### ✔ MobileNetV3-Large
- Lightweight and efficient
- High performance with lower computational cost

### Classification Head
- Global Average Pooling
- Batch Normalization
- Dropout layers
- Dense layer with Softmax activation

---

## 🔁 Training Strategy
- **Stratified K-Fold Cross Validation** (3 folds)
- **Two-stage training:**
  - Stage 1: Frozen backbone
  - Stage 2: Fine-tuning last layers
- **Loss Function:** Weighted Focal Loss with Label Smoothing
- **Optimizer:** Adam
- **Callbacks:**
  - Early Stopping
  - ReduceLROnPlateau
  - Model Checkpoint

---

## 🤝 Ensemble Learning
Final predictions are calculated as:


📌 Ensemble learning improves stability and overall performance.

---

## 📈 Results

### 🔹 Overall Ensemble Accuracy
**93% Accuracy**

### 🔹 Classification Report
| Class | Precision | Recall | F1-score |
|------|----------|--------|----------|
| No Tumor | 0.94 | 0.99 | 0.96 |
| Glioma Tumor | 0.94 | 0.93 | 0.94 |
| Meningioma Tumor | 0.92 | 0.83 | 0.87 |
| Pituitary Tumor | 0.91 | 0.99 | 0.95 |

📌 Meningioma tumors were the most challenging class.

---

## 🧠 Conclusion
- The ensemble model achieved **high accuracy and robustness**.
- Implicit segmentation via CNNs proved effective.
- Data augmentation and class weighting improved model performance.
- The project successfully implements a **complete Computer Vision pipeline**.

---

## 🚀 Future Work
- Apply explicit segmentation if masks are available
- Use attention mechanisms (CBAM / SE)
- Deploy the model as a web or mobile application
- Evaluate on external MRI datasets
