# CIFAR-10 Image Classification Using CNN
# Project Overview :-
This project implements a Convolutional Neural Network (CNN) using PyTorch to classify images from the CIFAR-10 dataset.

The project compares the performance of two optimizers:
Adam Optimizer
SGD Optimizer

The model includes:
Data augmentation
Batch Normalization
Dropout Regularization
Learning Rate Scheduler
Training and Testing visualization
                 ____________________________

# Dataset :-
The project uses the CIFAR-10 dataset provided by Torchvision.

CIFAR-10 Classes
| Label | Class      |
| ----- | ---------- |
| 0     | Airplane   |
| 1     | Automobile |
| 2     | Bird       |
| 3     | Cat        |
| 4     | Deer       |
| 5     | Dog        |
| 6     | Frog       |
| 7     | Horse      |
| 8     | Ship       |
| 9     | Truck      |

Dataset Information
60,000 RGB images
10 classes
Image size: 32×32
50,000 training images
10,000 testing images
                 ____________________________

# CNN Architecture :-
The model consists of:
Convolutional Layers
Batch Normalization
ReLU Activation
Max Pooling
Dropout
Fully Connected Layers
                 ____________________________

# Results :-
Experimental Results
Adam Optimizer Results
| Metric              | Value  |
| ------------------- | ------ |
| Final Test Accuracy | 85.57% |
| Final Test Loss     | 0.4229 |

SGD Optimizer Results
| Metric              | Value  |
| ------------------- | ------ |
| Final Test Accuracy | 84.00% |
| Final Test Loss     | 0.4579 |

Final Comparison
| Model          | Accuracy | Loss   |
| -------------- | -------- | ------ |
| Model A (Adam) | 85.57%   | 0.4229 |
| Model B (SGD)  | 84.00%   | 0.4579 |
                 ____________________________

# Visualization :-
The project visualizes:
Training vs Testing Accuracy
Training vs Testing Loss

for both:
Adam Optimizer
SGD Optimizer

These graphs help analyze:
Model convergence
Overfitting
Optimizer performance
                 ____________________________

# Instructions for running the project :-
Install Required Libraries
pip install torch torchvision matplotlib numpy pandas

Run the Script
python main.py
                 ____________________________

# Conclusion :-
This project demonstrates the effectiveness of CNNs for image classification tasks on CIFAR-10.

The comparison between Adam and SGD shows that:
Adam achieved slightly better accuracy
SGD also provided competitive performance
Data augmentation and regularization significantly improved generalization