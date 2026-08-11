# Module 1: Digital Image Formation and Low-Level Processing
### Detailed Teaching Outline — M.Tech Computer Vision (DCSA250020)

**Maps to:** CO1 — *Explain the fundamentals of digital image formation, transformations, and low-level image processing techniques such as filtering, enhancement, and restoration.*

---

## 1. Overview and State-of-the-Art (1 lecture)

**Content**
- What is Computer Vision vs Image Processing vs Computer Graphics
- The CV pipeline: acquisition → pre-processing → feature extraction → analysis → decision
- Historical trajectory: classical CV (1970s–2000s) → feature-engineering era (SIFT/HOG) → deep learning era (CNN/ViT)
- Current SOTA landscape: foundation vision models (CLIP, SAM, DINOv2), vision-language models, real-time detection (YOLO family), NeRF/3D generative models

**Industry Illustrations**
- Amazon Go / Amazon Fresh "Just Walk Out" — multi-camera tracking and shelf-level recognition
- Tesla/Waymo perception stacks — camera + fusion pipelines
- Meta Segment Anything (SAM) used in Adobe Photoshop's object select tools
- Manufacturing defect inspection lines (Cognex, Keyence) using classical CV for microsecond-latency QC

**Discussion/Activity**
- Show a defect-detection video and ask students to identify which pipeline stage (acquisition/preprocessing/feature/decision) would fail if lighting changed — ties directly into why Module 1 topics matter.

---

## 2. Fundamentals of Image Formation (2–3 lectures)

**Content**
- Pinhole camera model, focal length, image plane, principal point
- Perspective projection equations; intrinsic vs extrinsic camera parameters
- Digital sampling and quantization: pixels, bit-depth, spatial/intensity resolution
- Image sensors: CCD vs CMOS, Bayer filter/color mosaicing
- Color spaces: RGB, HSV, YCbCr, Lab — and when each is used
- Noise sources in acquisition: photon (shot) noise, sensor read noise, quantization noise

**Industry Illustrations**
- Smartphone camera ISP pipelines (demosaicing → white balance → tone mapping) — Apple/Google computational photography
- Medical imaging (CT/MRI) reliance on precise intensity quantization
- Satellite imagery (ISRO/NASA) multi-spectral sensor calibration
- Automotive camera systems needing HDR + low-light sensor design

**Practical Tie-in**
- Load an image, inspect its sensor-like properties (bit depth, channel separation), convert between color spaces, and visualize the effect of quantizing bit-depth down (8-bit → 4-bit → 2-bit) to show information loss.

---

## 3. Geometric Transformations: Orthogonal, Euclidean, Affine, Projective (2 lectures)

**Content**
- Hierarchy of 2D transformations: translation → rigid/Euclidean → similarity → affine → projective (homography)
- Transformation matrices (homogeneous coordinates), degrees of freedom for each
- Properties preserved at each level (angles, parallelism, ratios, straight lines)
- Forward vs inverse mapping, interpolation during warping (nearest, bilinear, bicubic)

**Industry Illustrations**
- Document scanner apps (CamScanner, Adobe Scan) — perspective correction via homography
- Panorama stitching (Google Photos, phone panorama mode) — affine/projective alignment
- Augmented Reality (AR) overlay placement — homography-based plane tracking (IKEA Place, Pokémon Go)
- Satellite image ortho-rectification — projective correction for terrain

**Practical Tie-in**
- Apply rotation, scaling, affine shear, and a projective homography to an image; warp a tilted document image to a "scanned" top-down view.

---

## 4. Fourier Transform (2 lectures)

**Content**
- 1D → 2D Fourier Transform intuition; spatial domain vs frequency domain
- Magnitude and phase spectra; interpreting frequency content of images
- Low frequencies (smooth regions) vs high frequencies (edges, texture, noise)
- Convolution theorem: convolution in spatial domain = multiplication in frequency domain
- Practical use: frequency-domain filtering (ideal, Butterworth, Gaussian low/high-pass)

**Industry Illustrations**
- JPEG compression (uses DCT, a Fourier-family transform) — relevant to every image on the web
- Fingerprint/biometric enhancement using frequency-domain ridge filtering
- Astronomical image denoising (removing periodic sensor noise via frequency spikes)
- Moiré pattern removal in scanned documents/screen photography

**Practical Tie-in**
- Compute and visualize the FFT magnitude spectrum of an image; apply a low-pass and high-pass mask in the frequency domain and inverse-transform to show blurring vs edge-enhancement.

---

## 5. Convolution and Filtering (2 lectures)

**Content**
- Convolution vs correlation, kernel/mask mechanics, padding strategies
- Smoothing filters: mean, Gaussian
- Sharpening: Laplacian, unsharp masking
- Edge-oriented filters: Sobel, Prewitt (bridge to Module 2)
- Separable filters and computational efficiency

**Industry Illustrations**
- Instagram/Photoshop filters — convolution kernels as the core mechanism
- Medical image pre-processing (denoising CT/MRI before diagnosis)
- Industrial inspection — Gaussian smoothing before defect thresholding to avoid false positives from sensor noise

**Practical Tie-in**
- Implement and compare mean, Gaussian, and Laplacian kernels manually via `cv2.filter2D`, and observe blur-vs-sharpen trade-offs.

---

## 6. Image Enhancement (1–2 lectures)

**Content**
- Point processing: brightness/contrast adjustment, gamma correction, log/power-law transforms
- Contrast stretching, negative transformation
- Spatial enhancement vs frequency-domain enhancement recap

**Industry Illustrations**
- Night-mode/low-light photography enhancement pipelines (Google Night Sight)
- Satellite/aerial image contrast enhancement for feature visibility
- X-ray image gamma correction for radiologist readability

---

## 7. Image Restoration (1–2 lectures)

**Content**
- Degradation model: image = (original ⊗ blur kernel) + noise
- Noise models: Gaussian, salt-and-pepper, Poisson
- Restoration filters: mean/median filtering, Wiener filtering (inverse filtering concept)
- Difference between enhancement (subjective improvement) and restoration (model-based recovery)

**Industry Illustrations**
- Old photo/film restoration (Google/Adobe "Restore" features)
- Motion-blur deblurring in dashcam/security footage forensics
- Astrophotography noise reduction (stacking + denoising)

---

## 8. Histogram Processing (1 lecture)

**Content**
- Histogram computation and interpretation
- Histogram equalization (global)
- Adaptive/CLAHE (Contrast Limited Adaptive Histogram Equalization)
- Histogram matching/specification

**Industry Illustrations**
- Medical imaging — CLAHE is a near-universal preprocessing step for X-ray/CT contrast normalization
- Surveillance camera footage enhancement in poor lighting/fog
- Autonomous driving — histogram equalization to normalize varying illumination across frames

---

## 9. Introduction to Computer Vision — Wrap-up / Synthesis (1 lecture)

**Content**
- Recap: how formation → transformation → filtering → enhancement → restoration feed into the CV pipeline
- Preview of Module 2 (feature extraction) — why low-level processing is a *prerequisite*, not a separate topic
- Discuss end-to-end industrial case study: e.g., an automated quality-inspection system (acquisition → grayscale/color conversion → noise removal → contrast enhancement → thresholding → defect flagging)

---

## Suggested Lab/Practical List for Module 1

| # | Practical | Concepts Covered |
|---|-----------|-------------------|
| 1 | Image I/O, color space conversion, bit-depth quantization | Image formation, sampling/quantization |
| 2 | Geometric transformations & document "scanning" via homography | Affine/Projective transforms |
| 3 | FFT visualization and frequency-domain filtering | Fourier Transform, convolution theorem |
| 4 | Spatial convolution filters (mean, Gaussian, Laplacian, sharpening) | Convolution/Filtering |
| 5 | Contrast/gamma enhancement and CLAHE | Enhancement, Histogram processing |
| 6 | Noise simulation + median/Wiener restoration | Restoration |

Below, **Practical 1** and **Practical 2** together cover the *complete* module (formation, transforms, Fourier, convolution, enhancement, restoration, histogram) in two consolidated, submittable notebooks.

---

---

**Colab practicals for this module:** [`Practical 1`](../notebooks/module1_practical1.ipynb) · [`Practical 2`](../notebooks/module1_practical2.ipynb)
**Assessment:** [`Quiz`](../assessments/module1_quiz.md) · [`Mini-Assignment`](../assessments/module1_assignment.md)

[← Back to index](../index.html)
