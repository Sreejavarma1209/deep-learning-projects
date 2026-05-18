# MLP Activation Function Comparison

## Overview
This project compares the performance of three activation functions in a Multilayer Perceptron (MLP):

- ReLU
- LeakyReLU
- Sigmoid

The models were trained and evaluated on the CIFAR-10 dataset using TensorFlow and Keras.

## Objective
The goal of this experiment is to analyze how different activation functions affect:
- Model training
- Accuracy
- Convergence behavior

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Jupyter Notebook

## Dataset
CIFAR-10 dataset:
- 60,000 color images
- 10 image classes

## Model Architecture
- Flatten Layer
- Dense Layer (200 neurons)
- Dense Layer (150 neurons)
- Output Layer with Softmax

## Activation Functions Tested
1. ReLU
2. LeakyReLU
3. Sigmoid

## Observations
- ReLU provided faster convergence and good accuracy.
- LeakyReLU helped avoid dead neurons and performed similarly or slightly better than ReLU.
- Sigmoid trained slower and achieved lower accuracy due to vanishing gradient issues.

## Results

| Activation Function | Test Accuracy |
|--------------------|---------------|
| ReLU | 52% |
| LeakyReLU | 54% |
| Sigmoid | 41% |

## Performance Analysis

- ReLU achieved strong performance with faster convergence during training.
- LeakyReLU slightly improved accuracy by reducing the dead neuron problem.
- Sigmoid showed lower accuracy and slower learning because of vanishing gradient issues.

Overall, LeakyReLU and ReLU performed significantly better than Sigmoid for the CIFAR-10 image classification task.

