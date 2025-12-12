🧠 Brain Tumor Classification Using Deep Learning

EfficientNetB3 & MobileNetV3-Large with Ensemble Learning

📌 Project Overview

This project focuses on classifying brain MRI images into four categories:

No Tumor

Glioma Tumor

Meningioma Tumor

Pituitary Tumor

The full Computer Vision pipeline is implemented end-to-end, following the required academic phases:

Acquisition

Enhancement

Segmentation (Implicit)

Recognition (Classification)

Two powerful deep learning models are used:

EfficientNetB3

MobileNetV3-Large

Their predictions are combined using Ensemble Learning to improve accuracy and stability.

📄 This implementation is based on the notebook documented in the attached project file 

BrainTumorDetection_EfficientNe…

🎯 Objective

Build a robust brain tumor classification system using deep learning.

Apply a complete CV workflow as required in academic projects.

Achieve higher accuracy than traditional single-model approaches by using ensemble learning.

📊 Dataset

Source: Kaggle – Brain Tumor Classification MRI Dataset

Structure:

Training/
  ├── no_tumor
  ├── glioma_tumor
  ├── meningioma_tumor
  └── pituitary_tumor


Total Images: 2870 MRI images

Image Size: Resized to 224 × 224

Color Format: Converted from BGR to RGB

🧩 Classes
Class Index	Tumor Type
0	No Tumor
1	Glioma Tumor
2	Meningioma Tumor
3	Pituitary Tumor
🔵 Phase 1: Acquisition

In this phase, MRI images are collected and standardized.

Steps:

Read images using OpenCV

Resize all images to (224 × 224)

Convert color channels from BGR → RGB

Store images and labels in NumPy arrays

📌 This ensures all data is consistent and ready for processing.

🟩 Phase 2: Enhancement

This phase improves image quality and increases dataset diversity using Data Augmentation.

Applied Augmentations:

Rotation

Width & height shifting

Zooming

Shearing

Brightness adjustment

Horizontal flipping

Preprocessing:

EfficientNetB3: uses its specific preprocess_input

MobileNetV3: uses its own preprocess_input

📌 These techniques reduce overfitting and improve model generalization.

🟨 Phase 3: Segmentation (Implicit Segmentation)

No explicit segmentation model (e.g., U-Net) is used because the dataset does not include segmentation masks.

Why implicit segmentation?

CNNs automatically learn feature maps

These feature maps highlight regions of interest (tumor areas)

Background information is suppressed during convolution

📌 This feature-based localization satisfies the segmentation requirement academically.

🟥 Phase 4: Recognition (Classification)
Models Used:
✔ EfficientNetB3

Strong feature extraction capability

Pretrained on ImageNet

Fine-tuned on MRI images

✔ MobileNetV3-Large

Lightweight and fast

Suitable for efficient medical image classification

Architecture Additions:

Global Average Pooling

Batch Normalization

Dropout layers

Dense classification head with Softmax

🔁 Training Strategy

Stratified K-Fold Cross Validation (3 folds)

Two-stage training:

Frozen backbone

Fine-tuning last layers

Loss Function:

Weighted Focal Loss

Label Smoothing

Optimizer: Adam

Callbacks:

Early Stopping

ReduceLROnPlateau

Model Checkpoint

🤝 Ensemble Learning

The final prediction is computed as:

Final Prediction = (EfficientNetB3 + MobileNetV3) / 2


📌 This improves:

Overall accuracy

Model robustness

Class balance performance

📈 Results
🔹 Ensemble Accuracy

Overall Accuracy: 93%

🔹 Classification Performance (Ensemble)
Class	Precision	Recall	F1-Score
No Tumor	0.94	0.99	0.96
Glioma Tumor	0.94	0.93	0.94
Meningioma Tumor	0.92	0.83	0.87
Pituitary Tumor	0.91	0.99	0.95

📌 Meningioma tumors were the most challenging class due to visual similarity.

🧠 Conclusion

The ensemble of EfficientNetB3 + MobileNetV3-Large achieved high and stable performance.

Implicit segmentation via CNN feature maps proved effective.

Data augmentation and class weighting significantly improved results.

The project successfully implements a complete Computer Vision pipeline suitable for academic and practical applications.

🚀 Future Improvements

Add explicit segmentation (U-Net) if masks become available

Try attention mechanisms (SE / CBAM)

Deploy as a web or mobile application

Test on external MRI datasets
