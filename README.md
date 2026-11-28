# MHBAS

**Multimodal Human Behaviour Analysis System**

Real-time stress, attention and emotion analysis using a webcam and microphone. No wearables, no cloud.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![PyQt6](https://img.shields.io/badge/PyQt6-41CD52?logo=qt&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?logo=windows11&logoColor=white)

<p align="center">
  <img src="screenshots/04-live-dashboard.jpg" alt="MHBAS live dashboard" width="100%" />
</p>

## About the Project

MHBAS is a Windows desktop application that performs continuous, real-time behavioural analysis using a standard webcam and microphone. Everything runs locally on your machine.

It combines computer vision and speech processing to estimate three live scores:

| Score | Range | Description |
|---|---|---|
| Stress Score | 0–100 | Overall stress level, smoothed over time |
| Attention Score | 0–100 | How focused the person is on the screen |
| Distraction Heat | 0–100% | How strongly the person is currently distracted |

It was developed as a college mini-project exploring AI-based behavioural monitoring.

## Features

**Real-time multimodal analysis**
- Face emotion recognition
- Vocal emotion recognition using Wav2Vec2
- Eye gaze direction detection
- Head pose estimation
- Blink and eye-closure monitoring

**Stress and attention scoring**
- Multimodal fusion of visual and audio signals
- Smooth stress tracking using an exponential moving average
- Distraction detection
- High-stress alert system with a live behavioural event log

**Calibration**

A two-phase personalised calibration runs before each session:
1. Silence phase: captures the environment and neutral pose
2. Speech phase: captures the vocal baseline

**Session reports**
- Post-session metrics and an overview of each session
- Exportable reports with results and recommendations

## Screenshots

> Faces are blurred for privacy.

**Live dashboard**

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

**Calibration**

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

**Session metrics and overview**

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

## How It Works

1. The video worker detects the face and extracts emotion, gaze, head pose and blink signals from each frame.
2. The audio worker analyses the microphone stream and predicts vocal emotion with Wav2Vec2.
3. Both streams are fused into the stress, attention and distraction scores, smoothed with an exponential moving average.
4. Results appear on the live dashboard with alerts, and are summarised after the session.

## Technologies Used

| Area | Tools |
|---|---|
| Computer vision | OpenCV, RetinaFace, DeepFace, TensorFlow, NumPy |
| Audio processing | Wav2Vec2, Transformers, PyTorch, SoundDevice, Librosa |
| Interface | PyQt6, Matplotlib |

## Project Structure

```text
mhbas/
├── appmain.py        # Application entry point
├── app.py            # Main application logic
├── video_worker.py   # Webcam processing: face, gaze, head pose, blink
├── audio_worker.py   # Microphone processing: vocal emotion
├── widgets.py        # Custom UI widgets
├── visuals.py        # Charts and visual components
├── pages.py          # Dashboard, metrics, session and reports pages
├── installfonts.py   # Installs the fonts used by the interface
└── requirements.txt  # Python dependencies
```

## Requirements

- Windows 10 / 11
- Python 3.10+
- Webcam and microphone
- NVIDIA GPU recommended (CUDA)

## Installation

```bash
git clone https://github.com/Multimodal-Behaviour-Analysis-System/Multimodal-Human-Behaviour-Analysis-System.git

cd Multimodal-Human-Behaviour-Analysis-System

python -m venv venv
venv\Scripts\activate

pip install -r requirements.txt

python installfonts.py

python appmain.py
```

## Usage

1. Launch the application
2. Start calibration and follow the two phases (stay still and silent, then speak naturally)
3. Record a session
4. View stress and attention metrics
5. Export reports

## Limitations

- Windows-only application
- Requires proper lighting for accurate detection
- Blink detection is an approximation
- Session data is temporary unless exported
- Built for education and research. It is not a medical or clinical diagnostic tool, and its scores should not be used to diagnose anything.

## License

This project is for educational and research purposes. See the [LICENSE](LICENSE) file for details.
