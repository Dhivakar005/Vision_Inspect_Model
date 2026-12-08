# Vision_Inspect_Model
VisionInspect AI is a machine-learning-based manufacturing defect detection and quality inspection system. It uses OpenCV, HOG feature extraction, Isolation Forest, and One-Class SVM to identify product abnormalities through image-based inspection, with a FastAPI backend and web frontend.


# VisionInspect AI – Manufacturing Defect Detection & Quality Inspection System

## Project Overview

VisionInspect AI is a computer vision and machine-learning-based project developed as part of the Infosys Springboard 7.0 Internship Program.

The project aims to support automated manufacturing quality inspection by analyzing product images and identifying potential defects or abnormalities.

The initial milestone focuses on developing a machine-learning-based defect detection prototype using image preprocessing, feature extraction, and anomaly detection algorithms.

## Milestone 1 – Implementation

The first milestone includes:

- Image preprocessing using OpenCV.
- Feature extraction using Histogram of Oriented Gradients (HOG).
- Defect detection using Isolation Forest.
- Anomaly detection using One-Class Support Vector Machine (One-Class SVM).
- Model training and evaluation.
- Saving trained machine-learning models.
- Backend development using FastAPI.
- Frontend development using HTML, CSS, and JavaScript.
- Connecting the frontend with the backend for image-based predictions.

## Technology Stack

**Programming Language:** Python

**Machine Learning:** Scikit-learn

**Computer Vision:** OpenCV, HOG

**Data Processing:** NumPy, Pandas

**Backend:** FastAPI

**Frontend:** HTML, CSS, JavaScript

**Development Tools:** Jupyter Notebook, Git, GitHub

## Project Structure

```text
VisionInspect_AI/
│
├── datasets/
├── MVTec_AD/
├── extracted_features/
├── models/
├── results/
│
├── backend/
│   └── app/
│       ├── main.py
│       └── services/
│           └── prediction.py
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── Vision_Inspect_AI.ipynb
└── README.md
```

## Future Development

The upcoming development phases aim to extend the prototype with advanced deep-learning models, defect segmentation, defect classification, severity assessment, automated quality control, and production analytics.

The long-term objective is to develop an integrated AI-powered manufacturing quality inspection platform.

## Internship

**Program:** Infosys Springboard 7.0  
**Project:** VisionInspect AI – Manufacturing Defect Detection & Quality Inspection System  
**Milestone:** Milestone 1 – Machine Learning-Based Defect Detection Prototype
