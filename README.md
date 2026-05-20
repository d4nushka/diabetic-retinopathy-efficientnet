# Diabetic Retinopathy Detection — Efficient E-DenseNet

**Team:** Akshat, Paras, Aashi, Anushka, Rudrika | 2nd-Year CS Undergraduates, VIT Bhopal

## About
An automated Diabetic Retinopathy grading system using EfficientNet-B5 with ordinal regression. Trained on the APTOS 2019 dataset (3,662 retinal fundus images) across 5 severity grades.

## Key Highlights
- **QWK Score: 0.9096** — outperforms the E-DenseNet baseline (0.75) and inter-rater baseline (~0.85)
- Ben Graham preprocessing for illumination correction
- Custom Focal-Ordinal loss function to handle class imbalance
- 3-phase training strategy to preserve learned features

## Tech Stack
Python · EfficientNet-B5 · PyTorch · Kaggle T4 GPU · APTOS 2019 Dataset

## Status
🔬 Research paper under preparation — to be submitted under faculty supervision.# diabetic-retinopathy-efficientnet
Automated DR grading using EfficientNet-B5 | QWK: 0.9096
