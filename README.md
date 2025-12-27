# Real-Time Emotion Detection (University Project)

This repository contains a simple real-time emotion detection system developed as a **university academic project** using Python and OpenCV.

## Project Description
The program captures live video from a webcam and detects faces using Haar Cascade classifiers. By analyzing facial features such as eyes and smiles, it classifies basic emotions including:

- Happy
- Neutral
- Angry

The detected face is highlighted with a bounding box, and the predicted emotion is displayed above it in real time.

This project is designed for **educational purposes** and demonstrates basic concepts of computer vision and face detection.

## Technologies Used
- Python
- OpenCV
- Haar Cascade Classifiers

## Cascades Used
- `haarcascade_frontalface_default.xml`
- `haarcascade_eye.xml`
- `haarcascade_smile.xml`

## How to Run
1. Make sure Python is installed.
2. Install OpenCV:
   ```bash
   pip install opencv-python