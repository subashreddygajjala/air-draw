# Air Draw | Immersive AR Canvas

An interactive, browser-based Augmented Reality application I built to let users draw freely in the air using only their webcam. By leveraging Google's MediaPipe architecture, the application accurately maps hand landmarks in real-time and translates them into an intuitive drawing experience on an HTML5 canvas. 

## ⚡ Features

- **Real-Time Hand Tracking:** Integrates MediaPipe computer vision to map 21 3D landmarks of a hand flawlessly with zero external hardware requirements.
- **Dynamic Gestures:** 
  - **Draw:** Raise just your index finger to start painting neon lines.
  - **Erase:** Open your palm fully to summon a precision eraser that wipes away drawn paths dynamically.
  - **Hover:** Relax your hand or make a fist to pause tracking.
- **Custom UI & Canvas Rendering:** Includes a custom-built low-pass coordinate filter to ensure buttery-smooth sketching, a dedicated color-switching UI overlay, and glowing neon canvas strokes.

## 🛠 Technology Stack

- **Frontend:** HTML5 Canvas, Vanilla JavaScript (ES6), CSS3 (Glassmorphism UI)
- **Computer Vision:** Google MediaPipe (Hands API & Camera Utils)

## 🚀 How to Run Locally

Due to modern browser security policies that restrict local camera hardware access, you will need to serve the application using a local HTTP server instead of opening the file directly.

1. Clone or download this repository.
2. Open your terminal and navigate to the project directory.
3. Start a local server:
   ```bash
   python3 -m http.server 8000
   ```
4. Navigate to `http://localhost:8000` in your web browser.
5. Grant camera permissions and start drawing!

---
*Developed by **Subash***
