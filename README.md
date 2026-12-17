
# Handwritten Character Recognition Using CNN

## 1. Project Overview

Handwritten Character Recognition is a Machine Learning project that identifies handwritten digits from images. This project uses a Convolutional Neural Network (CNN) to recognize digits from 0 to 9.

The model is trained and tested using the MNIST Handwritten Digits Dataset.

## 2. Objectives

- Load and explore the MNIST dataset.
- Preprocess handwritten digit images.
- Build a CNN model.
- Train and evaluate the model.
- Predict handwritten digits from images.

## 3. Dataset

**Dataset Name:** MNIST Handwritten Digits Dataset

**Source:** TensorFlow Keras

**Dataset Details:**
- Total Images: 70,000
- Training Images: 60,000
- Testing Images: 10,000
- Image Size: 28 × 28 pixels
- Image Type: Grayscale
- Classes: 10 (Digits 0–9)

Dataset Link: https://keras.io/api/datasets/mnist/

## 4. Technologies Used

- Python
- Google Colab
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 5. Model Architecture

The project uses a Convolutional Neural Network (CNN) with the following layers:

1. Input Layer
2. Convolutional Layer (32 filters)
3. Max Pooling Layer
4. Convolutional Layer (64 filters)
5. Max Pooling Layer
6. Flatten Layer
7. Dense Layer (128 neurons)
8. Dropout Layer
9. Output Layer (10 neurons with Softmax)

## 6. Project Workflow

1. Import required libraries.
2. Load the MNIST dataset.
3. Explore and visualize sample images.
4. Normalize and preprocess images.
5. Build the CNN model.
6. Compile the model.
7. Train the model.
8. Evaluate model performance.
9. Visualize accuracy and loss.
10. Predict handwritten digits.
11. Generate a confusion matrix.
12. Save the trained model.

## 7. Model Evaluation

The model is evaluated using:

- Accuracy
- Loss
- Precision
- Recall
- F1-Score
- Confusion Matrix

**Test Accuracy:** Add your actual Google Colab result here.

## 8. Project Structure

```text
CodeAlpha_HandwrittenCharacterRecognition/
│
├── Handwritten_Character_Recognition.ipynb
├── README.md
├── Report
└── screenshots/
    ├── sample_mnist_images.png
    ├── cnn_model_summary.png
    ├── model_training.png
    ├── model_evaluation.png
    ├── training_accuracy.png
    ├── training_loss.png
    ├── digit_predictions.png
    └── confusion_matrix.png

## 9. How to Run the Project

1. Download or clone this repository.
2. Open the notebook in Google Colab.
3. Run all cells step by step.
4. The MNIST dataset will be loaded automatically.
5. Train and evaluate the CNN model.
6. View the handwritten digit predictions.

## 10. Conclusion

This project demonstrates how Deep Learning and CNN can be used for handwritten digit recognition. The model learns patterns from handwritten images and predicts digits from 0 to 9.

The project provides practical experience in image preprocessing, CNN architecture, model training and evaluation.

## Author

**Kajal Yadav**

CodeAlpha Machine Learning Internship  
Task 3 – Handwritten Character Recognition

---

**Colab link:**
https://colab.research.google.com/drive/1DuMvHOFk9iEYMo5WR5UtgXBmTSXYRZ-W

