# Real-Time Pose Estimation 🧘‍♂️💻

A high-performance Computer Vision application that detects and tracks human body postures in real-time using a webcam. This project utilizes Google's **MediaPipe** framework and **OpenCV** to map 33 3D skeletal landmarks on the human body.

## 📌 Project Overview
Pose estimation is a crucial task in computer vision that identifies the orientation of a person in a given frame. This script processes live video to detect key body joints (shoulders, elbows, knees, etc.) and connects them to visualize the human skeleton. It is a foundational component for applications like fitness tracking, gesture control, and behavioral analysis.

## ✨ Key Features
* **Real-Time Skeleton Mapping:** Tracks 33 body landmarks with high accuracy and low latency.
* **Dynamic Landmark Visualization:** Uses custom drawing specifications for clear visibility (Green for joints, Red for connections).
* **Robust Tracking:** Optimized for various lighting conditions using MediaPipe's `min_detection_confidence`.
* **Live Webcam Integration:** Direct stream processing with automated resource management.

## 🛠️ Technical Stack
* **Language:** Python 3.x
* **Core Libraries:**
    * `OpenCV`: For video capturing, frame processing, and window rendering.
    * `MediaPipe`: For advanced pose detection and landmark estimation.
* **Environment:** Compatible with Flask for web-based deployment.

## 📂 Project Structure
* `pose_estimation.py`: The main script containing the pose detection logic and visualization pipeline.
* `README.md`: Detailed project documentation.

## ⚙️ Setup and Installation

1. **Clone the Repository:**
   ```bash
   git clone (https://github.com/UmamaNoor174/pose-estimation.git)
   cd pose-estimation

2.  **Install Dependencies:**
Ensure you have the necessary libraries installed via pip:
Bash
pip install opencv-python mediapipe

**Run the Application:**
Bash
python pose_estimation.py

🎮 **How to Use**
1. Launch: Run the script to open your webcam.

2. Detection: Stand in front of the camera so your full body or upper body is visible.

3. Visualization: You will see a digital skeleton (landmarks and connections) overlaid on your image.

4. Exit: Simply press the 'q' key to stop the webcam and close the window.

🎓 **Academic Context**
This project is developed as part of research within the Department of Information Technology. It contributes to the development of AI-Based Student Behaviour Monitoring Systems, specifically focusing on identifying physical actions and postures in educational environments.

👤 **Developer**
Umama Noor
Program: Artificial Intelligence