# Module 3: Depth Estimation, Multi-Camera Views & Segmentation
**Maps to CO3** — *Analyze depth estimation, multi-view geometry, and segmentation techniques to perform object detection and 3D reconstruction.*

## 1. Perspective, Homography, Rectification, DLT (2 lectures)

**Content**
- Recap of perspective projection (link back to Module 1)
- Homography estimation between two views; Direct Linear Transform (DLT) algorithm
- Image rectification: aligning stereo image pairs so corresponding points lie on the same horizontal scanline

**Industry Illustrations**
- Bird's-eye-view generation in automotive surround-view/parking-assist systems (homography stitching of 4 fisheye cameras)
- Stereo rectification in depth-sensing cameras (Intel RealSense, ZED cameras)

## 2. RANSAC and 3D Reconstruction Framework (2 lectures)

**Content**
- Robust estimation problem: outlier rejection in correspondence matching
- RANSAC algorithm: hypothesize-and-test loop, inlier/outlier thresholding, iteration count estimation
- General 3D reconstruction pipeline: feature matching → fundamental/essential matrix → triangulation → bundle adjustment (conceptual overview)

**Industry Illustrations**
- Structure-from-Motion software (Agisoft Metashape, COLMAP) used in drone-based land surveying and heritage-site digitization
- Robust homography estimation in AR SDKs (ARKit/ARCore) despite noisy feature matches

## 3. Binocular Stereopsis: Camera and Epipolar Geometry (2–3 lectures)

**Content**
- Two-camera geometry: baseline, disparity, depth-disparity relationship
- Epipolar geometry: epipolar lines, epipoles, essential matrix vs fundamental matrix
- Stereo correspondence/matching problem and disparity maps

**Industry Illustrations**
- Stereo-vision-based depth perception in humanoid/industrial robots
- 3D cinema and depth-based visual effects
- Advanced driver assistance stereo camera systems (Subaru EyeSight, Mobileye stereo variants)

## 4. Auto-Calibration (1 lecture)

**Content**
- Why calibration matters (recap intrinsic/extrinsic parameters from Module 1)
- Self-calibration using scene constraints without a calibration target
- Practical relevance vs classical checkerboard calibration

**Industry Illustrations**
- Multi-camera CCTV network auto-calibration for smart-city traffic analytics
- Smartphone AR apps calibrating camera parameters on-the-fly without a physical checkerboard

## 5. Image Segmentation: Region Growing, Edge-Based Approaches (1–2 lectures)

**Content**
- Region-growing algorithm: seed selection, homogeneity criteria, growth/stopping conditions
- Edge-based segmentation: linking detected edges (from Module 2) into closed boundaries

**Industry Illustrations**
- Medical image organ/tumor segmentation (region growing in CT/MRI analysis)
- Agricultural drone imagery — segmenting crop regions vs soil

## 6. Graph-Cut, Mean-Shift, MRFs, Texture Segmentation (3 lectures)

**Content**
- Graph-Cut segmentation: energy minimization formulation, min-cut/max-flow, GrabCut algorithm
- Mean-Shift segmentation: mode-seeking in feature space, cluster formation
- Markov Random Fields (MRFs) for segmentation: spatial context modeling, neighborhood potentials
- Texture-based segmentation using Module 2's texture/Gabor features

**Industry Illustrations**
- Photoshop/GIMP "magic wand" and background-removal tools — GrabCut-style graph cuts
- Satellite land-cover classification (forest/water/urban) using MRF-based segmentation
- E-commerce product photo background removal pipelines

## 7. Object Detection (1–2 lectures)

**Content**
- Classical detection pipeline: sliding window + feature descriptor + classifier (bridge from Module 2's SIFT/HOG)
- Overview of detection evaluation: IoU, precision-recall
- Brief forward-pointer to modern detectors (YOLO, Faster R-CNN) for context — not deep-dive, since this is a classical-CV module

**Industry Illustrations**
- Retail shelf-monitoring systems (detecting out-of-stock items)
- Industrial safety systems (detecting PPE compliance — helmets, vests on factory floor)

---

## Suggested Labs — Module 3

| # | Practical | Concepts Covered |
|---|-----------|-------------------|
| 1 | Estimate homography between two images using matched features + RANSAC; warp to bird's-eye view | Homography, DLT, RANSAC |
| 2 | Compute a disparity map from a stereo image pair | Stereopsis, epipolar geometry |
| 3 | Camera calibration using checkerboard images (intrinsic/extrinsic params) | Calibration |
| 4 | Region-growing and GrabCut segmentation on real-world images | Region growing, Graph-Cut |
| 5 | Mean-Shift segmentation and comparison with Graph-Cut on the same image | Mean-Shift, MRF |
| 6 | Basic sliding-window object detector using HOG + SVM (classical pipeline) | Object detection |

---
---

-e 
[← Back to index](../index.html)
