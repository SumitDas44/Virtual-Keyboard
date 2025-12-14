# ⌨️ AI Virtual Keyboard using OpenCV

This project implements a contactless, gesture-based virtual keyboard using **OpenCV** and **cvzone**. It allows users to type in real-time by hovering over on-screen keys and simulating keystrokes through a thumb-index finger pinch gesture.

## 📋 Table of Contents
- [About](#-about)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Usage](#-usage)

---

## 📖 About
This application uses computer vision to track hand movements via a webcam. It projects a semi-transparent QWERTY keyboard overlay on the screen. The system detects the distance between the **Thumb** and **Index Finger** to trigger a "click," allowing for physical-free typing that interfaces with any application on your computer using `pynput`.

---

## ✨ Features
* **Real-time Hand Tracking**: Uses MediaPipe (via cvzone) for low-latency tracking.
* **Gesture Recognition**: "Pinch" gesture (Thumb & Index) simulates a key press.
* **Visual Feedback**: Keys highlight Green when clicked and Purple when hovered.
* **Modern UI**: Uses semi-transparent overlays (`cv2.addWeighted`) for a futuristic look.
* **System Integration**: Simulates real keyboard input, so you can type into Notepad, Browsers, etc.

---

## 🛠 Tech Stack
* **Python 3.12**
* **OpenCV**: For image processing and video feed.
* **cvzone**: A wrapper for MediaPipe to simplify hand detection.
* **MediaPipe**: Google's framework for hand landmark detection.
* **NumPy**: For array manipulations and creating image masks.
* **Pynput**: To control the system keyboard programmatically.


## 🚀 Usage

1.  Run the script. A webcam window will open.
2.  **Hover**: Move your index finger over a key. The key will turn lighter purple.
3.  **Click**: Pinch your **Index Finger** and **Thumb** together.
    * The distance threshold is set to `< 30`.
    * The key will turn **Green**.
    * The character will be typed into your active window.
