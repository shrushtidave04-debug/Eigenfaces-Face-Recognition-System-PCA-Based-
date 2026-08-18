# Eigenfaces-Based Face Recognition System

## Overview

This project implements a classical face recognition system using the **Eigenfaces approach**. The method uses **Principal Component Analysis (PCA)** to reduce the dimensionality of facial images and represent them using important facial patterns called Eigenfaces.

The reduced face representations are then compared using **K-Nearest Neighbors (KNN)** to identify the closest matching person.

The project demonstrates both the mathematical working of PCA and its practical application to face recognition.

## Objectives

- Understand the mathematical concept behind the Eigenfaces algorithm.
- Preprocess and normalize facial image data.
- Apply PCA for dimensionality reduction.
- Extract Eigenfaces from facial images.
- Project faces into a lower-dimensional face space.
- Use KNN for face classification.
- Evaluate the recognition performance of the system.

## Dataset

The project uses the **AT&T (ORL) Face Database** for practical system implementation.

- **20 subjects**
- **10 images per subject**
- **200 total images**
- Grayscale images
- Image resolution: **92 × 112 pixels**
- **9 images per subject used for training**
- **1 image per subject used for testing**

A small custom dataset was also used to demonstrate the mathematical steps of PCA, including mean face calculation, Eigenface generation, projection, and image reconstruction.

## Methodology

### 1. Image Preprocessing

The facial images are converted to grayscale, resized to a consistent format, and converted into numerical vectors using pixel values.

### 2. Mean Face Calculation

The average face of the training images is calculated. Each face is then mean-centered by subtracting the mean face.

### 3. PCA and Eigenface Extraction

PCA is applied to the mean-centered images to identify the directions of maximum variation.

The principal components obtained from PCA are called **Eigenfaces**. These Eigenfaces represent important patterns and variations present across the facial images.

### 4. Dimensionality Reduction

Instead of using all pixel values, only the most important Eigenfaces are retained. In the system implementation, **35 Eigenfaces were used**, retaining approximately **99% of the dataset variance**.

### 5. Face Projection

Each face is projected onto the selected Eigenfaces to obtain a lower-dimensional feature vector, also called its **weight vector**.

### 6. Face Recognition

The projected test face is compared with the training faces using **Euclidean distance** and KNN. The face with the closest representation is selected as the predicted identity.

### 7. Image Reconstruction

Faces are reconstructed using the selected Eigenfaces to visualize how much facial information is preserved after dimensionality reduction.

## Results

The system achieved approximately **98–100% recognition precision** for 20 subjects using 35 Eigenfaces.

The results also showed that:

- Around **99% variance** was retained using 35 Eigenfaces.
- Recognition performance remained high with sufficient variance retention.
- Recognition performance decreased when too few principal components were retained.
- Distinct clusters were observed when faces were visualized in the reduced PCA space.

## Technologies Used

- Python
- NumPy
- Matplotlib
- Principal Component Analysis (PCA)
- K-Nearest Neighbors (KNN)
- Euclidean Distance

## Limitations

The system performs best under controlled conditions. Its performance can decrease with changes in:

- Facial pose
- Lighting conditions
- Image alignment
- Facial expressions
- Occlusion

The model is also designed to recognize individuals present in the training dataset.

## Future Scope

Possible improvements include:

- Better face alignment and preprocessing
- Handling different lighting and poses
- Testing on larger and more diverse datasets
- Exploring Fisherfaces/LDA
- Developing a real-time face recognition system using OpenCV
