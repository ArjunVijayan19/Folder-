# Real-Time Face Filter: Augmented Reality Sunglasses

An interactive, real-time computer vision application that tracks facial landmarks using **MediaPipe** and dynamically overlays a pair of virtual sunglasses onto the user's face using **OpenCV**. 

The script captures a live video feed from a webcam, detects key facial positions, scales and translates the overlay image dynamically based on eye coordinates, and handles transparency blending natively.

---

## Features
* **Real-Time Tracking**: Powered by MediaPipe Face Mesh for stable, high-fidelity landmark detection.
* **Dynamic Scaling & Positioning**: The sunglasses resize and adjust position automatically based on the user's distance and head tilt relative to the camera.
* **Alpha Channel Processing**: Preserves transparency for realistic image overlay using standard PNG alpha channels.
* **Low Latency**: Highly efficient loop processing ensuring minimal frame lag.

---

## Technical Stack
* **Language**: Python 3.x
* **Computer Vision**: OpenCV (`opencv-python`)
* **Facial Mesh / Machine Learning**: MediaPipe (`mediapipe`)

---

## Project Structure
```text
├── face_filter.ipynb     # Main Jupyter Notebook containing the code
├── sunglasses.png        # Transparent PNG image for the overlay filter
└── README.md             # Project documentation
