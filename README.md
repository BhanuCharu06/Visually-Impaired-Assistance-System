# Visually Impaired Assistance System

## Overview
The Visually Impaired Assistance System is an assistive technology project designed to help visually impaired individuals better understand and navigate their surroundings using computer vision and audio-based feedback.

The system explores the use of deep learning and image processing techniques to identify objects, interpret traffic light signals, and provide information about the surrounding environment through voice instructions.

This repository documents my individual contributions to the larger team project, focusing on two modules: **Traffic Light Recognition** and **Object Detection and Depth Estimation**.

## Modules

### 1. Traffic Light Recognition
A CNN-based image classification module that identifies traffic light signals as:
- Red
- Yellow
- Green

The predicted signal is used to generate corresponding voice instructions.

**Technologies:** Python, TensorFlow/Keras, NumPy, OpenCV.

[View Traffic Light Recognition](./Traffic-Light-Recognition/README.md)

### 2. Object Detection and Depth Estimation
A computer vision module combining YOLOv5 and MiDaS to detect objects and estimate their relative depth in the surrounding environment.

The detected objects and depth information are used to generate scene descriptions, which can be converted into audio feedback.

**Technologies:** Python, YOLOv5, MiDaS, PyTorch, OpenCV, gTTS.

[View Object Detection and Depth Estimation](./Object-Detection-and-Depth-Estimation/README.md)

## Project Structure
```text
Visually-Impaired-Assistance-System/
│
├── README.md
│
├── Traffic-Light-Recognition/
│   ├── Traffic.ipynb
│   └── README.md
│
├── Object-Detection-and-Depth-Estimation/
│   ├── Depth_Estimation.ipynb
│   └── README.md
│
├── results/
│   ├── traffic-recognition/
│   └── depth-estimation/

```

## Running the Notebooks
Both modules are provided as Google Colab notebooks.

1. Open the required notebook in Google Colab.
2. Mount Google Drive where prompted.
3. Configure the dataset and resource paths as required.
4. Install or load the required dependencies.
5. Execute the notebook cells in sequence.

**Note:** The notebooks currently use Google Drive paths for accessing datasets and other resources. These paths may need to be updated to match your own environment. Datasets and large model files are not included in this repository.

## Technologies
- Python
- Convolutional Neural Networks (CNN)
- TensorFlow / Keras
- YOLOv5
- MiDaS
- PyTorch
- OpenCV
- NumPy
- Google Colab

## Project Scope
This repository focuses on my contributions to the larger academic project. Other modules developed by team members are not included here.# Visually-Impaired-Assistance-System
Computer vision modules for assistive navigation and environmental awareness for visually impaired individuals.
