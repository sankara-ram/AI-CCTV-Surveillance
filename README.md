# 🚨 AI CCTV Surveillance System (YOLOv8 + Telegram Alerts)

An AI-powered real-time CCTV surveillance system that detects humans using YOLOv8 and sends instant Telegram alerts with image snapshots.

## 🔥 Project Overview
This project uses computer vision and deep learning to monitor live camera feed. When a person is detected, the system detects the person in real-time using YOLOv8, draws a bounding box, saves screenshots, sends Telegram alerts (message + photo), and records video for evidence.

## ✨ Features
- 🎥 Real-time webcam surveillance  
- 🧠 YOLOv8 person detection (`yolov8n.pt`)  
- 🟩 Bounding box detection  
- 📸 Automatic screenshot saving  
- 🎬 Video recording system  
- 📲 Telegram alert (message + image)  
- ⏱️ Alert cooldown to avoid spam  

## 🛠️ Tech Stack
- Python  
- OpenCV  
- Ultralytics YOLOv8  
- Telegram Bot API  
- Requests  

## 📁 Project Structure
AI_CCTV_Surveillance/  
│── main.py  
│── requirements.txt  
│── screenshots/  
│── recordings/  
│── logs/  
│── yolov8n.pt  

## ⚙️ Installation

git clone https://github.com/your-username/AI-CCTV-Surveillance.git  
cd AI-CCTV-Surveillance  
pip install -r requirements.txt  

## ▶️ Run Project
python main.py  

Press Q to exit.

## 🤖 Telegram Setup
Create bot using @BotFather  
Get BOT TOKEN and CHAT ID  

Add in main.py:
BOT_TOKEN = "YOUR_BOT_TOKEN"  
CHAT_ID = "YOUR_CHAT_ID"  

## 📷 Output
- Person detected in real-time  
- Screenshot saved in screenshots folder  
- Video saved in recordings folder  
- Telegram alert sent instantly  

## ⚠️ Important Notes
- Never upload real BOT TOKEN to GitHub  
- First run may download YOLO model automatically  
- Ensure webcam is enabled  

## 🚀 Future Improvements
- Face recognition system  
- Fire & smoke detection  
- Web dashboard  
- Multi-camera support  

## 👨‍💻 Author
AI CCTV Surveillance Project for internship / academic submission.

⭐ If you like this project, give a star!
