# Module 2: Feature Extraction
### Detailed Teaching Outline — M.Tech Computer Vision (DCSA250020)

**Maps to CO2** — *Apply various feature extraction and representation methods (edges, corners, histograms, texture, SIFT, SURF, etc.) for image analysis and recognition.*

---

## 1. Feature Types: Shape, Histogram, Color, Spectral, Texture (2 lectures)

**Content**
- What makes a good feature: repeatability, distinctiveness, locality, efficiency, invariance to scale/rotation/illumination
- **Shape features**: contours, moments (Hu moments), boundary descriptors
- **Histogram features**: color histograms, intensity histograms as compact global descriptors
- **Color features**: color moments, dominant color, color coherence vectors
- **Spectral features**: frequency-domain descriptors (recap Module 1's Fourier transform, extended to feature representation)
- **Texture features**: statistical (GLCM — gray-level co-occurrence matrix), structural, and spectral (Gabor/wavelet-based, previewed) texture description
- Global vs. local features — when each is appropriate

**Industry Illustrations**
- Reverse image search (Google Lens, Pinterest Lens) — fuses color histograms + shape + texture for matching
- Retail visual search ("search by photo" on Amazon/Myntra) — color + shape descriptors for product matching
- Textile/fabric quality grading — GLCM texture features to detect weave inconsistency
- Satellite/remote-sensing land-cover classification — spectral + texture features combined

## 2. Feature Analysis: Vectors, Distance/Similarity Measures, Preprocessing (2 lectures)

**Content**
- Constructing a feature vector from heterogeneous descriptors; concatenation and normalization
- Distance/similarity metrics: Euclidean, Manhattan, Cosine, Chi-square, Bhattacharyya, Mahalanobis — when to use which (histograms vs. continuous vectors)
- Data preprocessing before comparison: normalization (min-max, z-score), outlier handling, dimensionality considerations (brief mention of PCA for later courses)
- Curse of dimensionality — why raw pixel vectors don't work as features

**Industry Illustrations**
- Face recognition (Aadhaar e-KYC, airport e-gates, phone unlock) — cosine similarity between face embedding vectors
- Medical image retrieval (PACS systems) — Chi-square/Bhattacharyya distance between histograms of prior vs. current scans
- Recommendation engines — Mahalanobis-style similarity on product feature vectors

## 3. Edge Detection: Canny, LoG, DoG (2 lectures)

**Content**
- Recap: gradient-based detectors (Sobel/Prewitt) from Module 1's convolution coverage
- **Canny edge detector**: Gaussian smoothing → gradient magnitude/direction → non-maximum suppression → double thresholding + hysteresis
- **Laplacian of Gaussian (LoG)**: second-derivative zero-crossings, blob + edge detection, choice of σ controls scale
- **Difference of Gaussian (DoG)**: efficient LoG approximation — direct bridge to the SIFT pipeline (Section 7)
- Comparing detectors: precision/tunability (Canny) vs. scale-relevant blob detection (LoG/DoG)

**Industry Illustrations**
- Lane detection in ADAS/autonomous vehicles — Canny as the classical pre-deep-learning baseline, still used as a sanity-check layer
- Medical tumor/lesion boundary delineation — LoG-based blob detection in radiology software
- PCB/AOI trace-edge extraction — direct continuation of the Module 1 defect-inspection assignment, now with dedicated edge operators

## 4. Scale-Space Analysis: Image Pyramids and Gaussian Derivative Filters (2 lectures)

**Content**
- Why scale matters: the same object/feature can appear at very different sizes across images
- **Gaussian pyramid**: repeated blur + downsample; **Laplacian pyramid**: band-pass representation, reconstructable
- **Scale-space theory**: convolving with Gaussians of increasing σ; Gaussian derivative filters as scale-selective edge/blob detectors
- This section is the mathematical foundation for SIFT's scale-space extrema detection (Section 7)

**Industry Illustrations**
- Laplacian pyramid blending — seamless image compositing used in Photoshop and panorama-stitching pipelines
- Multi-resolution object detection in satellite imagery — detecting both large infrastructure and small vehicles in the same frame
- Progressive image loading/compression (e.g., progressive JPEG) conceptually mirrors pyramid representations

## 5. Gabor Filters and Discrete Wavelet Transform (DWT) (2 lectures)

**Content**
- **Gabor filters**: orientation- and frequency-tuned Gaussian-modulated sinusoids; biologically motivated (models simple cells in visual cortex)
- Building a Gabor filter bank across orientations/scales for texture description
- **DWT**: multiresolution analysis via approximation + detail coefficients; contrast with the Fourier transform (localized in both space and frequency)
- Applications: texture classification, denoising, compression

**Industry Illustrations**
- Fingerprint ridge-orientation extraction via Gabor filter banks — used in biometric AFIS (Automated Fingerprint Identification Systems)
- Iris recognition (Daugman's method) — Gabor-based iris code encoding, deployed at national ID/border-control scale (India's Aadhaar iris capture)
- JPEG2000 compression standard — built entirely on wavelet transforms

## 6. Line Detectors: Hough Transform (1–2 lectures)

**Content**
- Parameter-space voting: representing a line by (ρ, θ) instead of (m, c) to handle vertical lines
- Accumulator array construction and peak detection
- Extending to circles (Circle Hough Transform) and the Generalized Hough Transform for arbitrary shapes

**Industry Illustrations**
- Lane-marking detection in driver-assistance systems
- Industrial inspection — verifying pipe/beam alignment on assembly lines
- Document skew-angle correction before OCR — detecting the dominant text-line orientation

## 7. Orientation Histogram, SIFT, SURF, GLOH (3 lectures)

**Content**
- Orientation histograms as a building block for rotation-invariant descriptors
- **SIFT** (Scale-Invariant Feature Transform) full pipeline: DoG-based scale-space extrema detection → keypoint localization/refinement → orientation assignment → 128-D gradient-histogram descriptor
- **SURF** (Speeded-Up Robust Features): Hessian-matrix-based detector, integral images for speed, Haar-wavelet-based descriptor
- **GLOH** (Gradient Location and Orientation Histogram): log-polar spatial binning extension of SIFT for greater robustness to geometric distortion
- Comparing invariance properties: scale, rotation, illumination, limited affine invariance

**Industry Illustrations**
- Panorama/mosaic stitching (Google Photos, drone-mapping software like Pix4D/DroneDeploy) — SIFT/SURF keypoint matching is the classical backbone
- Structure-from-Motion and 3D reconstruction pipelines (previewed in Module 3) rely on robust SIFT correspondences across many views
- Early marker-less AR tracking (pre-deep-learning AR SDKs) used SIFT/SURF for real-time feature tracking

## 8. Corner Detection: Harris and Hessian Affine (1–2 lectures)

**Content**
- **Harris corner detector**: second-moment (structure) matrix, eigenvalue-based cornerness response, non-maximum suppression
- **Hessian-Affine detector**: affine-invariant region detection using the determinant/trace of the Hessian matrix
- Harris (fast, rotation-invariant, viewpoint-sensitive) vs. Hessian-Affine (affine-invariant, better under viewpoint change) — practical trade-offs

**Industry Illustrations**
- Camera calibration — checkerboard corner detection (`cv2.findChessboardCorners`) builds directly on Harris-style cornerness
- Optical motion-capture markers in film/game production (Weta Digital, ILM-style pipelines)
- Feature-based visual odometry in robotics and drone navigation

---

## Suggested Labs — Module 2

| # | Practical | Concepts Covered |
|---|-----------|-------------------|
| 1 | Extract shape/color/histogram/texture features from a small image set; compare with distance/similarity measures | Feature types, feature analysis |
| 2 | Canny, LoG and DoG edge detection with parameter tuning and visual comparison | Edge detection |
| 3 | Build a Gaussian/Laplacian pyramid; blend two images with pyramid blending | Scale-space analysis |
| 4 | Gabor filter bank texture analysis on a fingerprint/fabric-style image; DWT decomposition | Gabor filters, DWT |
| 5 | Hough Transform line/circle detection on a road or structural image | Line detectors |
| 6 | SIFT/SURF keypoint detection and matching between two overlapping images for panorama stitching | SIFT, SURF, GLOH |
| 7 | Harris and Hessian-Affine corner detection, comparison under rotation and viewpoint change | Corner detection |

Below, **Practical 1** and **Practical 2** together cover the *complete* module in two consolidated, submittable notebooks.

---
---

## Practical 1 (Google Colab): Feature Types, Feature Analysis & Edge Detection

**Covers:** shape/histogram/color/spectral/texture features → feature vectors and distance/similarity measures → data preprocessing → Canny/LoG/DoG edge detection

```python
# ============================================================
# CV Module 2 - Practical 1
# Feature Types, Feature Vectors & Distance Measures, Edge Detection
# Run on Google Colab
# ============================================================

!pip install opencv-python-headless matplotlib numpy scipy scikit-image -q

import cv2
import numpy as np
import matplotlib.pyplot as plt
from scipy.spatial import distance
from skimage.feature import graycomatrix, graycoprops
from google.colab import files

# --- Upload an image (or use a sample fallback) ---
uploaded = files.upload()
img_path = list(uploaded.keys())[0]

# Fallback sample if you prefer not to upload:
# !wget -q -O sample.jpg https://raw.githubusercontent.com/opencv/opencv/master/samples/data/lena.jpg
# img_path = "sample.jpg"

img_bgr = cv2.imread(img_path)
img_rgb = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB)
gray = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2GRAY)

def show(images, titles, cmap=None, figsize=(15,5)):
    plt.figure(figsize=figsize)
    for i, (im, t) in enumerate(zip(images, titles)):
        plt.subplot(1, len(images), i+1)
        plt.imshow(im, cmap=cmap if cmap else ('gray' if im.ndim==2 else None))
        plt.title(t); plt.axis('off')
    plt.tight_layout(); plt.show()

show([img_rgb, gray], ["Original", "Grayscale"])

# ============================================================
# PART A: Shape Features -- Hu Moments (rotation/scale/translation invariant)
# ============================================================
_, thresh = cv2.threshold(gray, 127, 255, cv2.THRESH_BINARY_INV)
contours, _ = cv2.findContours(thresh, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

if contours:
    largest = max(contours, key=cv2.contourArea)
    moments = cv2.moments(largest)
    hu_moments = cv2.HuMoments(moments).flatten()
    log_hu = -np.sign(hu_moments) * np.log10(np.abs(hu_moments) + 1e-12)
    print("Hu Moments (log-scaled, invariant shape descriptor):")
    print(np.round(log_hu, 3))
else:
    print("No contours found -- try a different image for shape analysis.")

# ============================================================
# PART B: Histogram and Color Features
# ============================================================
color_hist = [cv2.calcHist([img_rgb], [i], None, [32], [0, 256]).flatten() for i in range(3)]

plt.figure(figsize=(8,4))
for h, c, label in zip(color_hist, ['r','g','b'], ['Red', 'Green', 'Blue']):
    plt.plot(h, color=c, label=label)
plt.title("Color Histogram (32-bin per channel)")
plt.legend(); plt.xlabel("Bin"); plt.ylabel("Frequency"); plt.show()

color_moments = {
    "mean_rgb": img_rgb.reshape(-1,3).mean(axis=0),
    "std_rgb": img_rgb.reshape(-1,3).std(axis=0),
}
print("\\nColor moments (mean, std per channel):", color_moments)

# ============================================================
# PART C: Texture Features -- GLCM (Gray-Level Co-occurrence Matrix)
# ============================================================
glcm = graycomatrix(gray, distances=[1], angles=[0], levels=256, symmetric=True, normed=True)
contrast = graycoprops(glcm, 'contrast')[0, 0]
homogeneity = graycoprops(glcm, 'homogeneity')[0, 0]
energy = graycoprops(glcm, 'energy')[0, 0]
correlation = graycoprops(glcm, 'correlation')[0, 0]

print(f"\\nGLCM texture features:")
print(f"  Contrast:     {contrast:.4f}")
print(f"  Homogeneity:  {homogeneity:.4f}")
print(f"  Energy:       {energy:.4f}")
print(f"  Correlation:  {correlation:.4f}")
print("\\nIndustry link: GLCM contrast/homogeneity is exactly what fabric and")
print("surface-inspection systems use to flag weave or texture inconsistencies.")

# ============================================================
# PART D: Spectral Feature -- energy concentration via FFT (recap of Module 1)
# ============================================================
f = np.fft.fft2(gray)
fshift = np.fft.fftshift(f)
magnitude_spectrum = np.abs(fshift)
spectral_energy = np.sum(magnitude_spectrum**2)
print(f"\\nSpectral feature (total FFT energy): {spectral_energy:.2e}")

# ============================================================
# PART E: Building a combined feature vector + distance/similarity measures
# ============================================================
feature_vector = np.concatenate([
    log_hu if contours else np.zeros(7),
    np.concatenate(color_hist) / (np.concatenate(color_hist).sum() + 1e-9),  # normalized histogram
    [contrast, homogeneity, energy, correlation]
])
print(f"\\nCombined feature vector length: {len(feature_vector)}")

# Simulate a second (perturbed) image feature vector for comparison
feature_vector_2 = feature_vector + np.random.normal(0, 0.01, feature_vector.shape)

print("\\nDistance / similarity measures between the two feature vectors:")
print(f"  Euclidean:   {distance.euclidean(feature_vector, feature_vector_2):.4f}")
print(f"  Manhattan:   {distance.cityblock(feature_vector, feature_vector_2):.4f}")
print(f"  Cosine sim:  {1 - distance.cosine(feature_vector, feature_vector_2):.4f}")
print(f"  Chi-square:  {0.5 * np.sum((feature_vector - feature_vector_2)**2 / (feature_vector + feature_vector_2 + 1e-9)):.4f}")

# ============================================================
# PART F: Data preprocessing -- normalization before comparison
# ============================================================
def z_score_normalize(v):
    return (v - v.mean()) / (v.std() + 1e-9)

normalized_fv = z_score_normalize(feature_vector)
print("\\nFirst 5 raw feature values:       ", np.round(feature_vector[:5], 4))
print("First 5 z-score normalized values:", np.round(normalized_fv[:5], 4))
print("\\nTakeaway: without normalization, large-magnitude features (like histogram")
print("bins) dominate distance calculations over small-magnitude ones (like Hu moments).")

# ============================================================
# PART G: Edge Detection -- Canny, LoG, DoG
# ============================================================
canny_low = cv2.Canny(gray, 50, 150)
canny_high = cv2.Canny(gray, 100, 200)

blurred = cv2.GaussianBlur(gray.astype(np.float32), (0,0), sigmaX=2)
laplacian_of_gaussian = cv2.Laplacian(blurred, cv2.CV_64F)
log_result = np.uint8(np.clip(np.abs(laplacian_of_gaussian), 0, 255))

g1 = cv2.GaussianBlur(gray.astype(np.float32), (0,0), sigmaX=1)
g2 = cv2.GaussianBlur(gray.astype(np.float32), (0,0), sigmaX=2)
dog_result = np.uint8(np.clip(np.abs(g1 - g2) * 5, 0, 255))

show([gray, canny_low, canny_high], ["Grayscale", "Canny (50,150)", "Canny (100,200)"])
show([gray, log_result, dog_result], ["Grayscale", "LoG (sigma=2)", "DoG (sigma1=1, sigma2=2)"])

print("\\nDiscussion: Canny gives clean, thresholded edge maps; LoG/DoG respond to")
print("blobs AND edges at a chosen scale -- DoG is the efficient approximation used")
print("directly inside the SIFT detector you will build in Practical 2.")
```

---

## Practical 2 (Google Colab): Scale-Space, Gabor/DWT, Hough Transform, SIFT/SURF/GLOH & Corners

**Covers:** image pyramids and Gaussian derivative filters → Gabor filters and DWT → Hough transform → orientation histograms, SIFT/SURF/GLOH descriptors → Harris and Hessian-Affine corner detection

```python
# ============================================================
# CV Module 2 - Practical 2
# Scale-Space Analysis, Gabor/DWT, Hough Transform, SIFT/SURF, Corners
# Run on Google Colab
# ============================================================

!pip install opencv-contrib-python-headless matplotlib numpy PyWavelets -q

import cv2
import numpy as np
import matplotlib.pyplot as plt
import pywt
from google.colab import files

uploaded = files.upload()
img_path = list(uploaded.keys())[0]

img_bgr = cv2.imread(img_path)
img_rgb = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB)
gray = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2GRAY)

def show(images, titles, figsize=(18,5)):
    plt.figure(figsize=figsize)
    for i, (im, t) in enumerate(zip(images, titles)):
        plt.subplot(1, len(images), i+1)
        plt.imshow(im, cmap='gray' if im.ndim==2 else None)
        plt.title(t); plt.axis('off')
    plt.tight_layout(); plt.show()

# ============================================================
# PART A: Scale-Space Analysis -- Gaussian & Laplacian Pyramids
# ============================================================
gaussian_pyramid = [gray]
for i in range(3):
    gaussian_pyramid.append(cv2.pyrDown(gaussian_pyramid[-1]))

laplacian_pyramid = []
for i in range(len(gaussian_pyramid) - 1):
    size = (gaussian_pyramid[i].shape[1], gaussian_pyramid[i].shape[0])
    upsampled = cv2.pyrUp(gaussian_pyramid[i+1], dstsize=size)
    laplacian = cv2.subtract(gaussian_pyramid[i], upsampled)
    laplacian_pyramid.append(laplacian)

show(gaussian_pyramid, [f"Gaussian L{i}" for i in range(len(gaussian_pyramid))])
show(laplacian_pyramid, [f"Laplacian L{i}" for i in range(len(laplacian_pyramid))])

# --- Gaussian derivative filters at multiple scales (scale-space) ---
sigmas = [1, 2, 4]
derivative_responses = []
for s in sigmas:
    gx = cv2.Sobel(cv2.GaussianBlur(gray, (0,0), s), cv2.CV_64F, 1, 0, ksize=5)
    derivative_responses.append(np.uint8(np.clip(np.abs(gx), 0, 255)))
show(derivative_responses, [f"Gaussian derivative (sigma={s})" for s in sigmas])

# ============================================================
# PART B: Gabor Filters
# ============================================================
gabor_responses = []
orientations = [0, np.pi/4, np.pi/2, 3*np.pi/4]
for theta in orientations:
    kernel = cv2.getGaborKernel((21,21), sigma=4.0, theta=theta, lambd=10.0, gamma=0.5)
    filtered = cv2.filter2D(gray, cv2.CV_8UC3, kernel)
    gabor_responses.append(filtered)

show(gabor_responses, [f"Gabor {int(np.degrees(t))}deg" for t in orientations])
print("Industry link: this is the same filter-bank approach used to extract")
print("fingerprint ridge orientation in AFIS biometric systems.")

# ============================================================
# PART C: Discrete Wavelet Transform (DWT)
# ============================================================
coeffs2 = pywt.dwt2(gray, 'haar')
LL, (LH, HL, HH) = coeffs2

show([LL, LH, HL, HH], ["Approximation (LL)", "Horizontal detail (LH)",
                          "Vertical detail (HL)", "Diagonal detail (HH)"])
print("Note: LL is a compressed approximation -- this is the core idea behind")
print("JPEG2000 compression and wavelet-based denoising.")

# ============================================================
# PART D: Hough Transform -- Line and Circle Detection
# ============================================================
edges = cv2.Canny(gray, 50, 150)
lines = cv2.HoughLinesP(edges, 1, np.pi/180, threshold=80, minLineLength=50, maxLineGap=10)

line_img = img_rgb.copy()
if lines is not None:
    for l in lines:
        x1, y1, x2, y2 = l[0]
        cv2.line(line_img, (x1, y1), (x2, y2), (255, 0, 0), 2)

circles = cv2.HoughCircles(gray, cv2.HOUGH_GRADIENT, dp=1, minDist=30,
                            param1=100, param2=30, minRadius=5, maxRadius=100)
circle_img = img_rgb.copy()
if circles is not None:
    for c in np.round(circles[0]).astype(int):
        cv2.circle(circle_img, (c[0], c[1]), c[2], (0, 255, 0), 2)

show([edges, line_img, circle_img], ["Canny Edges", "Hough Lines", "Hough Circles"])

# ============================================================
# PART E: Orientation Histogram, SIFT, SURF (via contrib), GLOH-style log-polar note
# ============================================================
sift = cv2.SIFT_create()
keypoints, descriptors = sift.detectAndCompute(gray, None)
sift_img = cv2.drawKeypoints(img_rgb, keypoints, None,
                              flags=cv2.DRAW_MATCHES_FLAGS_DRAW_RICH_KEYPOINTS)

print(f"SIFT keypoints detected: {len(keypoints)}")
print(f"SIFT descriptor shape: {descriptors.shape if descriptors is not None else None} (128-D per keypoint)")

show([img_rgb, sift_img], ["Original", "SIFT Keypoints (size=scale, arrow=orientation)"])

try:
    surf = cv2.xfeatures2d.SURF_create(400)  # requires opencv-contrib with nonfree enabled
    kp_surf, desc_surf = surf.detectAndCompute(gray, None)
    surf_img = cv2.drawKeypoints(img_rgb, kp_surf, None, flags=cv2.DRAW_MATCHES_FLAGS_DRAW_RICH_KEYPOINTS)
    show([surf_img], [f"SURF Keypoints ({len(kp_surf)} found)"])
except AttributeError:
    print("\\nSURF is patent-encumbered and disabled in standard opencv-contrib builds.")
    print("ORB is shown below as the modern, patent-free, real-time alternative used")
    print("in most production systems (e.g. OpenCV's default for mobile AR).")
    orb = cv2.ORB_create(500)
    kp_orb, desc_orb = orb.detectAndCompute(gray, None)
    orb_img = cv2.drawKeypoints(img_rgb, kp_orb, None, color=(0,255,0), flags=0)
    show([orb_img], [f"ORB Keypoints ({len(kp_orb)} found) -- SURF alternative"])

print("\\nGLOH note: GLOH extends SIFT by replacing the square descriptor grid with")
print("a log-polar grid, improving robustness to affine distortion -- OpenCV does not")
print("ship GLOH directly, but the SIFT pipeline above shares its first three stages.")

# ============================================================
# PART F: Feature Matching for Panorama-style Alignment (industry application)
# ============================================================
# Simulate a second "view" by rotating + scaling the same image slightly
h, w = gray.shape
M = cv2.getRotationMatrix2D((w/2, h/2), 15, 0.9)
img2 = cv2.warpAffine(gray, M, (w, h))

kp1, des1 = sift.detectAndCompute(gray, None)
kp2, des2 = sift.detectAndCompute(img2, None)

bf = cv2.BFMatcher()
matches = bf.knnMatch(des1, des2, k=2)
good_matches = [m for m, n in matches if m.distance < 0.75 * n.distance]  # Lowe's ratio test

match_img = cv2.drawMatches(img_rgb, kp1, cv2.cvtColor(img2, cv2.COLOR_GRAY2RGB), kp2,
                             good_matches[:40], None, flags=cv2.DrawMatchesFlags_NOT_DRAW_SINGLE_POINTS)
plt.figure(figsize=(16,6))
plt.imshow(match_img); plt.title(f"SIFT feature matches ({len(good_matches)} good matches, Lowe's ratio test)")
plt.axis('off'); plt.show()

print("This SIFT matching + ratio test is exactly the first stage of a panorama-")
print("stitching pipeline (Google Photos, Pix4D drone mapping) before homography fitting.")

# ============================================================
# PART G: Corner Detection -- Harris and (approximate) Hessian-Affine
# ============================================================
gray_f = np.float32(gray)
harris_response = cv2.cornerHarris(gray_f, blockSize=2, ksize=3, k=0.04)
harris_img = img_rgb.copy()
harris_img[harris_response > 0.01 * harris_response.max()] = [255, 0, 0]

# Hessian-based blob/corner detection stand-in using OpenCV's Hessian-affine-like
# detector: SIFT's own DoG detector responds to blob-like Hessian-based structure;
# here we use FAST as a fast corner-response comparison point instead.
fast = cv2.FastFeatureDetector_create()
kp_fast = fast.detect(gray, None)
fast_img = cv2.drawKeypoints(img_rgb, kp_fast, None, color=(0,255,0))

show([img_rgb, harris_img, fast_img],
     ["Original", "Harris Corners (red)", "FAST Corners (green, speed comparison)"])

print("\\nDiscussion: Harris corners are rotation-invariant but NOT scale-invariant --")
print("re-run this cell on a resized copy of the image and observe how corner")
print("locations shift, motivating the affine/scale-invariant detectors (Hessian-Affine).")
```

---

## Assessment Ideas Tied to Module 2

- **Quiz:** Given two grayscale image patches, identify whether Canny, LoG, or DoG would be the more appropriate edge/blob operator, and why.
- **Mini-assignment:** Build a small "visual search" tool — extract SIFT descriptors from a folder of product images, and given a query image, return the closest match by descriptor-matching count.
- **Viva question bank:** "Why is Harris not scale-invariant but SIFT is?", "Why does GLOH use a log-polar grid instead of SIFT's square grid?", "What does the accumulator array in the Hough Transform actually represent?"

[Back to Module 2 practicals above ↑]
