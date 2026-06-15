# OSCC Histopathology Classification using Deep Learning

## Overview

This project focuses on the classification of Oral Squamous Cell Carcinoma (OSCC) from histopathology images using deep learning techniques.

Two different architectures were implemented and evaluated:

1. EfficientNet-B0 Transfer Learning Model
2. Hybrid Multi-CNN Framework with Attention Mechanism

The project aims to improve automated OSCC detection while providing a more explainable and research-oriented deep learning pipeline.

---

# Dataset

Dataset: OSCC Histopathology Dataset

### Classes
- Normal
- OSCC

### Image Selection
- Original 100x images only
- 400x images removed
- Pre-augmented images removed

### Dataset Preparation
- Duplicate removal
- Corruption check
- Cross-split leakage detection
- Train / Validation / Test split

---

# Preprocessing

The preprocessing pipeline includes:

- Resize (224 × 224)
- Horizontal Flip
- Vertical Flip
- Rotation
- Random Brightness & Contrast
- CLAHE Enhancement
- ImageNet Normalization

Online augmentation is performed during training using Albumentations.

---

# Model 1: EfficientNet-B0

## Architecture

Input Image
↓
EfficientNet-B0
↓
Feature Extraction
↓
Classification Layer
↓
Normal / OSCC

## Transfer Learning

The final classifier was modified to:

```python
nn.Linear(1280, 2)
```

### Results

- Test Accuracy: 94.44%
- Precision: 100%
- Recall: 93.33%
- F1-score: 96.55%
- ROC-AUC: 99.26%

---

# Model 2: Hybrid Multi-CNN Framework

## Architecture

Input Histopathology Image
↓
EfficientNet-B0 Encoder
↓
1280 Deep Features
↓
Feature Refinement CNN
↓
128 Refined Features
↓
SE Attention Block
↓
Classification Layer
↓
Normal / OSCC

---

## CNN 1 – EfficientNet-B0 Encoder

Purpose:
- Deep feature extraction
- Tissue morphology learning
- Cancer pattern detection

Output:
- 1280 feature representation

---

## CNN 2 – Feature Refinement Network

Architecture:

1280
↓
512
↓
256
↓
128

Purpose:
- Feature compression
- Noise reduction
- Pathology-specific learning

---

## SE Attention Block

Purpose:
- Learn feature importance
- Focus on cancer-sensitive features
- Suppress less useful features

---

## Early Stopping

Implemented to:
- Prevent overfitting
- Save the best model
- Stop unnecessary training

---

## Stratified 5-Fold Cross Validation

Used to:
- Evaluate model stability
- Reduce split bias
- Improve scientific validity

Results:

- Average Accuracy: 87.50%
- Average F1-score: 92.15%

---

# Hybrid Model Results

### Final Test Performance

| Metric | Score |
|----------|----------|
| Accuracy | 96.30% |
| Precision | 97.78% |
| Recall | 97.78% |
| F1-score | 97.78% |
| ROC-AUC | 98.77% |

### Confusion Matrix

| Actual / Predicted | Normal | OSCC |
|-------------------|---------|------|
| Normal | 8 | 1 |
| OSCC | 1 | 44 |

---

# Technologies Used

- Python
- PyTorch
- Torchvision
- Albumentations
- NumPy
- OpenCV
- Scikit-Learn
- Matplotlib
- Seaborn
- Google Colab

---

# Key Features

- Transfer Learning
- Hybrid Multi-CNN Architecture
- Feature Refinement Learning
- Attention Mechanism
- Early Stopping
- Stratified 5-Fold Cross Validation
- Explainable AI Ready (Grad-CAM Compatible)

---

# Repository Structure

```
.
├── efficientnet50.ipynb
├── MultiCNN.ipynb
├── README.md
└── models/
```

---

# Future Work

- Grad-CAM Visualization
- Suspicious Region Localization
- Risk Score Estimation
- FastAPI Deployment
- Web Application Integration

---

# Authors

OSCC Histopathology Classification Project

Developed as part of a Deep Learning and Medical Image Analysis project.