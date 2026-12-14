# Lab 03 - Beyond the Perceptron

**Student Name:** Amrish Seenu R  
**Roll Number:** CB.SC.P2CSE26002  
**Course:** 26CS738-Deep Learning

## About the Experiment

The main purpose of this lab is to understand how a classical Perceptron learns from data, updates its weights and bias, and creates a decision boundary for classification. The experiment also focuses on understanding the limitations of a single-layer Perceptron and comparing its implementation across different frameworks.

## Implementation

A synthetic dataset containing two input features and two output classes was generated for binary classification. The Perceptron was implemented using Scikit-learn, TensorFlow/Keras and PyTorch. Custom training loops based on the classical Perceptron update rule were used for TensorFlow and PyTorch.

Different experiments were carried out by changing the learning rate, initial weights, number of epochs, sample order and feature scaling. Decision boundaries were plotted, and model performance was evaluated using accuracy, precision, recall and F1-score.

The XOR problem was investigated to understand the limitations of linear classification. Additional experiments were carried out using overlapping data, small-margin datasets, imbalanced classes and multiclass classification.

## Key Observations

- The Perceptron performed well on clearly linearly separable data.
- Different weights and biases can produce similar classification results.
- Changing the learning rate, initial weights and sample order can affect the learning process.
- A single Perceptron could not correctly classify all XOR observations, even after increasing the number of epochs.
- Adding an interaction feature made the XOR dataset linearly separable.
- Feature standardisation helped improve convergence when the input features had different numerical scales.
- Accuracy alone was not sufficient to evaluate performance on imbalanced datasets.
- Repeating experiments with the same settings helped obtain reproducible results.

## Conclusion

This lab helped me understand how a Perceptron learns by adjusting its weights and bias based on classification errors. The decision-boundary experiments showed how different factors influence model training and convergence.

The XOR experiment helped me understand why a single-layer Perceptron cannot solve every classification problem. Overall, this experiment provided a better understanding of linear classification, model limitations and the need for multilayer neural networks.

## AI Assistance

ChatGPT was used to assist with Python code generation, debugging, experimental setup, understanding mathematical concepts and refining the written explanations.

## Running the Notebook

Open `Lab_03.ipynb` using Jupyter Notebook or Google Colab and execute all the cells in order.

The libraries and frameworks used in this experiment are:

- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow/Keras
- PyTorch
