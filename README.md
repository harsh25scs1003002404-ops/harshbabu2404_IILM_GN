# 😊 Real-Time Emotion Detection

A real-time facial emotion detection application using OpenCV and DeepFace. It captures live video from your webcam, detects faces, and displays the dominant emotion along with its confidence percentage.

---

## 🎯 Features

- Live webcam feed with real-time face detection
- Emotion analysis using the DeepFace library
- Displays dominant emotion and confidence percentage on screen
- Supports multiple faces simultaneously

---

## 🖥️ Demo

Each detected face is highlighted with a bounding box, and the dominant emotion (e.g., `happy: 97.3254%`) is shown above it in real time.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| OpenCV (`cv2`) | Video capture & face detection |
| DeepFace | Emotion analysis via deep learning |

---

## 📦 Installation

**1. Clone the repository**
```bash
git clone https://github.com/your-username/emotion-detection.git
cd emotion-detection
```

**2. Create a virtual environment (recommended)**
```bash
python -m venv venv
source venv/bin/activate       # On Windows: venv\Scripts\activate
```

**3. Install dependencies**
```bash
pip install opencv-python deepface tf-keras
```

---

## ▶️ Usage

```bash
python emotionn.py
```

- A window titled **"Real-time Emotion Detection"** will open showing your webcam feed.
- Detected faces will be outlined in red with the dominant emotion labeled above.
- Press **`Q`** to quit the application.

---

## 📁 Project Structure

```
emotion-detection/
│
├── emotionn.py       # Main application script
└── README.md         # Project documentation
```

---

## 🧠 How It Works

1. **Face Detection** — OpenCV's Haar Cascade classifier scans each frame for faces.
2. **Preprocessing** — Detected face regions are extracted and converted to RGB.
3. **Emotion Analysis** — DeepFace analyzes the face region and returns emotion probabilities.
4. **Overlay** — The dominant emotion and its confidence score are drawn onto the video frame.

---

## 📋 Requirements

- Python 3.7+
- Webcam / Camera device
- Internet connection (first run — DeepFace downloads model weights automatically)

---

## ⚠️ Notes

- The first run may take a moment as DeepFace downloads pre-trained model weights.
- `enforce_detection=False` is set to prevent crashes when a face is partially visible.
- Performance depends on your hardware; a GPU will significantly speed up inference.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
