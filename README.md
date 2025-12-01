# Interactive Image Processing Demo

## Overview
This project demonstrates common image processing techniques with an interactive real-time demo.
You can run it on a webcam or pass a static image.

## Requirements
- Python 3.8+
- OpenCV
- NumPy

Install dependencies:
    pip install opencv-python numpy

## Run
Use webcam:
    python main.py

Use an image:
    python main.py -i path/to/image.jpg

## Controls
- Trackbars: adjust blur, sharpening, thresholds, k-means k, morphology kernel.
- Keyboard:
  - '1'..'9' -> choose demo mode (1 original, 2 grayscale, ... 9 canny)
  - '0' -> Otsu
  - 'a' -> Adaptive threshold
  - 'c' -> Morphology + Contours
  - 'k' -> KMeans segmentation
  - 's' -> Save current view to result.png
  - 'm' -> toggle webcam / image mode
  - 'q' -> quit

## Files
- main.py : Source code
- README.md : This file

## Notes
- In headless environments (no GUI), cv2.imshow may not work. Run locally on your machine for live demo.
- To convert into a Gen-AI project, integrate segmentation outputs with a vision-language model (e.g., BLIP) to auto-generate captions.

