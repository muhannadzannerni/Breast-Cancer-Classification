# Breast Cancer Classification in Histopathology Images Using Deep Learning

This project compares different deep learning models for breast cancer classification using histopathology image patches. The goal is to classify breast tissue images as IDC-positive or IDC-negative and evaluate which CNN-based approach performs best on unseen data.

## Project Overview

Breast cancer diagnosis often relies on histopathology image analysis. Manual examination can be time-consuming and subjective, so deep learning can help support image-based classification by learning visual patterns from tissue samples.

In this project, four CNN-based models were trained and compared:

* Custom CNN
* Keras Tuner-optimized CNN
* VGG16 Transfer Learning
* EfficientNetB0 Transfer Learning

## Dataset

The dataset used is the Breast Histopathology Images dataset from Kaggle. The original dataset contains 277,524 image patches extracted from digitized breast tissue slides.

For this project, a balanced subset of 3,000 images was selected:

* 1,500 IDC-positive images
* 1,500 IDC-negative images

The dataset was split into training, validation, and testing sets. An additional unseen test set of 1,000 images was used to evaluate model generalization.

## Preprocessing

The preprocessing steps included:

* Image resizing
* Pixel normalization
* One-hot encoding of labels
* Stratified data splitting
* Data augmentation during training

Data augmentation included flipping, rotation, zooming, and brightness adjustment to improve generalization and reduce overfitting.

## Models Used

### Custom CNN

A CNN model built from scratch using convolutional layers, max pooling, dense layers, and a softmax output layer.

### Keras Tuner CNN

A CNN model optimized using Keras Tuner to search for better hyperparameters such as filter size, dropout, dense units, and learning rate.

### VGG16

A transfer learning model using a pretrained VGG16 base with a custom classification head.

### EfficientNetB0

A transfer learning model using EfficientNetB0 with global average pooling, dropout, dense layers, and Grad-CAM visualization for interpretability.

## Results

The Custom CNN achieved the best overall performance on the unseen test set, reaching approximately 70.2% accuracy. It performed better than the transfer learning models in this specific medical imaging task.

The final comparison showed:

| Model           | Result Summary                                        |
| --------------- | ----------------------------------------------------- |
| Custom CNN      | Best overall performance, 70.2% accuracy              |
| Keras Tuner CNN | Strong validation results but weaker test performance |
| VGG16           | Failed to detect malignant cases reliably             |
| EfficientNetB0  | Moderate performance, around 55.9% accuracy           |

The Custom CNN confusion matrix included:

* True Positives: 372
* True Negatives: 330
* False Positives: 170
* False Negatives: 128

## Key Findings

The results suggest that a task-specific Custom CNN can outperform larger pretrained models in specialized medical imaging tasks. Although VGG16 and EfficientNetB0 are powerful general image classification models, they did not generalize as well to histopathology images in this project.

Grad-CAM was also used to help understand which image regions influenced model predictions.

## Technologies Used

* Python
* TensorFlow
* Keras
* Keras Tuner
* NumPy
* Pandas
* Scikit-learn
* OpenCV
* Pillow
* Matplotlib
* Seaborn

## Future Improvements

Future improvements could include:

* Training on a larger dataset
* Testing additional models such as ResNet or DenseNet
* Improving explainability using more XAI methods
* Deploying the model as a web application
* Improving preprocessing for histopathology-specific images

## Author

Muhannad Zannerni
Artificial Intelligence Engineering Graduate
Machine Learning | Deep Learning | Computer Vision | Data Science
