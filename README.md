# OpenCV Tracking Exercises

Hands-on OpenCV exercises in a single Jupyter notebook: image basics (color conversion, resize, crop, edge detection, drawing) and moving-object tracking using median background subtraction and MOG2.


## Result

![Tracking demo](assets/tracked_demo.gif)

[Watch the full tracked video](assets/tracked_h264.mp4)

Green boxes mark the detected moving objects, and the counter in the corner shows how many are tracked in each frame. The source video is `vtest.avi` from the [OpenCV samples](https://github.com/opencv/opencv/tree/master/samples/data).

## What's inside

The notebook `opencv-tracking-exercises.ipynb` contains 7 tasks with solutions, from simple to advanced:

| # | Task | Concepts |
|---|------|----------|
| 1 | Read and convert | `imread`, BGR vs RGB, grayscale, `shape`, `subplot` |
| 2 | Crop and resize | `resize`, slicing, center crop computed from `shape` |
| 3 | Edge detection | `GaussianBlur`, `Canny`, effect of blur on noise |
| 4 | Blank canvas drawing | `np.zeros`, `rectangle`, `circle`, `putText`, BGR colors |
| 5 | Mean vs median of frames | random frame sampling, `np.average`, `np.median` |
| 6 | Manual background subtraction | `absdiff`, blur, Otsu threshold, `findContours`, bounding boxes, area filter |
| 7 | Tracking on a full video | `createBackgroundSubtractorMOG2`, object counter, saving and playing the result video |

Each task has a short description, the solution code, and its output, so you can see the results directly on GitHub.

## How it works

- **BGR vs RGB:** OpenCV reads images as BGR. Convert to RGB before showing them with matplotlib, otherwise the colors look swapped.
- **Blur before edges:** Canny reacts to fine texture and noise. A Gaussian blur first keeps only the strong edges.
- **Median background:** A moving object covers a given pixel in only a few of the sampled frames, so the median ignores it and a clean background remains. The average leaves ghost-like smears.
- **Manual pipeline:** `absdiff(frame, background)` -> blur -> Otsu threshold -> contours -> bounding boxes (small areas ignored).
- **MOG2:** OpenCV's built-in subtractor learns the background frame by frame, so no pre-computed background is needed.

## Getting started

### Option 1: Google Colab (easiest)

1. Click the **Open In Colab** badge above.
2. Run the cells in order (**Runtime -> Run all** also works).

The first code cell downloads the sample image and video automatically, so there is nothing to upload. Task 7 saves the tracked video and plays it inside the notebook (`cv2.imshow` is not available on Colab).

### Option 2: Run locally

```bash
git clone https://github.com/<your-username>/opencv-tracking-exercises.git
cd opencv-tracking-exercises

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter notebook
```

Then open `opencv_practical_test_solution_en.ipynb`.

The notebook uses the shell commands `wget` and `ffmpeg`. If they are not installed on your machine (common on Windows):

- Download the two sample files manually (see [Data](#data)) and put them next to the notebook.
- Install [ffmpeg](https://ffmpeg.org/download.html) only if you want to play the result video inside the notebook. The tracked video is still saved as `tracked.mp4` either way.

File paths on Windows should be raw strings or use forward slashes:

```python
VIDEO_PATH = r"C:\Users\you\Videos\my_video.mp4"
# or
VIDEO_PATH = "C:/Users/you/Videos/my_video.mp4"
```

## Data

Both files come from the official OpenCV samples and are downloaded by the notebook, so nothing is stored in this repository except the demo results in `assets/`.

| File | Used for | Link |
|------|----------|------|
| `building.jpg` | Tasks 1 to 3 (edges are clear and easy to compare) | [download](https://raw.githubusercontent.com/opencv/opencv/master/samples/data/building.jpg) |
| `vtest.avi` | Tasks 5 to 7 (people walking, fixed camera) | [download](https://raw.githubusercontent.com/opencv/opencv/master/samples/data/vtest.avi) |

To use your own video, pick one with **a fixed camera and moving objects**, because background subtraction does not work well when the camera itself moves.

## Requirements

- Python 3.9+
- `opencv-python`, `numpy`, `matplotlib` (see `requirements.txt`)
- Optional: `ffmpeg` for playing the result video inside the notebook

## Project structure

```
opencv-tracking-exercises/
├── opencv_practical_test_solution_en.ipynb
├── README.md
├── requirements.txt
└── assets/
    ├── tracked_demo.gif
    └── tracked_h264.mp4
```

## Possible next steps

- Give each object an ID across frames (centroid tracking) instead of only counting
- Clean the mask with morphological opening/closing
- Try other trackers (`CSRT`, `KCF`) or a detector such as YOLO

## Credits

Sample image and video are from the [OpenCV](https://github.com/opencv/opencv) samples.
