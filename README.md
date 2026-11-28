# MHBAS

## Multimodal Human Behaviour Analysis System.

Real-time stress · attention · emotion analysis using webcam +
microphone --- no wearables, no cloud.

**Tech Stack:** Python 3.10+ · PyQt6 · PyTorch · TensorFlow · OpenCV ·
DeepFace · RetinaFace · Wav2Vec2

## About the Project

MHBAS (Multimodal Human Behaviour Analysis System) is a Windows desktop
application that performs continuous real-time behavioural analysis using a standard webcam and microphone.

The system combines computer vision and speech processing to estimate: -
Stress Score (0--100) - Attention Score (0--100) - Distraction Heat

It was developed as a college mini-project exploring AI-based
behavioural monitoring.

## Features

### Real-time Multimodal Analysis

-   Face emotion recognition
-   Vocal emotion recognition using Wav2Vec2
-   Eye gaze direction detection
-   Head pose estimation
-   Blink and eye-closure monitoring

### Stress & Attention Scoring

-   Multimodal fusion of visual and audio signals
-   Smooth stress tracking using exponential moving average
-   Distraction detection
-   High-stress alert system

### Calibration

Two-phase personalised calibration: 1. Silence phase --- captures
environment and neutral pose 2. Speech phase --- captures vocal baseline

## 📸 Screenshots

> Faces are blurred for privacy.

### Live Analysis Dashboard
Real-time facial emotion, audio emotion, eye gaze, head pose, blink rate, attention, stress and distraction, with a live behavioural event log.

<p align="center">
  <img src="screenshots/04-live-dashboard.jpg" alt="MHBAS live dashboard" width="100%" />
</p>

<table>
  <tr>
    <td><img src="screenshots/05-live-dashboard-neutral.jpg" alt="Live dashboard, neutral state" /></td>
    <td><img src="screenshots/06-live-dashboard-alerts.jpg" alt="Live dashboard with alerts" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Neutral state</sub></td>
    <td align="center"><sub>Behavioural alerts</sub></td>
  </tr>
</table>

### Guided Calibration
Before each session the system calibrates in two phases: staying still and silent, then speaking naturally.

<table>
  <tr>
    <td><img src="screenshots/01-system-ready.jpg" alt="System ready" /></td>
    <td><img src="screenshots/02-calibration-stay-still.jpg" alt="Calibration: stay still" /></td>
    <td><img src="screenshots/03-calibration-speak-naturally.jpg" alt="Calibration: speak naturally" /></td>
  </tr>
  <tr>
    <td align="center"><sub>System ready</sub></td>
    <td align="center"><sub>Phase 1: stay still</sub></td>
    <td align="center"><sub>Phase 2: speak naturally</sub></td>
  </tr>
</table>

### Session Metrics and Overview
Post-session analytics: stress timeline, stress distribution, average attention, blink rate, alerts and a final assessment.

<table>
  <tr>
    <td><img src="screenshots/08-session-metrics.jpg" alt="Session metrics" /></td>
    <td><img src="screenshots/09-session-overview.jpg" alt="Session overview" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Session metrics</sub></td>
    <td align="center"><sub>Session overview</sub></td>
  </tr>
</table>

## Technologies Used

### Computer Vision

-   OpenCV
-   RetinaFace
-   DeepFace
-   TensorFlow
-   NumPy

### Audio Processing

-   Wav2Vec2
-   Transformers
-   PyTorch
-   SoundDevice
-   Librosa

### Interface

-   PyQt6
-   Matplotlib

## Project Structure

    mhbas/
    ├── appmain.py
    ├── app.py
    ├── video_worker.py
    ├── audio_worker.py
    ├── widgets.py
    ├── visuals.py
    ├── pages.py
    ├── installfonts.py
    └── requirements.txt

## Requirements

-   Windows 10/11
-   Python 3.10+
-   Webcam and microphone
-   NVIDIA GPU recommended (CUDA)

## Installation

``` bash
git clone https://github.com/Multimodal-Behaviour-Analysis-System/Multimodal-Human-Behaviour-Analysis-System.git

cd Multimodal-Human-Behaviour-Analysis-System

python -m venv venv
venv\Scripts\activate

pip install -r requirements.txt

python installfonts.py

python appmain.py
```

## Usage

1.  Launch the application
2.  Start calibration
3.  Record a session
4.  View stress and attention metrics
5.  Export reports

## Limitations

-   Windows-only application
-   Requires proper lighting for accurate detection
-   Blink detection is an approximation
-   Session data is temporary unless exported

## License

This project is for educational and research purposes.
