🎭 Real-Time Face Blur using OpenCV (Python)

A simple and efficient Python application that detects faces in real time using OpenCV’s Haar Cascade classifier and applies a blur effect for privacy protection.
This project is great for video privacy, live streaming, CCTV feeds, and AI/ML beginners learning computer vision.

🚀 Features

🔍 Real-time face detection using Haar Cascade

😶‍🌫️ Automatic face blurring in live webcam feed

⚡ Low-latency and optimized performance

🎥 Works with any laptop/USB webcam

🧩 Easy to modify and extend

📸 Demo

(Add your screenshots or GIF here if you want)

🛠️ Tech Stack.

Python 3.x

OpenCV (cv2)

HaarCascade Classifier for fast face detection

📦 Installation
1️⃣ Clone the repository
git clone https://github.com/SAM12371/SAMRIDH-COMP-VISION.git
cd Real-Time-Face-Blur-using-OpenCV-Python-APPARKY




2️⃣ Install dependencies
pip install opencv-python


(Optional, but recommended)

pip install opencv-contrib-python

▶️ Usage

Run the Python script:

python face_blur.py


The webcam window will open automatically.

Press:

q → Quit

s → Save frame (optional if implemented)

📁 Project Structure
📦 SAMRIDH-COMPUTER-VISION
 ┣ 📄 face_blur.py     # Main application
 ┣ 📄 haarcascade_frontalface_default.xml
 ┣ 📄 README.md        # Project documentation
 ┗ 📁 assets/          # (Optional) Images, screenshots

🧠 How It Works

Loads Haar Cascade XML classifier.

Opens webcam using cv2.VideoCapture(0).

Reads frames in a loop.

Detects faces using detectMultiScale().

Applies Gaussian blur to the detected face region.

Displays real-time output.

🛠️ Customize
Change blur strength
blurred = cv2.GaussianBlur(face_region, (55, 55), 30)


Increase the values for stronger blur.

Switch to a different classifier

You can use:

Eye detection

Full-body detection

Deep learning models

Mediapipe Face Detection



📜 License

This project is open-source and free to use for education and research.
