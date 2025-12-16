# Real-Time Face Detection using OpenCV

This project implements real-time face detection using a webcam and OpenCV’s Haar Cascade classifier.

## Features
- Real-time face detection using webcam
- Haar Cascade based face detection
- Bounding boxes drawn around detected faces
- Exit safely using `ESC` key

## Technologies Used
- Python
- OpenCV
- Haar Cascade Classifier

## How It Works
1. Captures live video from the system webcam
2. Converts each frame to grayscale
3. Detects faces using a pre-trained Haar Cascade model
4. Draws bounding boxes around detected faces in real time

## Installation
```bash
pip install -r requirements.txt
