# 🤟 Sign Language → Text & Speech

> An AI-powered Indian Sign Language recognition system that converts sign language gestures into **text and speech** using computer vision and a Transformer-based deep learning model.

## 🌟 Overview

Communication barriers can make everyday interaction difficult for people who use sign language.

This project explores an AI-based approach to bridge that gap by recognizing **Indian Sign Language (ISL) gestures** through a camera and converting recognized signs into readable text and spoken words.

The application combines **MediaPipe landmark detection**, **Transformer-based sequence classification**, and a **Flask backend** to provide an interactive sign-language translation experience.

---

## ✨ Features

### 🎥 Live Sign Recognition

Use your webcam to perform signs and receive predictions through the live translation interface.

### 🖐️ Body & Hand Landmark Detection

The application processes pose and hand landmarks extracted from the video stream using MediaPipe.

### 🤖 Transformer-Based Recognition

The extracted landmark sequences are processed by a Transformer-based deep learning model trained for the INCLUDE sign-language dataset.

### 📝 Sign → Text

Recognized signs are displayed as translated text and can be combined into a running transcript.

### 🔊 Text → Speech

Recognized words can be spoken using browser-based speech synthesis.

You can either:

* 🔊 Speak the current translation manually
* ⚡ Enable **Auto-Speak** to automatically speak recognized words

### 📊 Confidence & Latency

The interface displays prediction confidence and inference latency to provide feedback about the recognition process.

### 💾 Translation History

Translation sessions can be saved locally and reviewed later through the communication-history interface.

### 📄 PDF Export

Saved translation records can be exported as PDF documents.

### 🌙 Light & Dark Mode

The interface supports both light and dark themes.

### 🎬 Video Prediction

The Flask backend also provides an endpoint for processing uploaded sign-language videos.

---

## 🧠 How It Works

```text
             Camera / Video
                   │
                   ▼
        ┌─────────────────────┐
        │ MediaPipe Holistic  │
        │ Landmark Detection  │
        └──────────┬──────────┘
                   │
                   ▼
        Pose + Hand Landmarks
                   │
                   ▼
        Landmark Preprocessing
                   │
                   ▼
       ┌──────────────────────┐
       │ Transformer Model    │
       │ Sequence Recognition │
       └──────────┬───────────┘
                  │
                  ▼
          Sign Prediction
                  │
          ┌───────┴────────┐
          ▼                ▼
       Text Output     Speech Output
```

For live recognition, landmark sequences are collected from the webcam and sent to the Flask backend for inference. The backend processes the sequence and returns the predicted sign together with a confidence value.

---

## 🛠️ Tech Stack

### Programming

* Python
* JavaScript
* HTML
* CSS

### AI / Machine Learning

* PyTorch
* Transformers
* timm
* scikit-learn
* XGBoost
* NumPy
* Pandas

### Computer Vision

* MediaPipe
* OpenCV

### Backend

* Flask

### Frontend

* HTML
* JavaScript
* Tailwind CSS
* Material Symbols

---

## 🏗️ Architecture

```text
Frontend
│
├── Webcam input
├── MediaPipe Holistic
├── Landmark extraction
├── Translation interface
├── Speech synthesis
└── Session history
        │
        ▼
Flask API
│
├── /predict_live
└── /predict
        │
        ▼
Landmark preprocessing
        │
        ▼
Transformer model
        │
        ▼
Prediction + confidence
```

---

## 📦 Installation

### 1. Clone the repository

```bash
git clone https://github.com/Shubham-0402/sign-language-to-text-and-speech.git
cd sign-language-to-text-and-speech
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

For the CPU version of PyTorch, the project uses the PyTorch CPU package index specified in `requirements.txt`.

### 4. Run the application

```bash
python app.py
```

The Flask application will start locally.

Open the displayed local address in your browser.

---

## 📁 Project Structure

```text
sign-language-to-text-and-speech/
│
├── app.py
├── configs.py
├── models.py
├── utils.py
├── requirements.txt
│
├── templates/
│   └── index.html
│
├── static/
│   └── ...
│
├── dataset/
│   └── ...
│
└── README.md
```

> The exact structure may vary depending on the current version of the project.

---

## 🎯 Model

The application uses a Transformer-based model for sequence classification.

The current backend initializes the model with:

```text
50 classes
```

and loads the corresponding pretrained model weights for the INCLUDE-50 setup.

The application extracts:

* Pose landmarks
* Left-hand landmarks
* Right-hand landmarks

These landmarks are converted into numerical feature sequences, padded/truncated to a fixed sequence length, and passed to the Transformer model.

---

## 🔬 Recognition Pipeline

For live recognition:

```text
Webcam
   ↓
MediaPipe Holistic
   ↓
Pose + Hand Landmarks
   ↓
Landmark Buffer
   ↓
Preprocessing
   ↓
Transformer
   ↓
Softmax
   ↓
Prediction + Confidence
   ↓
Text
   ↓
Speech
```

The application also uses a confidence threshold before accepting a live prediction, helping prevent low-confidence predictions from being added to the transcript.

---

## 📊 Current Capabilities

| Capability                | Status |
| ------------------------- | ------ |
| Live webcam input         | ✅      |
| Hand landmark detection   | ✅      |
| Pose landmark detection   | ✅      |
| Transformer inference     | ✅      |
| Sign prediction           | ✅      |
| Text output               | ✅      |
| Speech output             | ✅      |
| Auto-speak                | ✅      |
| Confidence display        | ✅      |
| Latency display           | ✅      |
| Session history           | ✅      |
| PDF export                | ✅      |
| Dark mode                 | ✅      |
| Uploaded video prediction | ✅      |

---

## 🚀 Future Improvements

Some areas that can be explored in future versions:

* 🔤 Larger vocabulary
* 🧠 Improved continuous-sign recognition
* 🗣️ More natural sentence generation
* 🌐 Multi-language speech output
* 📱 Mobile-friendly deployment
* ⚡ Faster inference
* 📈 Better model evaluation and benchmarking
* 🎯 Improved recognition for similar gestures
* ☁️ Production deployment
* 🔐 User accounts and persistent cloud history

---

## ⚠️ Important Note

This project is an educational and experimental AI application for exploring Indian Sign Language recognition.

Recognition performance can vary depending on lighting, camera quality, signing speed, camera angle, and the similarity between gestures.

---

## 👨‍💻 Author

**Shubham Verma**

B.Tech CSE (AI & ML) Student
AI/ML Enthusiast • Full-Stack Learner • Software Developer in Progress

GitHub: [@Shubham-0402](https://github.com/Shubham-0402)

---

## ⭐ If you find this project interesting

Feel free to explore the repository, experiment with the implementation, and use it as a starting point for further research and development in **AI, computer vision, and sign-language recognition**.

**Learn → Build → Test → Improve 🚀**

YOU Can try this... 😉
