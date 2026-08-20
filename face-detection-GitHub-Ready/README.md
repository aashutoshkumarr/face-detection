# Face Detection with OpenCV

Real-time face detection using Python, OpenCV, a Haar Cascade classifier, and a webcam.

## Features
- Detects faces from a live webcam feed
- Draws bounding boxes around detected faces
- Includes the original Jupyter notebook and the reusable Python script

## Tech Stack
Python • OpenCV • Haar Cascade • Webcam

## Setup
```bash
python -m venv .venv
# Windows
.venv\\Scripts\\activate
# macOS/Linux
source .venv/bin/activate
pip install -r requirements.txt
python face_detection.py
```
Press **Q** to exit.

## Project Structure
```text
face-detection/
├── face_detection.py
├── FaceDetection.ipynb
├── haarcascade_frontalface_default.xml
├── requirements.txt
├── .gitignore
└── README.md
```
