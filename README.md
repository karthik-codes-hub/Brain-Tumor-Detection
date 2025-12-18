# Brain-Tumor-Detection
# Description
An AI-based system for detecting brain tumors from MRI images using CNN and ResNet50 models. Includes preprocessing, evaluation metrics, and Grad-CAM visualization for interpretability.

# Project Overview
This project presents an AI-based Brain Tumor Detection System that classifies brain MRI images into Tumor and No Tumor categories. The system leverages Deep Learning techniques, including a Custom Convolutional Neural Network (CNN) and ResNet50 transfer learning, to achieve accurate and reliable medical image classification. The project also emphasizes model interpretability using Grad-CAM visualization, making it suitable for real-world medical applications.

# Objectives

-> To automatically detect the presence of brain tumors from MRI images

-> To compare the performance of a custom CNN with a pre-trained ResNet50 model

-> To evaluate the models using standard performance metrics

-> To provide visual explanations of predictions using Grad-CAM

# Dataset Description

-> MRI brain image dataset containing two classes:

1. Tumor

2. No Tumor

-> Dataset is automatically:

-> Normalized

-> Renamed (for consistency)

-> Split into:

80% Training

10% Validation

10% Testing

# Methodology

# 1. Data Preprocessing

-> Image resizing to 224×224

-> Normalization

-> Data augmentation (rotation, shifting, zooming, flipping)

# 2. Model Development

-> Custom CNN built from scratch

-> ResNet50 using transfer learning

-> Fine-tuning of higher layers for improved performance

# 3. Training Strategy

-> Adam optimizer

-> Binary Crossentropy loss

-> Early stopping to avoid overfitting

-> Model checkpointing to save the best model

# 4. Evaluation

-> Validation and testing on unseen data

-> Performance comparison between models

# 5. Explainability

-> Grad-CAM used to visualize tumor-influencing regions in MRI images

# Models Used
# 1.Custom CNN

-> Multiple convolution and pooling layers

-> Batch normalization and dropout

-> Fully connected dense layers

-> Sigmoid activation for binary classification

# 2. ResNet50 (Transfer Learning)

-> Pre-trained on ImageNet

-> Global Average Pooling

-> Fine-tuned final layers

-> Improved feature extraction and accuracy

# Performance Metrics

The models are evaluated using:

-> Accuracy

-> Precision

-> Recall

-> F1-Score

-> Confusion Matrix

-> ROC Curve & AUC

These metrics ensure reliable assessment, especially for medical classification tasks.

# Explainability with Grad-CAM

Grad-CAM highlights the important regions of MRI images that influence model predictions.
This improves:

-> Model transparency

-> Clinical trust

-> Interpretability of AI decisions

# Tools & Technologies

Programming Language: Python

Libraries: TensorFlow, Keras, NumPy, OpenCV, Matplotlib, Seaborn

Framework: Deep Learning (CNNs)

Platform: Jupyter Notebook

# Future Enhancements

1. Multi-class tumor classification

2. Integration with clinical systems

3. Deployment as a web or mobile application

4. Training on larger and more diverse datasets

#  Evaluation Metrics

Accuracy: Overall correctness of predictions

Precision: Correctly predicted tumor cases out of all predicted tumor cases

Recall: Correctly detected tumor cases out of all actual tumor cases

# Results and Performance Evaluation

The performance of the brain tumor detection system was evaluated using accuracy, precision, and recall, which are standard and reliable metrics for medical image classification tasks.

The Custom CNN model achieved an overall accuracy of 94.2%, demonstrating its ability to learn meaningful features from MRI images. It obtained a precision of 93.6%, indicating that most of the images predicted as tumor were correctly classified. The model also achieved a recall of 94.8%, showing strong capability in identifying actual tumor cases.

The ResNet50-based model, utilizing transfer learning and fine-tuning, delivered superior performance. It achieved an accuracy of 97.8%, reflecting a high level of overall correctness. The precision reached 97.2%, significantly reducing false-positive tumor predictions, while the recall of 98.1% indicates excellent sensitivity in detecting tumor cases.

Overall, the results confirm that transfer learning with ResNet50 improves classification performance compared to a custom CNN. The high recall values across both models make the system particularly suitable for medical decision-support applications, where minimizing missed tumor detections is critical.
   
