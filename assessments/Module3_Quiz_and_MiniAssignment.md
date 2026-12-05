# Module 3: Depth Estimation, Multi-Camera Views & Segmentation
## Quiz + Mini-Assignment (M.Tech Computer Vision, DCSA250020)

---

# PART A — 20 Multiple Choice Questions (1 mark each)

1. A 2D planar homography has how many degrees of freedom?
 a) 6
 b) 8
 c) 9
 d) 4

2. The minimum number of point correspondences needed to estimate a homography with DLT is:
 a) 2
 b) 3
 c) 4
 d) 8

3. In the DLT algorithm, the solution of Ah = 0 is obtained as:
 a) The right singular vector of the largest singular value
 b) The mean of the rows of A
 c) Gradient descent on the rows of A only
 d) The right singular vector of the smallest singular value

4. RANSAC estimates a model by:
 a) Averaging all data points
 b) Repeatedly fitting to random minimal subsets and keeping the model with the most inliers
 c) Using least squares on all data including outliers
 d) Removing noise with a Gaussian filter

5. The number of RANSAC iterations required depends on:
 a) Image resolution
 b) Number of cameras
 c) Inlier ratio, sample size and desired confidence
 d) Focal length

6. The fundamental matrix F is a 3×3 matrix of rank:
 a) 1
 b) 2
 c) 3
 d) 0

7. The epipolar constraint between corresponding points x and x' is:
 a) x'ᵀ F x = 1
 b) F x = x'
 c) x'ᵀ F x = 0
 d) xᵀ x' = 0

8. The minimum number of correspondences for the (linear) 8-point algorithm is:
 a) 8
 b) 4
 c) 6
 d) 2

9. After stereo rectification:
 a) Corresponding points lie in the same image column
 b) Both images become grayscale
 c) Epipolar lines are parallel and horizontal, so matches lie on the same row
 d) The baseline becomes zero

10. For a rectified stereo pair with focal length f, baseline B and disparity d, depth is:
 a) Z = d / (fB)
 b) Z = fB / d
 c) Z = f + B + d
 d) Z = B d / f

11. A larger disparity value indicates that the 3D point is:
 a) Farther from the cameras
 b) Closer to the cameras
 c) At infinity
 d) Unrelated to depth

12. The essential matrix E is related to the fundamental matrix F by:
 a) E = K'ᵀ F K
 b) E = K F K'
 c) E = F
 d) E = F⁻¹

13. Auto-calibration (self-calibration) refers to:
 a) Calibrating using a printed checkerboard only
 b) Adjusting image brightness automatically
 c) Calibrating the display of the camera
 d) Estimating camera intrinsics from scene constraints without a calibration target

14. Triangulation computes:
 a) A 3D point from its projections in two or more views with known camera matrices
 b) The homography between two planes
 c) The disparity from a rectified pair
 d) The camera focal length

15. Region growing segmentation depends critically on:
 a) The number of colour channels
 b) The Fourier spectrum
 c) The choice of seed points and the homogeneity criterion
 d) The camera baseline

16. Graph-cut segmentation finds the labelling by:
 a) Clustering pixels with k-means
 b) Computing a minimum cut on a graph that encodes data and smoothness terms
 c) Thresholding the histogram
 d) Following image gradients

17. GrabCut differs from basic graph cut mainly because it:
 a) Needs no user input at all
 b) Works only on grayscale images
 c) Uses optical flow
 d) Iterates graph cuts while re-estimating Gaussian Mixture colour models, starting from a bounding box

18. Mean-shift segmentation works by:
 a) Moving each point to the local mean of the density until it converges to a mode
 b) Splitting the image recursively into quadrants
 c) Minimizing a graph cut
 d) Detecting zero crossings of the Laplacian

19. In an MRF-based segmentation, the neighbourhood (smoothness) term:
 a) Models camera noise
 b) Sets the number of segments
 c) Encourages neighbouring pixels to take the same label
 d) Computes the disparity

20. Intersection over Union (IoU) between two boxes is:
 a) Area of union divided by area of intersection
 b) Area of intersection divided by area of union
 c) Sum of the two box areas
 d) Distance between box centres

---

# PART B — 5 Fill in the Blanks (1 mark each)

1. The __________ algorithm builds a 2N×9 matrix from point correspondences and solves for the homography using SVD.

2. All epipolar lines in an image pass through a common point called the __________.

3. In stereo vision, the horizontal pixel offset of a point between the left and right images is called its __________.

4. __________ repeatedly samples minimal subsets of data to fit a model and keeps the one supported by the most inliers.

5. __________ removes duplicate overlapping detections by keeping the highest-scoring box and suppressing boxes with high IoU.

---

# PART C — 5 True/False (1 mark each)

1. A homography can relate two images of a planar scene taken from different viewpoints. **(True/False)**

2. The fundamental matrix can only be computed when the camera intrinsics are known. **(True/False)**

3. Mean-shift clustering requires the number of clusters to be specified in advance. **(True/False)**

4. In a rectified stereo setup, depth is inversely proportional to disparity. **(True/False)**

5. Region growing segmentation is insensitive to the choice of seed point. **(True/False)**

---

# PART D — Match the Following (5 pairs, 1 mark each)

| Column A | Column B |
|---|---|
| 1. DLT | A. Iterative graph cut using GMM colour models |
| 2. RANSAC | B. Linear estimation of a homography/projection via SVD |
| 3. Epipolar line | C. Mode-seeking clustering with no preset cluster count |
| 4. GrabCut | D. Line in the second image on which the match of a point must lie |
| 5. Mean-shift | E. Robust model fitting in the presence of outliers |

---

# ANSWER KEY (For Instructor Use)

**Part A (MCQ):**
1-b, 2-c, 3-d, 4-b, 5-c, 6-b, 7-c, 8-a, 9-c, 10-b, 11-b, 12-a, 13-d, 14-a, 15-c, 16-b, 17-d, 18-a, 19-c, 20-b

**Part B (Fill in the blanks):**
1. DLT (Direct Linear Transform)
2. Epipole
3. Disparity
4. RANSAC (Random Sample Consensus)
5. Non-Maximum Suppression (NMS)

**Part C (True/False):**
1. True (for planar scenes or pure camera rotation)
2. False (F needs no calibration; the essential matrix E needs known intrinsics)
3. False (it needs a bandwidth, not a cluster count)
4. True (Z = fB/d)
5. False (results depend strongly on seed and threshold)

**Part D (Match the following):**
1-B, 2-E, 3-D, 4-A, 5-C

---
---

# MINI-ASSIGNMENT: Stereo-Based Parcel Dimensioning and Segmentation for Logistics

## Title
**Building a Vision Pipeline for Automated Parcel Dimensioning and Pallet Inspection**

## Industry Context (share this with students)
Logistics companies (Amazon, Delhivery, Blue Dart, DHL) charge and plan loads by
*dimensional weight*, so parcels on a conveyor are measured automatically by overhead
"dimensioner" systems, increasingly built from stereo or depth cameras. The same
vision stack then checks pallets for damage or mis-stacking and detects the items on them.
Every stage maps to this module: **calibration and rectification** (so metric measurements
are valid), **stereo depth** (height of the parcel above the conveyor), **segmentation**
(isolating the parcel from the belt) and **object detection** (counting/locating parcels).
This assignment asks students to build a simplified, working version of that pipeline.

## Dataset
Students should capture or obtain:
- A **calibration set** of at least 12 checkerboard images from the stereo (or single) camera
  (a phone camera is acceptable), **and**
- A **stereo pair or short multi-view set** (two phone photos taken a few centimetres
  apart, sideways) of 2–3 boxes on a plain table or floor, with at least one object of known
  real-world size (e.g. a 15 cm ruler or a standard A4 sheet) in the scene, **or**
- A public stereo dataset (Middlebury, KITTI) with instructor approval.

## Assignment Tasks

### Task 1 — Camera Calibration (15 marks)
- Calibrate the camera with a checkerboard (Practical 1, Part G); report K, distortion
  coefficients and the RMS reprojection error.
- Show an image before and after undistortion and discuss why uncorrected distortion would
  bias dimension measurements near the image borders.
- Briefly explain how auto-calibration could replace the checkerboard in a production setup.

### Task 2 — Homography-Based Top-Down Measurement (15 marks)
- Using the known-size reference (A4 sheet or ruler), estimate a homography from the table
  plane to a metric top-down view (implement DLT yourself and compare with `cv2.findHomography`).
- Measure the footprint (length × width) of one box and report the error against the true
  value. State the assumption that makes this valid (all points on one plane).

### Task 3 — Stereo Depth and Height Estimation (20 marks)
- Compute the fundamental matrix with RANSAC, display epipolar lines, rectify the pair, and
  compute a disparity map with block matching/SGBM.
- Convert disparity to depth and estimate each box's height above the table; report error
  against a manual measurement.
- Discuss where the disparity map fails (textureless box tops, occlusions, reflective tape)
  and how baseline and focal length affect depth resolution.

### Task 4 — Parcel Segmentation (20 marks)
- Segment each box from the background using **two** methods (e.g. GrabCut and region growing
  or mean-shift) and, optionally, depth thresholding from Task 3.
- Compare the methods using IoU against hand-drawn ground-truth masks for at least 3 boxes.
- Justify which method you would deploy on a conveyor and why.

### Task 5 — Parcel Detection and Counting (10 marks)
- Detect parcels in an image of several boxes using a classical pipeline (contour/segmentation
  based, or HOG+SVM if you train it) and apply non-maximum suppression.
- Report precision and recall for your detections on at least 5 images.

### Task 6 — Pipeline Justification Report (20 marks)
Write a 1–2 page report, as if documenting a production dimensioner, covering:
- The stage order (calibration → rectification → depth → segmentation → measurement) and why
  it cannot be reordered
- Error budget: how calibration error, disparity error and segmentation error propagate into
  the final dimension, and which dominates in your results
- One paragraph on how a deep-learning detector or learned stereo network (e.g. YOLO,
  RAFT-Stereo) would replace parts of the pipeline, and what you would lose in interpretability

## Deliverables
1. A Google Colab notebook (`.ipynb`) with code, outputs and inline explanations for Tasks 1–5
2. A short technical report (PDF, 1–2 pages) for Task 6
3. (Optional) One slide showing the annotated image with measured dimensions overlaid

## Evaluation Rubric

| Criterion | Weight |
|---|---|
| Correctness of implementation (Tasks 1–5) | 55% |
| Depth of technical justification / industry reasoning (Task 6) | 25% |
| Code quality, documentation, and reproducibility | 10% |
| Presentation clarity (report + optional slide) | 10% |

## Suggested Timeline
- Week 1: Data capture, Task 1
- Week 2: Tasks 2–3
- Week 3: Tasks 4–5
- Week 4: Finalize report and submit

## Learning Outcome Alignment
This assignment evaluates **CO3** end to end (multi-view geometry, depth estimation,
segmentation and detection) and sets up **CO4** by raising the question of how the same
pipeline behaves when parcels *move* on a conveyor (motion analysis, Module 4).
