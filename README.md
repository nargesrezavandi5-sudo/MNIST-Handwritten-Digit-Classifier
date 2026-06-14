# MNIST-Handwritten-Digit-Classifier
This project implements a Convolutional Neural Network (CNN) to classify handwritten digits from the MNIST dataset. The model achieves an impressive accuracy of 98.91%, utilizing techniques such as Batch Normalization, Dropout, and MaxPooling to ensure robust generalization and prevent overfitting.
# MNIST Digit Exploration

This project focuses on the exploration and classification of handwritten digits using a Convolutional Neural Network (CNN) trained on the MNIST dataset. By implementing advanced layers such as Batch Normalization and Dropout, this model achieves a high accuracy of **98.91%**.

## Project Overview
The core objective of this project was to explore deep learning architectures and optimize a model capable of recognizing handwritten digits with high precision. Through iterative tuning, the final architecture effectively balances complexity and performance.

## Model Architecture
The model is built using **TensorFlow/Keras** with the following sequential structure:
- **Convolutional Layers**: Feature extraction from 28x28 grayscale images.
- **Batch Normalization**: Ensuring stable and fast training convergence.
- **Dropout (0.2)**: Regularization technique to minimize overfitting.
- **Max Pooling**: Efficient spatial downsampling.
- **Dense Layers**: Final classification into 10 distinct digit classes (0-9).
