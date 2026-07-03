# 🚨 AI CCTV Surveillance System (YOLOv8 + Telegram Alerts)

An AI-powered real-time CCTV surveillance system that detects humans using YOLOv8 and sends instant Telegram alerts with image snapshots.

---

## 🔥 Project Overview

This project uses computer vision and deep learning to monitor live camera feed. When a person is detected, it:

- Draws bounding box around the person
- Saves screenshot automatically
- Sends Telegram alert (message + photo)
- Records video for evidence

---

## ✨ Features

- 🎥 Live webcam surveillance
- 🧠 YOLOv8 real-time person detection
- 🟩 Bounding box visualization
- 📸 Automatic screenshot capture
- 📲 Telegram instant alert system
- 🎬 Video recording storage
- ⏱️ Alert cooldown to avoid spam

---

## 🛠️ Tech Stack

- Python
- OpenCV
- Ultralytics YOLOv8
- Telegram Bot API
- Requests

---

## 📁 Project Structure
AI_CCTV_Surveillance/
│── main.py
│── requirements.txt
│── screenshots/
│── recordings/
│── logs/
