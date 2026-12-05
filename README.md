# Air-Canva-
Air Canvas – Hand Gesture Based Drawing Application
# 🎨 Air Canvas – Hand Gesture Based Drawing Application

Air Canvas is a real-time hand gesture-based drawing application developed using Python and Computer Vision. It allows users to draw on a virtual canvas using their fingers in front of a webcam without requiring a physical mouse or touchscreen.

This project combines OpenCV, MediaPipe, and NumPy to detect hand movements, recognize gestures, and create drawings in real time.

## ✨ Features

- **Air Drawing:** Draw using your index finger through a webcam.
- **Color Selection:** Select different colors using hand gestures.
- **Clear Canvas:** Clear the canvas using an open-palm gesture.
- **Real-Time Hand Tracking:** Track hand movements using MediaPipe.
- **Gesture Recognition:** Convert hand gestures into drawing actions.

## 🛠️ Technologies Used

- Python
- OpenCV
- MediaPipe
- NumPy

## ⚙️ How It Works

1. Captures live video through the webcam.
2. Detects the user's hand using MediaPipe.
3. Identifies 21 hand landmarks.
4. Tracks the index finger to determine drawing positions.
5. Recognizes gestures to switch colors, draw, and clear the canvas.
6. Displays the drawing in real time using OpenCV.

## 🚀 Installation and Setup

**Step 1: Clone the repository**

```bash
git clone YOUR_REPOSITORY_URL
cd Air-Canvas
```

**Step 2: Install dependencies**

```bash
pip install opencv-python mediapipe numpy
```

**Step 3: Run the application**

```bash
python main.py
```

Make sure your webcam is connected and accessible.

## 📸 Project Preview

Add screenshots or a demonstration video of the application here.

## 🎓 Learning Outcomes

- Understanding the fundamentals of Computer Vision.
- Hand landmark detection using MediaPipe.
- Gesture recognition and real-time tracking.
- Image processing using OpenCV.
- Working with NumPy for canvas operations.

## 🔮 Future Improvements

- Add different brush sizes and drawing tools.
- Introduce more hand gestures.
- Enable saving and exporting drawings.
- Improve gesture recognition accuracy.

## 👩‍💻 Author
