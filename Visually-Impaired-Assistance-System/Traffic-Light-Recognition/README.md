# Traffic Light Recognition Using CNN

## Overview
This module focuses on recognizing traffic light signals to support visually impaired individuals in understanding road conditions.

A Convolutional Neural Network (CNN) is used to classify traffic light images into three categories:
- **Red** - Stop
- **Yellow** - Caution
- **Green** - Go

The module is part of a larger Visually Impaired Assistance System developed as an academic project. This repository contains my contribution to the project.

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- OpenCV
- Google Colab

## Workflow
1. Load the traffic light image dataset.
2. Preprocess images and prepare training and validation data.
3. Build a CNN model for image classification.
4. Train the model using the prepared dataset.
5. Evaluate model performance on validation data.
6. Use the trained model to predict traffic light signals.
7. Generate corresponding voice instructions based on the predicted signal.

## Project Files
- `Traffic.ipynb` - Google Colab notebook containing the implementation, including data preprocessing, CNN model development, training, evaluation, and prediction.

## Running the Notebook
1. Open `Traffic.ipynb` in Google Colab.
2. Mount Google Drive when prompted.
3. Ensure the dataset is available at the Google Drive path configured in the notebook.
4. Run the notebook cells in sequence.

**Note:** The notebook currently uses Google Drive paths for accessing the dataset. To run it in another environment, update the paths to match your own dataset location. The dataset is not included in this repository.

## My Contribution
- Worked on traffic light image preprocessing and classification.
- Implemented and trained a CNN-based traffic light recognition model.
- Evaluated the model and used it to predict traffic light categories.
- Worked on generating voice-based instructions from classification results.