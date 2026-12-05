# Image Processing Fundamentals — Lab 02

**Student:** Yenis Pereira  
**Course:** ITAI 1378 — Computer Vision and AI

## Problem Statement
Explore how digital images are represented numerically and how traditional image-processing operations can transform and enhance them as a foundation for computer vision.

## Approach
The lab generates a synthetic RGB image and applies channel separation, grayscale conversion, brightness and contrast adjustment, convolution filters, histogram equalization and CLAHE, geometric transformations, and combined artistic effects. It also illustrates selected concepts behind AI style transfer using traditional operations rather than a trained model.

## Results
- Original image: 200 × 200 × 3, unsigned 8-bit pixels, intensity range 0–255.
- Grayscale representation: 200 × 200, reducing pixel storage from 120,000 to 40,000 bytes (66.7% reduction).
- Saved visualizations compare color channels, grayscale methods, filtering, enhancement, and transformations.
- This lab does not train or evaluate a predictive model; classification accuracy is not applicable.

![Lab summary](results/lab-summary.png)

## Key Findings
Digital images can be manipulated through mathematical operations on pixel values. Point operations act independently on pixels, while convolution uses neighborhoods. Combining simple operations can create complex effects. These techniques can also prepare images for object detection and other AI tasks.

## Technologies Used
Python, OpenCV (recorded version 5.0.0), NumPy (2.1.3), Pillow, Matplotlib, Requests, and Google Colab.

## Dataset
No external dataset is required. The notebook generates its own 200 × 200 synthetic test image containing nested colored squares using NumPy and saves it as `test_image.jpg`. It contains sample Wikimedia URL references, but the recorded workflow generates the image locally instead of downloading them.

## How to Run
1. Open [the notebook](L02_Pereira_Yenis_ITAI1378.ipynb) in Google Colab.
2. Run cells in order. If needed, install OpenCV, NumPy, Pillow, Matplotlib and Requests in the Colab environment.
3. Review plots and printed results. The notebook contains saved outputs from the original run.

## Results Folder
The `results/` directory contains PNG visualizations extracted from the notebook's saved outputs.

## Attribution
Based on the ITAI 1378 course lab materials. The notebook preserves the original lab code and student reflections; portfolio section headings were added for readability.
