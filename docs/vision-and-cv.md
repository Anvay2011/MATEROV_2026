# Computer Vision & Photogrammetry

This document outlines the computer vision architectures, image processing tools, and model inference pipelines developed for MATE ROV 2026.

---

## 1. Photogrammetric Pipe Length Measurement (`src/pipe_measurement/`)

### Purpose
Task 1.2 requires measuring unknown PVC pipe dimensions of underwater structures from ROV camera feeds using a known reference object (e.g. 10.0 cm coral base tile or reference pipe diameter).

### Core Scripts
- `measurement_tool.py`: Measures on a saved photo (`IMAGE_PATH` at the top of the file, `assets/images/IMG_2257.jpeg` by default).
- `measure.py`: The same method on a live camera; freeze a frame, then measure on it.

### Key Capabilities
- **Zoom window:** A `300×300` pixel window shows the area around the mouse cursor at 4×, with a crosshair, to help place points accurately.
- **Reference calibration:** The first two clicks mark a known object (e.g. the standard tile). Type its length in the terminal to set the `pixels_per_metric` scale.
- **Repeat and average:** Each later pair of clicks is one measurement. After five, the terminal prints the average.
- Results are printed in the terminal only. Nothing is saved to a file.

### Usage
```bash
python3 src/pipe_measurement/measurement_tool.py   # saved photo
python3 src/pipe_measurement/measure.py            # live camera
```

| Input | `measurement_tool.py` | `measure.py` |
| :--- | :--- | :--- |
| Left click | Mark a point | Mark a point |
| `Space` | Exit (any key exits) | Freeze the frame |
| `r` | Exit | Clear the points and go back to live video |
| `c` | Exit | Clear the scale |
| `Esc` | Exit | Quit |

---

## 2. Invasive Crab Detection (`src/crab_detection/`)

### Purpose
Task 4.2 focuses on automated monitoring of invasive European Green Crabs (*Carcinus maenas*) in benthic environments.

### Model Architecture & Training
- **Backbone:** Ultralytics YOLOv8 object detection model.
- **Weights:** Fine-tuned weights stored in `assets/crab_detection/models/best.pt`. Inside this file the Jonah crab class is still spelled "John Crab".
- **Dataset:** Formatted according to YOLO specifications (`src/crab_detection/data.yaml`): 18 augmented images made from a handful of originals. There is no separate validation set, so the training script validates on the training images. Its scores say nothing about new images. The other file, `assets/crab_detection/dataset/data.yaml`, is the untouched Roboflow export: it points to `valid` and `test` folders that were never part of the dataset, so don't train with it.
- **Training Script (`train.py`):** YOLOv8s, 100 epochs at 800 px with Ultralytics' default optimizer and augmentations, on Apple Silicon (MPS) or CPU.

### Inference Modes
1. **Single Image Inference (`inference.py`):**
   - Loads `assets/crab_detection/test_images/Crab_test_1.jpg` (`TEST_IMAGE` at the bottom of the file).
   - Applies non-maximum suppression (IoU threshold 0.70, confidence threshold 0.45).
   - Draws labeled bounding boxes and saves the annotated image and a CSV of the detections to `output/`.
2. **Live camera (`live_inference.py`):**
   - Shows the feed from camera 0 (USB or built-in). Detection does not run on the moving video.
   - `Space` runs detection on the current frame, shows the boxes and the crab count, and saves the image and a CSV to `output/`.
   - `c` closes the result and goes back to the feed; `q` quits.

### Running Inference
```bash
# Run single test inference
python3 src/crab_detection/inference.py

# Launch live webcam/tether stream
python3 src/crab_detection/live_inference.py
```
