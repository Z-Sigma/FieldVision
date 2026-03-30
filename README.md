# Football Analysis System using YOLOv8 ⚽️🤖

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![YOLOv8](https://img.shields.io/badge/YOLO-v8-orange.svg)](https://github.com/ultralytics/ultralytics)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

A comprehensive computer vision system designed to analyze football matches. This project leverages state-of-the-art deep learning models and traditional computer vision techniques to track players, referees, and the ball, estimate camera movement, and provide advanced metrics like player speed and possession.

---

## 🌟 Key Features

*   **Object Detection & Tracking:** Uses YOLOv8 for high-speed, accurate detection of players, referees, and footballs.
*   **Team Assignment:** Automatically clusters players into teams based on jersey colors using **K-Means Pixel Segmentation**.
*   **Ball Possession:** Determines which player/team has possession of the ball in real-time.
*   **Camera Motion Estimation:** Uses **Optical Flow** to compensate for camera movements, ensuring accurate tracking across frames.
*   **Perspective Transformation:** Maps 2D video coordinates to 3D field coordinates for "real-world" measurement $(\text{meters per second})$.
*   **Performance Metrics:** Calculates and visualizes speed $(\text{km/h})$ and total distance covered $(\text{meters})$ for each player.

---

## 🛠️ Installation

### 1. Clone the Repository
```bash
git clone https://github.com/rajveersinghcse/football-analysis-using-yolo.git
cd football-analysis-using-yolo
```

### 2. Install Dependencies
Ensure you have Python 3.8+ installed. It is recommended to use a virtual environment.
```bash
pip install -r requirements.txt
```

**Key Libraries Used:**
- `ultralytics`: For YOLOv8 infrastructure.
- `opencv-python`: For video processing and optical flow.
- `scikit-learn`: For K-Means clustering (team assignment).
- `supervision`: For drawing high-quality annotations.
- `pandas`: For handling tracking data.

---

## 🚀 Usage

### 1. Prepare Data
Place your input video file (e.g., `.mp4` or `.avi`) into the `input_videos/` directory.

### 2. Run the Analysis
Execute the main entry point:
```bash
python main.py
```

### 3. Review Results
The processed video with full annotations will be saved in the `output_videos/` directory as `output_video.avi`.

---

## 📂 Project Structure & File Descriptions

| File / Directory | Description |
| :--- | :--- |
| `main.py` | The main execution loop. Orchestrates loading video, running detection, estimating camera movement, transforming views, and drawing output. |
| `yolo_inference.py` | A utility script for testing YOLO inference independently on static frames or video clips. |
| **`trackers/`** | Contains the core tracking logic. It uses YOLO to detect objects and applies interpolation to handle "lost" ball tracks during fast movement or occlusion. |
| **`team_assigner/`** | Implements the **TeamAssigner** class. It crops player jerseys and uses K-Means clustering to distinguish between team home/away colors. |
| **`player_ball_assigner/`** | Logic to calculate the distance between players and the ball to determine possession in each frame. |
| **`camera_movement_estimator/`** | Uses OpenCV's Lucas-Kanade Optical Flow to detect global camera motion, allowing the system to distinguish between camera movement and player movement. |
| **`view_transformer/`** | Handles perspective transformation. It maps the trapezoidal camera view to a rectangular top-down coordinate system for accurate meter/pixel scaling. |
| **`speed_and_distance_estimator/`** | Calculates how fast players are moving $(\text{km/h})$ and the cumulative distance traveled during their time on the pitch. |
| **`utils/`** | Contains helper functions for reading/saving videos (`video_utils.py`) and bounding box calculations (`bbox_utils.py`). |
| **`stubs/`** | Stores `.pkl` files (pickles) of tracking data. This allows for faster development and fine-tuning without needing to re-run heavy YOLO inference every time. |
| **`models/`** | Contains the trained weights (e.g., `best.pt`) for the YOLO model. |

---

## 📊 Technical Workflow

1.  **Preprocessing:** Read video frames into memory.
2.  **Detection & Tracking:** Run YOLOv8 on each frame. Interpolate missing ball positions.
3.  **Refinement:** 
    *   Estimate **Camera Movement** to adjust object positions.
    *   Apply **Perspective Transformation** to get real-world coordinates.
4.  **Analysis:** Assign teams based on jersey clusters and determine possession.
5.  **Metrics:** Calculate speed and distance using transformed coordinates.
6.  **Visualization:** Annotate frames with labels, circles, and team colors, then save the final video.

---

## 🤝 Contributing

Contributions are welcome! If you find a bug or have a feature request, please open an issue.
1. Fork the Project.
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the Branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

---

## 📜 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for more details.

---

## 🙏 Acknowledgements

- [Ultralytics](https://github.com/ultralytics) for the YOLOv8 implementation.
- [Roboflow](https://roboflow.com/) for dataset management tools.
- Special thanks to the computer vision community for the underlying algorithms like Optical Flow and K-Means.