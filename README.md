Acne Detection Using Deep Learning

This repository contains a complete implementation of a Convolutional Neural Network (CNN) for classifying skin images into two categories: Acne and Non-Acne. The model is built from scratch using TensorFlow/Keras and is designed to run in a Google Colab environment, allowing users to upload custom datasets, train the model, visualize performance, and classify new images.

This project has been developed by Akshat Agrawal, Madhav Institute of Technology and Science (MITS), Gwalior.

1. Project Overview

Acne detection is a significant computer vision application in dermatology, helping automate skin diagnosis tasks. This project demonstrates a binary image classification system using deep learning. A CNN model is trained on uploaded acne and non-acne images, and later used to classify newly uploaded images.

The workflow includes dataset upload, preprocessing, model creation, training, graphical visualization, and prediction.

2. Features

Upload acne and non-acne images directly using Google Colab.

Preprocess raw images by converting them to RGB, resizing to 224×224, and preparing NumPy arrays.

Train a custom CNN built entirely from scratch.

Predict whether new uploaded images contain acne or not.

Generate a workflow diagram using Graphviz.

Generate the CNN architecture diagram using plot_model.

Visualize training accuracy and loss using Matplotlib.

Supports complete execution inside a single .ipynb notebook.

3. Technical Workflow
3.1 Image Upload

Users upload two sets of images:

Acne images

Non-Acne images

Google Colab’s files.upload() is used for simplicity.

3.2 Image Preprocessing

Each image is:

Loaded with PIL

Converted to RGB

Resized to 224×224

Converted into a NumPy array

Expanded with a batch dimension

The preprocessing ensures uniform input to the CNN model.

3.3 Label Preparation

Two labels are used:

1 for Acne

0 for Non-Acne

Images and labels are combined for training.

3.4 CNN Model Architecture

The CNN is built using the following layers:

Conv2D (32 filters, ReLU activation)

MaxPooling2D

Conv2D (64 filters, ReLU activation)

MaxPooling2D

Flatten

Dense (128 units, ReLU)

Dense (1 unit, Sigmoid for binary classification)

Loss function: Binary Crossentropy
Optimizer: Adam
Metric: Accuracy

3.5 Model Training

The model is trained for 5 epochs with batch size of 32.
Training metrics — accuracy and loss — are logged and later visualized.

3.6 Classifying New Images

Users upload new images to classify.
Each is preprocessed in the same manner, passed into the trained model, and the output is interpreted as:

Acne

Non-Acne

3.7 Visualization

The project includes:

Training accuracy graph

Training loss graph

Graphviz workflow diagram

CNN model structure (PNG diagram)

These visual representations help in understanding the pipeline and model architecture.

4. Requirements

This project uses:

Python

TensorFlow / Keras

NumPy

Pillow

Matplotlib

Graphviz

Google Colab environment for file uploads

All installation commands are included in the notebook.

5. How to Use

Clone the repository or open the .ipynb file directly in Google Colab.

Run the notebook cell-by-cell.

Upload acne and non-acne image sets as prompted.

Train the CNN model.

Upload new images for prediction.

View classification results printed in the output.

Review generated diagrams in the runtime environment.

6. Purpose and Application

This project demonstrates the complete workflow of a binary image classifier created without external datasets or pre-trained models. It is useful for academic learning, prototyping, and understanding convolutional neural networks. The project also serves as a strong portfolio example for deep learning and computer vision.
