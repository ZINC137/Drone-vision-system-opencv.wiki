# Drone Vision System Using OpenCV

A Python project using classical computer vision for crop-health monitoring and ArUco-based visual localization.

## Features

- Detect yellow or infected-looking regions
- Process static images or webcam footage
- Detect ArUco markers and IDs
- Estimate marker pose
- Draw marker coordinate axes

## Requirements

- Python
- OpenCV: `opencv-contrib-python`
- NumPy
- A webcam for live detection

## Installation

```bash
git clone https://github.com/ZINC137/Drone-vision-system-opencv.git
cd Drone-vision-system-opencv
pip install opencv-contrib-python numpy
```

## Usage

```bash
python live_yellow_detection.py
python Live_pixels_detection.py
python ArUco_detection.py
```

For static yellow-region detection:

```bash
python yellow_detection_in_photos.py
```

Place the source image in the project directory as `test_img-2.jpg`. The output is saved as `output_detected_image-2.jpg`.

## Files

| File | Purpose |
|---|---|
| `live_yellow_detection.py` | Live yellow-region detection |
| `yellow_detection_in_photos.py` | Static-image detection |
| `Live_pixels_detection.py` | Live HSV pixel inspection |
| `ArUco_detection.py` | Marker detection and pose estimation |
| `Report.pdf` | Project report |

## How Detection Works

Yellow regions are detected by:

1. Converting an image from BGR to HSV.
2. Filtering for yellow HSV values.
3. Removing noise with morphological operations.
4. Finding contours.
5. Drawing boxes around sufficiently large regions.

ArUco markers are detected with the `DICT_4X4_50` dictionary. The system displays marker boundaries, IDs, and 3D coordinate axes.

## Controls

Press **Esc** to exit live programs.

## Applications

- Precision agriculture
- Crop-health monitoring
- Drone navigation
- Autonomous landing
- Visual marker localization

## Limitations

- Yellow detection uses fixed thresholds and is affected by lighting.
- Camera pose estimates use a demonstration calibration rather than a fully calibrated camera.
- The project does not directly control a drone.

## Future Improvements

- Calibrate the camera
- Add configurable HSV thresholds
- Support video and image-file inputs
- Integrate drone controller data
- Add automated testing and machine-learning detection