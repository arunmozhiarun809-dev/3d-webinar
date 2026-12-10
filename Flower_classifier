---
title: FlowerAI
emoji: 🌼
colorFrom: green
colorTo: yellow
sdk: gradio
sdk_version: 4.44.1
app_file: app.py
pinned: false
---

# FlowerAI – Smart Flower Identification System

## Introduction
FlowerAI is a deep learning web application that identifies five flower types (daisy, dandelion, rose, sunflower, tulip) from a photograph. It is built with TensorFlow/Keras, MobileNetV2 transfer learning, and a Gradio interface.

## Problem Statement
Identifying flowers from photographs usually requires botanical knowledge. This project explores whether a convolutional neural network can make that task quick and accessible for five common flower types.

## Objectives
- Compare a baseline CNN with MobileNetV2 transfer learning and fine-tuning.
- Select the best model using validation data only.
- Deploy the model as an interactive web application with a confidence threshold.

## Features
- Image upload (JPG, JPEG, PNG)
- Predicted flower name and confidence percentage
- Top three predictions with probabilities
- "Not Sure" response below a configurable threshold (default 70%)
- Error handling for invalid or missing images

## Technologies Used
Python, TensorFlow/Keras, MobileNetV2, NumPy, Pillow, Matplotlib, scikit-learn, Gradio, Hugging Face Spaces, GitHub.

## Dataset
TensorFlow Flowers dataset: [INSERT TOTAL] images in five classes. Split 70% training, 15% validation, 15% test, stratified with seed 42. The dataset is not included in this repository.

## Model Architecture
- Selected model: [INSERT SELECTED MODEL FROM STAGE 7]
- Input: 224 × 224 × 3 RGB images
- Output: 5-class softmax
- Total parameters: [INSERT]

## Model Performance (test set)
- Test accuracy: [INSERT from test_results.json]
- Test loss: [INSERT]
- Per-class results: see `test_classification_report.txt`
- Confusion matrix: `confusion_matrix.png`

## Installation
```bash
git clone https://github.com/YOUR-USERNAME/flower-identifier.git
cd flower-identifier
python -m venv venv
venv\Scripts\activate        # Windows; use source venv/bin/activate on macOS/Linux
pip install -r requirements.txt
```

## How to Run
```bash
python app.py
```
Then open http://127.0.0.1:7860 in your browser.

## Screenshots
[Add screenshots of the app here]

## Limitations
- Only five flower types are supported. Other plants and non-flower images will produce unreliable results.
- Accuracy depends on lighting, background, and image quality.
- The model was trained on a relatively small dataset.
- Confidence is not a guarantee of correctness.

## Future Enhancements
Add more flower categories, an "Other / Unknown" class, Grad-CAM explanations, EfficientNetB0 comparison, and a TensorFlow Lite mobile version.

## Developer
[YOUR NAME], [YOUR COLLEGE], [YOUR REGISTER NUMBER]
