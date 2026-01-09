# Exploring GAN Variants for Balancing Imbalanced Datasets



---

## 1. Introduction
Class imbalance is a common challenge in real-world machine learning problems,
especially in fraud detection. This project explores how **Generative Adversarial Networks (GANs)**
can be used to generate synthetic data for the minority class and improve classification performance.

---

## 2. Dataset
- **Credit Card Fraud Detection Dataset** (Kaggle)
- Binary classification problem
- Severe class imbalance (fraud < 1%)

---

## 3. Methodology
The project is implemented in four main stages:

### 3.1 Dataset Preprocessing
- Analyze class imbalance
- Apply feature scaling using StandardScaler
- Split data into majority and minority classes

### 3.2 GAN-based Data Generation
- **Vanilla GAN** trained on minority class only
- **WGAN (Wasserstein GAN)** used as an advanced GAN variant
- Synthetic fraud samples generated for data augmentation

### 3.3 Classification
An MLP classifier is trained under three scenarios:
1. Original imbalanced dataset
2. Dataset balanced using Vanilla GAN
3. Dataset balanced using WGAN

### 3.4 Evaluation
Models are evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- AUC-ROC
- Confusion Matrix

---

## 4. Repository Structure

notebooks/
01_Dataset_Selection_and_Preprocessing.ipynb
02_Vanilla_GAN_Tabular.ipynb 03_WGAN_Tabular.ipynb
04_Classifier_Evaluation.ipynb
---

## 5. How to Run
1. Open Notebook 01 and run all cells.
2. Open Notebook 02 and run all cells.
3. Open Notebook 03 and run all cells.
4. Open Notebook 04 and run all cells.

All intermediate files are stored in Google Drive for persistence.

---

