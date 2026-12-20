# Image Processing of Droplet Dynamics on a Super-Hydrophobic Surface

**Course:** ME 3101 – Project 1  
**Author:** Abhishek Kumar  
**Roll Number:** 2401ME08  
**Institute:** Indian Institute of Technology, Patna  

## 📌 Project Overview

This project focuses on analysing the dynamics of a droplet interacting with a super-hydrophobic surface using video-based image processing techniques in MATLAB.

The objective is to extract important geometrical and motion-related parameters of a droplet from video frames and study its behaviour over time, including its diameter evolution, volume variation, centroid motion, surface contact and bouncing behaviour.

## 🎯 Objectives

- Read video frames and convert them into grayscale images.
- Calibrate image dimensions to obtain physical measurements.
- Detect and segment the droplet boundary.
- Calculate droplet area and bounding-box dimensions.
- Track horizontal and vertical droplet diameters over time.
- Estimate droplet volume from its measured dimensions.
- Analyse droplet centroid motion.
- Track the top and bottom boundaries of the droplet.
- Detect droplet contact and bouncing events.

## 🛠️ Technologies Used

- **MATLAB**
- Image Processing Toolbox
- Video Processing
- Image Segmentation
- Morphological Image Processing
- Numerical Analysis and Data Visualization

## ⚙️ Methodology

### 1. Video Reading and Grayscale Conversion
- Read the input video using MATLAB's `VideoReader`.
- Extract individual frames.
- Convert RGB frames into grayscale images for further processing.

### 2. Image Calibration
- Detect the blue calibration boundary in the calibration image.
- Identify the red reference line representing a known length of 2 mm.
- Calculate the pixel-to-millimetre conversion factor.
- Adjust the calibration factor according to the video image dimensions.

### 3. Droplet Boundary Detection
- Apply Gaussian filtering to reduce image noise.
- Perform intensity-based thresholding.
- Define a Region of Interest (ROI) to isolate the droplet.
- Apply morphological operations to remove noise and fill gaps.
- Extract the largest connected component as the droplet.

### 4. Droplet Geometrical Analysis
Calculate the following parameters:
- Droplet area in pixels and mm².
- Bounding-box width and height.
- Horizontal and vertical diameters.

### 5. Droplet Diameter Evolution
- Track the droplet across consecutive video frames.
- Use centroid proximity and shape-related parameters to identify the droplet.
- Calculate horizontal and vertical diameters over time.
- Convert pixel measurements into physical dimensions.

### 6. Droplet Volume Estimation
Estimate droplet volume by approximating its shape as an ellipsoid:

\[
V = \frac{4}{3}\pi abc
\]

where:

- \(a\) = horizontal radius
- \(b\) = horizontal radius
- \(c\) = vertical radius

The estimated volume is analysed over time.

### 7. Centroid Motion Analysis
- Detect the droplet in individual frames.
- Calculate its centroid coordinates.
- Convert pixel coordinates into physical distances.
- Plot vertical centroid position against time.

### 8. Top and Bottom Boundary Tracking
- Detect the substrate surface.
- Calculate the top and bottom droplet boundary positions.
- Measure their heights relative to the surface.

### 9. Bounce Detection
- Identify droplet-surface contact using a specified contact tolerance.
- Detect continuous contact intervals.
- Filter short contact events.
- Identify bouncing events when the droplet moves away from the surface after contact.

## 📊 Results and Visualizations

The MATLAB implementation generates visualizations for:

1. Image calibration stages.
2. Detected droplet boundary.
3. Droplet bounding rectangle.
4. Horizontal and vertical diameter evolution.
5. Droplet volume evolution.
6. Vertical centroid motion.
7. Top and bottom boundary positions.
8. Droplet bounce detection.

These plots help analyse the geometrical changes and motion of the droplet during its interaction with the super-hydrophobic surface.

## 📁 Input Files

The project requires the following input files:

| File | Description |
|---|---|
| `sample.mp4` | Video containing droplet dynamics |
| `calibration_frame.png` | Calibration image containing the reference boundary and 2 mm line |

Place these files in the MATLAB working directory before running the script.

## ▶️ How to Run

1. Clone or download this repository.
2. Open MATLAB.
3. Ensure the required input files are present in the working directory.
4. Open the project MATLAB script.
5. Run the script.

**Requirements:**
- MATLAB
- Image Processing Toolbox
- A valid input video and calibration image

## 📚 Key Concepts

- Digital Image Processing
- Image Calibration
- Threshold-Based Segmentation
- Morphological Operations
- Connected Component Analysis
- Object Tracking
- Geometrical Measurement
- Droplet Dynamics
- Contact and Bounce Detection

## 👨‍💻 Author

**Abhishek Kumar**  
B.Tech – Mechanical Engineering  
Indian Institute of Technology, Patna

- GitHub: [abhichaurasia42-sys](https://github.com/abhichaurasia42-sys)
- LinkedIn: [Abhishek Kumar](https://www.linkedin.com/in/abhishek-kumar-29463b26b)

---

*ME 3101 – Project 1 | Image Processing of Droplet Dynamics on a Super-Hydrophobic Surface*