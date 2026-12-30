# Aerial Target Tracker & Trajectory Estimator

A real-time computer vision prototype built with **Python, OpenCV, and NumPy** that simulates a noisy aerial target, tracks its flight path, estimates instantaneous velocity, and predicts its short-horizon future position.

## Motivation
Built as a progression from static OpenCV object/pose detection toward dynamic target tracking, state estimation, and autonomous UAV perception.

## How It Works
1. **Synthetic Aerial Feed:** Generates a top-down HUD canvas with a target moving along a sine-wave trajectory with added Gaussian turbulence (`np.random.normal`).
2. **Detection & Tracking (OpenCV):** Converts frames from `BGR` to `HSV`, isolates the target with color masking (`cv2.inRange`), extracts contours, and draws a bounding box, centroid, and flight trail.
3. **Velocity & Prediction (NumPy):** Uses an 8-frame moving window (`np.diff` and `np.mean`) to smooth out sensor jitter, estimate the velocity vector `(vx, vy)` and speed (`np.hypot`), and project the target's position 20 frames ahead.
4. **Visualization (Matplotlib):** Exports a 2D summary plot comparing the tracked path, current position, and predicted point.

## Tech Stack
- **Python**
- **OpenCV** (`cv2`) — HSV color segmentation, contour extraction, bounding-box tracking, HUD overlay
- **NumPy** — moving-window velocity estimation and linear future-state projection
- **Matplotlib** — 2D trajectory plotting

## Output
*(Drag and drop `demo_frame.png` and `demo_output.png` right below these lines in the GitHub editor)*

**Tracker HUD:**

**Trajectory Plot:**


DEMO FRAME:

<img width="800" height="500" alt="demo_frame" src="https://github.com/user-attachments/assets/69246980-b17a-4f64-b008-e9341faf6d14" />




DEMO OUTPUT:
<img width="1200" height="675" alt="demo_output" src="https://github.com/user-attachments/assets/3fabae8b-8104-4355-9512-d47d05b679e7" />


## How to Run
```bash
pip install opencv-python numpy matplotlib
python tracker.pyer



DEMO OUTPUT:
