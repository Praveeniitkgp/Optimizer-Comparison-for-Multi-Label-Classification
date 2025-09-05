# Optimizer-Comparison-for-Multi-Label-Classification


PyTorch Multi-Label Classifier for Amazon-670K
This project is an implementation of a multi-label text classifier . The goal is to compare the performance of different optimization algorithms on the large-scale Amazon-670K dataset, which features over 670,000 classes and 135,000 features. The implementation uses 



PyTorch and is optimized to run on a standard machine with 8-16GB of RAM.

Key Features

Custom Data Loader: Implements a custom PyTorch Dataset class to efficiently load and process data from the sparse LibSVM format.



Linear Model: Uses a simple linear model to handle the high-dimensional input and output spaces.


Optimizer Comparison: Systematically evaluates three different optimizers—SGD, SGD with Nesterov Momentum, and Adadelta—across multiple learning rates.




Performance Evaluation: Tracks training loss per epoch and evaluates model performance using multi-label metrics, including precision, recall, and F1-score
