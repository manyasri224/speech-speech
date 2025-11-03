AI-Powered Real-Time Speech Translation System

🎯 Project Overview
This project implements a real-time speech-to-speech translation system that converts live commentary or spoken content from English/Hindi into 12+ languages. The system uses Azure Speech Services and OpenAI technologies for accurate, real-time translation.

✨ Features
Live Audio Translation: Record from microphone and translate in real-time

Audio File Translation: Upload audio files and get translated audio + text

Video Translation: Upload videos, extract audio, translate, and replace with translated audio

12+ Language Support: English, Hindi, Spanish, French, German, Italian, Portuguese, Japanese, Korean, Chinese, Arabic, Russian, Bengali, Tamil

Text Output: Get translated text along with audio for all translations

OTT Platform Ready: Designed for integration into streaming platforms

📁 Project Structure
text
speech-translation-project/
├── backend/
│   ├── main.py                 # FastAPI backend server
│   ├── requirements.txt        # Python dependencies
│   └── .env                    # Environment variables (create this)
├── frontend/
│   ├── index.html             # Main web interface
│   ├── app.js                 # Frontend JavaScript logic
│   └── styles.css             # Styling
├── README.md                  # This file
└── .gitignore                 # Git ignore file
🚀 Installation & Setup
Prerequisites
Python 3.8+ installed

FFmpeg installed (required for video processing)

Azure Speech Service account and API keys

Modern web browser with microphone access
