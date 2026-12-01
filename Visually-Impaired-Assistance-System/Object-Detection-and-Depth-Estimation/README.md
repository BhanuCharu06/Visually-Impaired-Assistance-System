# Object Detection and Depth Estimation

## Overview
This module focuses on detecting objects in the surrounding environment and estimating their relative depth to support visually impaired individuals in understanding nearby obstacles.

It combines **YOLOv5** for object detection and **MiDaS** for monocular depth estimation. The system identifies objects in an image or video frame and generates depth information to help understand their relative proximity.

This module is part of a larger Visually Impaired Assistance System developed as an academic project. This repository contains my contribution to the project.

## Technologies Used
- Python
- YOLOv5
- MiDaS
- PyTorch
- OpenCV
- NumPy
- gTTS (Google Text-to-Speech)
- Google Colab

## Workflow
1. Load an image or video frame for processing.
2. Use YOLOv5 to detect objects in the scene.
3. Apply MiDaS to generate a depth map from the input image.
4. Process the detection and depth information to estimate the relative proximity of detected objects.
5. Generate textual descriptions of the detected surroundings.
6. Convert the descriptions into audio using text-to-speech.

## Project Files
- `Depth_Estimation.ipynb` - Google Colab notebook containing the implementation of object detection, depth estimation, processing, and audio output.

## Running the Notebook
1. Open `Depth_Estimation.ipynb` in Google Colab.
2. Mount Google Drive when prompted.
3. Ensure the required files and resources are available at the Google Drive paths configured in the notebook.
4. Run the notebook cells in sequence.
5. Allow the required model dependencies and pretrained weights to load.

**Note:** The notebook currently uses Google Drive paths. To run it in another environment, update these paths according to your own file locations. Model weights and other required resources may need to be downloaded separately.

## My Contribution
- Implemented object detection using YOLOv5.
- Worked on depth estimation using MiDaS.
- Combined object detection and depth information to understand the surrounding environment.
- Worked on generating scene descriptions and corresponding audio output to support accessibility.