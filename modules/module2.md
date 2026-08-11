# Module 2: Feature Extraction
**Maps to CO2** — *Apply various feature extraction and representation methods (edges, corners, histograms, texture, SIFT, SURF, etc.) for image analysis and recognition.*

## 1. Feature Types Overview: Shape, Histogram, Color, Spectral, Texture (1–2 lectures)

**Content**
- What makes a good feature: repeatability, distinctiveness, locality, invariance (scale/rotation/illumination)
- Shape descriptors (contours, moments), color histograms, spectral features (frequency-based), texture descriptors (statistical vs structural)
- Global vs local features — trade-offs for recognition tasks

**Industry Illustrations**
- Reverse image search (Google Lens, Pinterest Lens) — combines color + shape + texture features
- Fabric/textile quality grading — texture descriptors for weave-pattern consistency
- Retail visual search (Amazon "search by image") — color histogram + shape matching

## 2. Feature Analysis: Feature Vectors, Distance/Similarity Measures, Preprocessing (1 lecture)

**Content**
- Constructing feature vectors; normalization and dimensionality considerations
- Distance metrics: Euclidean, Manhattan, cosine similarity, Chi-square, Bhattacharyya (for histograms)
- Data preprocessing: normalization, standardization, outlier handling before feature comparison

**Industry Illustrations**
- Face recognition systems (Aadhaar-based e-KYC, airport e-gates) — cosine similarity on embedding vectors
- Content-based image retrieval systems in medical PACS (retrieving similar prior scans)

## 3. Edge Detection: Canny, LoG, DoG (2 lectures)

**Content**
- Gradient-based edge detection recap (Sobel/Prewitt, from Module 1 convolution)
- Canny edge detector: noise suppression, gradient magnitude/direction, non-maximum suppression, hysteresis thresholding
- Laplacian of Gaussian (LoG) and Difference of Gaussian (DoG) — zero-crossing based edge/blob detection
- Trade-offs: Canny (precise, tunable thresholds) vs LoG/DoG (blob + edge combined, scale-relevant)

**Industry Illustrations**
- Lane detection in ADAS/autonomous vehicles — Canny is a classical baseline before deep-learning lane models
- Medical tumor boundary delineation (LoG-based blob detection in radiology)
- PCB trace-edge extraction — direct continuation from Module 1's AOI assignment

## 4. Scale-Space Analysis: Image Pyramids, Gaussian Derivative Filters (2 lectures)

**Content**
- Why scale matters: features at one resolution may vanish at another
- Gaussian pyramid vs Laplacian pyramid construction
- Scale-space theory: Gaussian derivative filters as the foundation for later SIFT/SURF

**Industry Illustrations**
- Image blending/compositing (e.g., Laplacian pyramid blending used in Photoshop, panorama stitching)
- Multi-resolution object detection in satellite imagery (detecting both large infrastructure and small vehicles)

## 5. Gabor Filters and Discrete Wavelet Transform (DWT) (1–2 lectures)

**Content**
- Gabor filters: orientation- and frequency-selective texture analysis, biological motivation (visual cortex)
- DWT: multiresolution analysis, approximation vs detail coefficients
- Applications in texture classification and compression

**Industry Illustrations**
- Fingerprint ridge-orientation extraction using Gabor filter banks (used in biometric AFIS systems)
- JPEG2000 compression standard — built on wavelet transforms
- Iris recognition systems — Gabor-based feature encoding (Daugman's method)

## 6. Line Detectors: Hough Transform (1 lecture)

**Content**
- Parameter-space voting mechanism; (ρ, θ) representation of lines
- Extension to circles (Circle Hough Transform) and generalized Hough Transform for arbitrary shapes

**Industry Illustrations**
- Lane-marking detection in driver-assistance systems
- Industrial pipe/beam alignment inspection
- Document skew correction (detecting dominant text-line angle before OCR)

## 7. Orientation Histogram, SIFT, SURF, GLOH (3 lectures)

**Content**
- Orientation histograms as a foundation for descriptor-building
- **SIFT** (Scale-Invariant Feature Transform): scale-space extrema detection, keypoint localization, orientation assignment, descriptor construction — full pipeline walkthrough
- **SURF** (Speeded-Up Robust Features): Hessian-based detector, integral images for speed, Haar-wavelet descriptors
- **GLOH** (Gradient Location and Orientation Histogram): log-polar binning extension of SIFT for improved robustness
- Invariance properties compared: scale, rotation, illumination, affine

**Industry Illustrations**
- Panorama stitching and image mosaicking (Google Photos, drone mapping software like Pix4D) — SIFT/SURF keypoint matching is the classical backbone
- Augmented reality marker-less tracking (early AR apps before deep learning)
- Structure-from-Motion pipelines (used in 3D reconstruction, previewed in Module 3) rely on SIFT correspondences

## 8. Corner Detection: Harris and Hessian Affine (1–2 lectures)

**Content**
- Harris corner detector: second-moment matrix, eigenvalue-based cornerness measure, non-maximum suppression
- Hessian-Affine detector: affine-invariant region detection using the Hessian matrix
- Comparison: Harris (fast, rotation-invariant) vs Hessian-Affine (affine-invariant, better for viewpoint changes)

**Industry Illustrations**
- Camera calibration (checkerboard corner detection — OpenCV's `cv2.findChessboardCorners` uses Harris-like principles)
- Optical tracking markers in motion-capture studios (film/game industry — Weta Digital, Industrial Light & Magic)
- Feature-based visual odometry in robotics/drones

---

## Suggested Labs — Module 2

| # | Practical | Concepts Covered |
|---|-----------|-------------------|
| 1 | Canny edge detection with threshold tuning + LoG/DoG comparison | Edge detection |
| 2 | Build a Gaussian/Laplacian image pyramid; blend two images using pyramid blending | Scale-space |
| 3 | Gabor filter bank texture analysis on fabric/fingerprint images | Gabor/DWT |
| 4 | Hough Transform for lane/line detection on a road image | Hough Transform |
| 5 | SIFT/SURF keypoint detection and matching between two views for panorama stitching | SIFT/SURF/GLOH |
| 6 | Harris corner detection and comparison with Hessian-Affine regions | Corner detection |

---
---

-e 
[← Back to index](../index.html)
