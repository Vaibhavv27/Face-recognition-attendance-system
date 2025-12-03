# Face-recognition-attendance-system
A simple Python-based Face Recognition Attendance System using OpenCV and Tkinter. Users register with ID and name, capture face images, train an LBPH model, and mark attendance automatically through real-time face recognition. Data is saved locally in CSV files. Ideal for basic learning and small offline setups.
# Face Recognition Based Attendance System

A simple offline attendance system using face recognition (OpenCV + Tkinter).  
Register users with ID & name, capture face images, train an LBPH recognizer and mark attendance with timestamps. Attendance is saved as CSV files.

## Features
- Register new users by capturing webcam face images
- Train an LBPH face recognizer and save the model
- Real-time face detection and recognition using Haar cascades
- Attendance logs saved per-day as `Attendance/Attendance_DD-MM-YYYY.csv`
- Simple Tkinter GUI with clock, registration status and attendance view
- Data stored in folders: `TrainingImage/`, `TrainingImageLabel/`, `StudentDetails/`, `Attendance/`

## Requirements
- Python 3.8+
- Packages:
  - `opencv-contrib-python`
  - `numpy`
  - `pillow`
  - `pandas`
  - `tk` (usually included with Python on Windows; on Linux install `python3-tk`)

Install dependencies:
```bash
pip install opencv-contrib-python numpy pillow pandas
# On Linux, also:
# sudo apt-get install python3-tk
