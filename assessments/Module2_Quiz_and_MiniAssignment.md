# Module 2: Feature Extraction
## Quiz + Mini-Assignment (M.Tech Computer Vision, DCSA250020)

---

# PART A — 20 Multiple Choice Questions (1 mark each)

1. Which of the following is NOT typically a desirable property of a good image feature?
 a) Repeatability
 b) Distinctiveness
 c) High dependence on illumination
 d) Locality

2. Hu Moments are primarily used as a descriptor for:
 a) Color distribution
 b) Shape, invariant to translation, scale, and rotation
 c) Texture roughness
 d) Frequency content

3. A color histogram is an example of which type of feature?
 a) Local shape feature
 b) Global statistical feature
 c) Frequency-domain feature only
 d) Structural texture feature

4. GLCM (Gray-Level Co-occurrence Matrix) is primarily used to extract:
 a) Color moments
 b) Texture features (contrast, homogeneity, energy, correlation)
 c) Edge orientation histograms
 d) Optical flow vectors

5. Which distance measure is most appropriate for comparing two normalized histograms?
 a) Euclidean distance only
 b) Chi-square distance
 c) Hamming distance
 d) Manhattan distance is never usable for histograms

6. Why is data normalization important before computing distance between feature vectors?
 a) It makes the image look better visually
 b) It prevents large-magnitude features from dominating the distance calculation
 c) It removes all noise from the image
 d) It is required only for color images

7. The Canny edge detector's non-maximum suppression step is used to:
 a) Remove weak edges below a threshold
 b) Thin out edges to keep only local gradient-magnitude maxima
 c) Blur the image before gradient computation
 d) Convert the image to grayscale

8. Difference of Gaussian (DoG) is commonly used as a computationally efficient approximation of:
 a) The Sobel operator
 b) The Laplacian of Gaussian (LoG)
 c) The Hough Transform
 d) The Harris corner detector

9. In scale-space theory, increasing the Gaussian smoothing parameter (sigma) has the effect of:
 a) Sharpening fine details
 b) Suppressing fine details and revealing coarser structures
 c) Increasing image resolution
 d) Converting the image to the frequency domain

10. A Laplacian pyramid is primarily useful because it:
 a) Stores only the highest resolution image
 b) Represents band-pass (detail) information at each scale and allows reconstruction
 c) Removes all color information
 d) Performs corner detection directly

11. Gabor filters are inspired by which biological system?
 a) The human auditory cortex
 b) Simple cells in the visual cortex, tuned to orientation and frequency
 c) The retina's rod cells only
 d) The vestibular system

12. Which industry application most directly relies on Gabor filter banks?
 a) Video compression
 b) Fingerprint ridge-orientation extraction in biometric systems
 c) Text-to-speech synthesis
 d) GPS-based navigation

13. Compared to the Fourier Transform, the Discrete Wavelet Transform (DWT) provides:
 a) Frequency information only, with no spatial localization
 b) Localization in both space and frequency simultaneously
 c) No information about frequency content
 d) Only color information

14. In the Hough Transform for line detection, a line in image space is represented in parameter space using:
 a) Slope and intercept (m, c) only
 b) (rho, theta) polar parameters, to also handle vertical lines
 c) RGB color values
 d) Eigenvalues of the structure tensor

15. The SIFT algorithm detects keypoints by finding extrema in:
 a) The raw grayscale image directly
 b) A Difference-of-Gaussian (DoG) scale-space pyramid
 c) The Hough accumulator array
 d) The color histogram

16. SURF achieves faster computation than SIFT primarily by using:
 a) Color histograms instead of gradients
 b) Integral images and a Hessian-matrix-based detector
 c) The Hough Transform for keypoint detection
 d) Manual feature annotation

17. GLOH improves upon SIFT mainly by:
 a) Removing the need for scale-space analysis
 b) Using a log-polar spatial binning grid instead of a square grid for the descriptor
 c) Working only on color images
 d) Eliminating orientation assignment

18. The Harris corner detector determines "cornerness" based on:
 a) The color gradient in the red channel
 b) Eigenvalues of the second-moment (structure) matrix
 c) The number of edges in the Hough accumulator
 d) The DWT approximation coefficients

19. Compared to the Harris detector, the Hessian-Affine detector is primarily better suited for:
 a) Detecting only straight lines
 b) Handling affine/viewpoint changes due to its affine-invariant region detection
 c) Color-based segmentation
 d) Real-time video compression

20. Which of the following pairs is correctly matched (technique → primary application)?
 a) Hough Transform → texture classification
 b) SIFT/SURF → panorama stitching via keypoint matching
 c) GLCM → line detection
 d) DWT → corner detection

---

# PART B — 5 Fill in the Blanks (1 mark each)

1. The __________ matrix (also called the second-moment matrix) is used in the Harris corner detector to analyze local intensity variation in multiple directions.

2. In SIFT, keypoints are assigned one or more dominant __________ based on local gradient directions, which makes the descriptor rotation-invariant.

3. A __________ pyramid stores the difference between successive levels of a Gaussian pyramid and enables near-perfect image reconstruction.

4. The __________ Transform converts points in image space into curves in a parameter space of (rho, theta), where line detection becomes a peak-finding problem.

5. __________ is a texture-analysis matrix that captures how often pairs of pixel intensity values co-occur at a specified spatial relationship.

---

# PART C — 5 True/False (1 mark each)

1. The Harris corner detector is invariant to changes in image scale. **(True/False)**

2. SIFT descriptors are computed using a Difference-of-Gaussian scale-space to achieve scale invariance. **(True/False)**

3. Chi-square distance is commonly preferred over Euclidean distance when comparing histogram-based feature vectors. **(True/False)**

4. Gabor filters are tuned to specific spatial frequencies and orientations simultaneously. **(True/False)**

5. The Discrete Wavelet Transform provides only frequency-domain information with no spatial localization, exactly like the Fourier Transform. **(True/False)**

---

# PART D — Match the Following (5 pairs, 1 mark each)

| Column A | Column B |
|---|---|
| 1. Hu Moments | A. Rotation- and frequency-tuned texture filter bank |
| 2. Gabor Filter | B. Affine-invariant region/corner detector |
| 3. Hough Transform | C. Scale-, translation-, rotation-invariant shape descriptor |
| 4. Hessian-Affine | D. Parameter-space voting for line/circle detection |
| 5. GLCM | E. Statistical texture feature matrix (contrast, homogeneity, energy) |

---

# ANSWER KEY (For Instructor Use)

**Part A (MCQ):**
1-c, 2-b, 3-b, 4-b, 5-b, 6-b, 7-b, 8-b, 9-b, 10-b, 11-b, 12-b, 13-b, 14-b, 15-b, 16-b, 17-b, 18-b, 19-b, 20-b

**Part B (Fill in the blanks):**
1. Structure (second-moment)
2. Orientation(s)
3. Laplacian
4. Hough
5. GLCM (Gray-Level Co-occurrence Matrix)

**Part C (True/False):**
1. False (Harris is rotation-invariant but NOT scale-invariant)
2. True
3. True
4. True
5. False (DWT provides localization in BOTH space and frequency, unlike the pure Fourier Transform)

**Part D (Match the following):**
1-C, 2-A, 3-D, 4-B, 5-E

---
---

# MINI-ASSIGNMENT: Feature-Based Panorama Stitching & Structural Inspection Pipeline for Drone Imagery

## Title
**Building a Feature-Matching Pipeline for Drone-Based Infrastructure Inspection**

## Industry Context (share this with students)
Drone-based inspection is now standard practice for bridges, power-transmission towers,
solar farms, and construction sites — companies like Skycatch, DroneDeploy, and Indian
players such as ideaForge and Garuda Aerospace fly drones over large structures and stitch
hundreds of overlapping photos into a single high-resolution orthomosaic, then run
crack/corrosion/defect detection over the stitched result. Every step of that
pipeline is a direct application of this module: **keypoint detection and matching
(SIFT/SURF/Harris) for stitching**, and **edge, texture, and line features (Canny, GLCM,
Hough) for defect and structural-line detection** on the final composite image. This
assignment asks students to build a simplified but functioning version of that pipeline.

## Dataset
Students should assemble **at least 6–8 overlapping images** of a single scene/structure,
captured with a 30–50% overlap between consecutive shots — this can be:
- A self-captured sequence (walking around a building, wall, or piece of furniture with a
  phone camera, keeping consistent lighting), **or**
- A publicly available drone/aerial image sequence suitable for stitching (e.g., a
  construction-site or building-facade dataset), with instructor approval.

Optionally, for the defect-detection extension, students may use a public crack-detection
dataset (e.g., concrete crack image datasets) for Task 5.

## Assignment Tasks

### Task 1 — Feature Extraction & Representation (10 marks)
- Extract shape (Hu moments), color histogram, and GLCM texture features from at least 2
  representative image patches (e.g., a "damaged" vs. "undamaged" surface patch).
- Build a combined, normalized feature vector for each patch and compute pairwise distances
  (Euclidean, Cosine, Chi-square) between them. Justify which distance measure best
  separates the "damaged" vs. "undamaged" patches.

### Task 2 — Edge and Texture-Based Structural Cue Extraction (15 marks)
- Apply Canny, LoG, and DoG edge detection to identify structural lines/cracks in at least
  one image; compare which operator best isolates thin crack-like structures versus false
  edges from surface texture.
- Compute GLCM texture features across a sliding window over the image and visualize a
  simple texture-contrast heatmap — discuss how this could flag rough/damaged regions.

### Task 3 — Keypoint Detection and Matching Across Views (20 marks)
- Run SIFT (and/or ORB as the patent-free alternative) on every image in your sequence.
- For each pair of consecutive overlapping images, perform keypoint matching with Lowe's
  ratio test and report the number of good matches per pair.
- Identify and discuss any image pair with unexpectedly few matches — what property of the
  scene (texture-less surface, repetitive pattern, lighting change) likely caused it?

### Task 4 — Panorama/Mosaic Construction (20 marks)
- Using the matched keypoints, estimate a homography between consecutive image pairs
  (RANSAC-based, as introduced conceptually here and formally in Module 3) and warp/stitch
  the sequence into a single composite image (`cv2.Stitcher` may be used for the final
  assembly, but keypoint matching and homography estimation must be shown explicitly for at
  least one image pair as a manual step).
- Report and discuss any visible stitching artifacts (ghosting, seams) and relate them to
  which stage of the pipeline (feature detection, matching, or homography estimation) is
  most likely responsible.

### Task 5 — Line Detection for Structural Elements (15 marks)
- Apply the Hough Transform on the stitched composite (or a suitable single image) to detect
  dominant structural lines (e.g., panel edges on a solar farm, beam lines on a bridge, or
  wall/window edges on a building facade).
- Discuss one real inspection scenario where detecting these structural lines automatically
  would help an inspection engineer (e.g., verifying panel alignment, detecting a tilted
  beam).

### Task 6 — Pipeline Justification Report (20 marks)
Write a 1–2 page technical justification (as if documenting a production drone-inspection
pipeline) covering:
- The full pipeline order you would deploy: acquisition → feature detection → matching →
  stitching → structural/defect feature extraction, and why this order is non-negotiable
  (e.g., why stitching must happen before large-scale defect mapping)
- Trade-offs made: SIFT vs. ORB (accuracy vs. speed/licensing), Canny vs. LoG/DoG for crack
  detection, and how you chose thresholds/parameters
- One paragraph on how this pipeline would connect to Module 3's multi-view geometry and
  RANSAC-based homography estimation for a more robust production stitching system

## Deliverables
1. A Google Colab notebook (`.ipynb`) with all code, outputs, and inline markdown explanations
   for Tasks 1–5
2. A short technical report (PDF, 1–2 pages) for Task 6
3. (Optional but recommended) One slide showing the final stitched composite with detected
   structural lines/defect regions overlaid — suitable for a stand-up/demo presentation

## Evaluation Rubric

| Criterion | Weight |
|---|---|
| Correctness of implementation (Tasks 1–5) | 55% |
| Depth of technical justification / industry reasoning (Task 6) | 25% |
| Code quality, documentation, and reproducibility | 10% |
| Presentation clarity (report + optional slide) | 10% |

## Suggested Timeline
- Week 1: Image acquisition, Tasks 1–2
- Week 2: Task 3
- Week 3: Task 4
- Week 4: Task 5, finalize report and submit

## Learning Outcome Alignment
This assignment directly evaluates **CO2** by requiring students to select and justify
feature-extraction techniques (shape, texture, keypoints, lines) the way a real drone-
inspection vision engineer would, and sets up **CO3** by having students perform an
initial, manual homography-estimation step ahead of the formal RANSAC/multi-view-geometry
treatment in Module 3.

[← Back to outline](Module2_CV_Teaching_Outline.md)
