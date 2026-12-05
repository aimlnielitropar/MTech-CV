# Module 3: Depth Estimation, Multi-Camera Views & Segmentation
### Detailed Teaching Outline — M.Tech Computer Vision (DCSA250020)

**Maps to CO3** — *Analyze depth estimation, multi-view geometry, and segmentation techniques to perform object detection and 3D reconstruction.*

---

## Part I — Depth Estimation and Multi-Camera Views

## 1. Perspective Projection and Homography (2 lectures)

**Content**
- Recap of the pinhole model: P = K[R | t], projection of 3D points to pixels (links to Module 1)
- Planar homography: 8 degrees of freedom, when it applies (planar scenes, pure camera rotation)
- Applying homographies: warping, bird's-eye view, mosaicking

**Industry Illustrations**
- Automotive surround-view / parking assist: four fisheye cameras warped to a top-down view by homographies
- Sports broadcast overlays (first-down line, offside lines) — field-plane homography
- Document scanning and AR plane anchoring (ARKit/ARCore)

## 2. DLT and Rectification (2 lectures)

**Content**
- Direct Linear Transform: building the 2N×9 matrix A, solving Ah = 0 by SVD (smallest singular vector)
- Hartley normalization and why un-normalized DLT is numerically unstable
- DLT for camera projection matrix estimation (6-point algorithm, conceptual)
- Image rectification: warping a stereo pair so epipolar lines become horizontal scanlines

**Industry Illustrations**
- Stereo depth cameras (Intel RealSense, ZED, Luxonis OAK-D) ship factory-rectified stereo pairs
- Calibration tools in industrial metrology rely on DLT-based pose estimation

## 3. RANSAC (2 lectures)

**Content**
- Why least squares fails with outliers (bad feature matches)
- RANSAC loop: sample minimal set → fit model → count inliers → keep best → refit on inliers
- Iteration count N = log(1−p) / log(1−w^s); threshold choice; variants (MSAC, PROSAC, MAGSAC — mention)

**Industry Illustrations**
- Every SfM/SLAM system (COLMAP, ORB-SLAM, ARKit) uses RANSAC to reject mismatched features
- Panorama apps: RANSAC homography after SIFT/ORB matching
- Point-cloud plane fitting for floor/wall detection in robotics

## 4. The 3D Reconstruction Framework (2 lectures)

**Content**
- Pipeline: feature matching → fundamental/essential matrix → pose recovery → triangulation → bundle adjustment
- Projective vs metric reconstruction; scale ambiguity
- Triangulation (linear/DLT) and reprojection error

**Industry Illustrations**
- Photogrammetry for surveying and heritage digitization (Agisoft Metashape, COLMAP, RealityCapture)
- Phone-based 3D scanning (Polycam, Apple Object Capture)
- Warehouse and construction progress monitoring from drone imagery

## 5. Binocular Stereopsis: Camera and Epipolar Geometry (3 lectures)

**Content**
- Two-view geometry: baseline, epipoles, epipolar planes and lines
- Fundamental matrix F (rank 2, x'ᵀFx = 0, 8-point algorithm) vs essential matrix E = K'ᵀFK
- Stereo matching: block matching, SGM; disparity map; depth Z = fB/d; depth resolution vs baseline
- Occlusions, textureless regions, and failure modes

**Industry Illustrations**
- ADAS stereo cameras (Subaru EyeSight, Mobileye stereo) for obstacle distance
- Robot bin-picking and depalletizing with stereo depth
- Agricultural robots measuring crop height; 3D cinema depth grading

## 6. Auto-Calibration (1–2 lectures)

**Content**
- Target-based calibration (checkerboard, Zhang's method) recap vs target-free self-calibration
- Using scene constraints (vanishing points, absolute conic, Kruppa equations — conceptual) to recover intrinsics
- Lens distortion estimation and undistortion; reprojection error as quality metric

**Industry Illustrations**
- Smartphone AR initializing intrinsics on the fly
- Smart-city multi-camera networks auto-calibrated from traffic scenes
- Drone photogrammetry self-calibrating camera parameters during bundle adjustment

---

## Part II — Image Segmentation and Object Detection

## 7. Region Growing and Edge-Based Segmentation (2 lectures)

**Content**
- Region growing: seeds, homogeneity predicate, connectivity, stopping criteria; split-and-merge
- Edge-based segmentation: edge linking, closing gaps, contour filling, watershed (brief)
- Limitations: seed sensitivity, leakage, broken edges

**Industry Illustrations**
- CT/MRI organ and lesion segmentation (semi-automatic seed-based tools in 3D Slicer)
- Crop vs soil segmentation in drone imagery

## 8. Graph-Cut and GrabCut (2 lectures)

**Content**
- Segmentation as energy minimization: data term + smoothness term
- s–t graph, min-cut/max-flow equivalence
- GrabCut: bounding-box init, GMM colour models, iterative refinement

**Industry Illustrations**
- Background removal in e-commerce product photography and photo-editing apps
- Interactive medical segmentation tools

## 9. Mean-Shift and Markov Random Fields (2 lectures)

**Content**
- Mean-shift: kernel density estimation, mode seeking, bandwidth, no preset cluster count
- MRFs: labels as random variables, neighbourhood systems, Potts prior, MAP estimation via ICM / graph-cut / simulated annealing

**Industry Illustrations**
- Satellite land-cover classification with spatial smoothing (MRF/CRF post-processing)
- CRFs as post-processing in early deep semantic segmentation (DeepLab-CRF)
- Mean-shift tracking and clustering in video analytics

## 10. Texture Segmentation (1 lecture)

**Content**
- Texture features from Module 2 (Gabor banks, GLCM) as per-pixel descriptors
- Clustering feature vectors (k-means) + spatial smoothing → texture regions

**Industry Illustrations**
- Fabric and surface defect segmentation; terrain classification from aerial imagery

## 11. Object Detection (2 lectures)

**Content**
- Classical pipeline: sliding window + HOG/Haar features + SVM/AdaBoost classifier
- Non-maximum suppression, IoU, precision–recall, AP/mAP
- Forward pointer: R-CNN family, YOLO, SSD, DETR — why deep detectors displaced hand-crafted pipelines

**Industry Illustrations**
- PPE compliance detection on factory floors
- Retail shelf monitoring and out-of-stock detection
- Pedestrian detection in ADAS (HOG+SVM historically, CNN today)

---

## Suggested Labs — Module 3

| # | Practical | Concepts Covered |
|---|-----------|-------------------|
| 1 | Perspective projection of a 3D cube; DLT homography from scratch | Perspective, homography, DLT |
| 2 | RANSAC homography from scratch vs naive least squares; panorama warp | RANSAC |
| 3 | Fundamental matrix, epipolar lines, rectification, disparity map and depth | Epipolar geometry, stereopsis |
| 4 | Essential matrix, pose recovery, triangulation to a sparse 3D point cloud | 3D reconstruction framework |
| 5 | Checkerboard calibration, reprojection error, undistortion | Calibration / auto-calibration |
| 6 | Region growing and edge-based segmentation | Region growing, edge-based |
| 7 | GrabCut and mean-shift segmentation | Graph-cut, mean-shift |
| 8 | MRF (ICM) segmentation and Gabor texture segmentation | MRF, texture segmentation |
| 9 | HOG+SVM people detection, IoU and NMS from scratch | Object detection |

Below, **Practical 1** and **Practical 2** together cover the *complete* module.

---
---

## Practical 1 (Google Colab): Multi-View Geometry, RANSAC, Stereo Depth & Calibration

**Covers:** perspective → DLT homography → RANSAC → epipolar geometry and rectification → disparity/depth → triangulation → camera calibration

```python
# ============================================================
# CV Module 3 - Practical 1
# Multi-view geometry: Homography, DLT, RANSAC, Stereo, Triangulation, Calibration
# Run on Google Colab
# ============================================================

!pip install opencv-python-headless matplotlib numpy -q

import cv2, os, urllib.request
import numpy as np
import matplotlib.pyplot as plt
from google.colab import files

def fetch(url, name):
    if not os.path.exists(name):
        urllib.request.urlretrieve(url, name)
    return name

def show(images, titles, figsize=(16,5)):
    plt.figure(figsize=figsize)
    for i, (im, t) in enumerate(zip(images, titles)):
        plt.subplot(1, len(images), i+1)
        plt.imshow(im, cmap='gray' if im.ndim == 2 else None)
        plt.title(t); plt.axis('off')
    plt.tight_layout(); plt.show()

# ============================================================
# PART A: Perspective projection of a 3D cube, x = K [R|t] X
# ============================================================
K = np.array([[800, 0, 320], [0, 800, 240], [0, 0, 1]], dtype=float)
R = cv2.Rodrigues(np.array([0.2, 0.4, 0.0]))[0]
t = np.array([[-0.5], [-0.5], [5.0]])
P = K @ np.hstack([R, t])

cube = np.array([[x, y, z] for x in (0, 1) for y in (0, 1) for z in (0, 1)], dtype=float)
xh = (P @ np.hstack([cube, np.ones((8, 1))]).T).T
xy = xh[:, :2] / xh[:, 2:3]

plt.figure(figsize=(5, 5))
for i in range(8):
    for j in range(i + 1, 8):
        if np.sum(cube[i] != cube[j]) == 1:           # cube edge
            plt.plot([xy[i, 0], xy[j, 0]], [xy[i, 1], xy[j, 1]], 'b-')
plt.scatter(xy[:, 0], xy[:, 1], c='r')
plt.gca().invert_yaxis(); plt.axis('equal'); plt.title("Perspective projection of a cube")
plt.show()

# ============================================================
# PART B: Homography by DLT (with Hartley normalization), from scratch
# ============================================================
def normalize_pts(pts):
    c = pts.mean(axis=0)
    s = np.sqrt(2) / np.mean(np.linalg.norm(pts - c, axis=1))
    T = np.array([[s, 0, -s * c[0]], [0, s, -s * c[1]], [0, 0, 1]])
    ph = np.hstack([pts, np.ones((len(pts), 1))])
    return (T @ ph.T).T[:, :2], T

def dlt_homography(src, dst):
    s, Ts = normalize_pts(src)
    d, Td = normalize_pts(dst)
    A = []
    for (x, y), (u, v) in zip(s, d):
        A.append([-x, -y, -1, 0, 0, 0, u * x, u * y, u])
        A.append([0, 0, 0, -x, -y, -1, v * x, v * y, v])
    _, _, Vt = np.linalg.svd(np.array(A))          # smallest singular vector solves Ah = 0
    Hn = Vt[-1].reshape(3, 3)
    H = np.linalg.inv(Td) @ Hn @ Ts
    return H / H[2, 2]

H_true = np.array([[0.9, 0.1, 20], [-0.05, 0.95, 10], [0.0003, 0.0002, 1.0]])
src4 = np.array([[0, 0], [300, 0], [300, 200], [0, 200]], dtype=float)
dst4 = cv2.perspectiveTransform(src4.reshape(-1, 1, 2), H_true).reshape(-1, 2)

H_dlt = dlt_homography(src4, dst4)
print("True H:\n", np.round(H_true, 5))
print("DLT H (4 points):\n", np.round(H_dlt, 5))
print("Max abs error:", np.abs(H_true - H_dlt).max())

# ============================================================
# PART C: RANSAC from scratch vs naive least squares (with 40% outliers)
# ============================================================
uploaded = files.upload()
img_path = list(uploaded.keys())[0]
gray = cv2.cvtColor(cv2.imread(img_path), cv2.COLOR_BGR2GRAY)
h, w = gray.shape
gray2 = cv2.warpPerspective(gray, H_true, (w, h))

sift = cv2.SIFT_create()
k1, d1 = sift.detectAndCompute(gray, None)
k2, d2 = sift.detectAndCompute(gray2, None)
matches = cv2.BFMatcher().knnMatch(d1, d2, k=2)
good = [m for m, n in matches if m.distance < 0.75 * n.distance]
pts1 = np.float64([k1[m.queryIdx].pt for m in good])
pts2 = np.float64([k2[m.trainIdx].pt for m in good])

n_out = int(0.4 * len(pts1))
out_idx = np.random.choice(len(pts1), n_out, replace=False)
pts2_noisy = pts2.copy()
pts2_noisy[out_idx] += np.random.uniform(-150, 150, (n_out, 2))
print(f"\nMatches: {len(pts1)}, injected outliers: {n_out}")

def ransac_homography(src, dst, iters=1000, thr=3.0):
    best_inl = np.zeros(len(src), bool)
    for _ in range(iters):
        idx = np.random.choice(len(src), 4, replace=False)
        try:
            H = dlt_homography(src[idx], dst[idx])
        except np.linalg.LinAlgError:
            continue
        proj = cv2.perspectiveTransform(src.reshape(-1, 1, 2), H).reshape(-1, 2)
        inl = np.linalg.norm(proj - dst, axis=1) < thr
        if inl.sum() > best_inl.sum():
            best_inl = inl
    return dlt_homography(src[best_inl], dst[best_inl]), best_inl

H_naive = dlt_homography(pts1, pts2_noisy)               # least squares over ALL points
H_ransac, inliers = ransac_homography(pts1, pts2_noisy)

def mean_corner_error(H):
    corners = np.array([[0, 0], [w, 0], [w, h], [0, h]], dtype=float).reshape(-1, 1, 2)
    a = cv2.perspectiveTransform(corners, H).reshape(-1, 2)
    b = cv2.perspectiveTransform(corners, H_true).reshape(-1, 2)
    return np.linalg.norm(a - b, axis=1).mean()

print(f"Corner error, naive least squares: {mean_corner_error(H_naive):.2f} px")
print(f"Corner error, RANSAC:              {mean_corner_error(H_ransac):.2f} px")
print(f"RANSAC inliers kept: {inliers.sum()} / {len(inliers)}")

wr = 0.6; p = 0.99; s = 4
print(f"Iterations needed for 99% confidence at inlier ratio {wr}: "
      f"{int(np.ceil(np.log(1 - p) / np.log(1 - wr ** s)))}")

warped = cv2.warpPerspective(gray, H_ransac, (w, h))
show([gray, gray2, warped], ["Image 1", "Image 2 (true warp)", "Image 1 warped by RANSAC H"])

# ============================================================
# PART D: Epipolar geometry, fundamental matrix, rectification
# ============================================================
base = "https://raw.githubusercontent.com/opencv/opencv_extra/master/testdata/gpu/stereobm/"
L = cv2.imread(fetch(base + "aloe-L.png", "aloe-L.png"), cv2.IMREAD_GRAYSCALE)
Rr = cv2.imread(fetch(base + "aloe-R.png", "aloe-R.png"), cv2.IMREAD_GRAYSCALE)

kl, dl = sift.detectAndCompute(L, None)
kr, dr = sift.detectAndCompute(Rr, None)
mm = cv2.BFMatcher().knnMatch(dl, dr, k=2)
gm = [m for m, n in mm if m.distance < 0.7 * n.distance]
pl = np.float32([kl[m.queryIdx].pt for m in gm])
pr = np.float32([kr[m.trainIdx].pt for m in gm])

F, mask = cv2.findFundamentalMat(pl, pr, cv2.FM_RANSAC, 1.0, 0.99)
pl_in, pr_in = pl[mask.ravel() == 1], pr[mask.ravel() == 1]
print(f"\nFundamental matrix inliers: {len(pl_in)} / {len(pl)}, rank(F) = {np.linalg.matrix_rank(F)}")

def draw_epilines(img1, img2, lines, p1, p2):
    c = img1.shape[1]
    a = cv2.cvtColor(img1, cv2.COLOR_GRAY2BGR)
    b = cv2.cvtColor(img2, cv2.COLOR_GRAY2BGR)
    for r, q1, q2 in zip(lines, p1, p2):
        color = tuple(int(v) for v in np.random.randint(0, 255, 3))
        b = cv2.line(b, (0, int(-r[2] / r[1])), (c, int(-(r[2] + r[0] * c) / r[1])), color, 1)
        a = cv2.circle(a, (int(q1[0]), int(q1[1])), 5, color, -1)
        b = cv2.circle(b, (int(q2[0]), int(q2[1])), 5, color, -1)
    return a, b

sel = np.random.choice(len(pl_in), 12, replace=False)
lines_r = cv2.computeCorrespondEpilines(pl_in[sel].reshape(-1, 1, 2), 1, F).reshape(-1, 3)
a, b = draw_epilines(L, Rr, lines_r, pl_in[sel], pr_in[sel])
show([cv2.cvtColor(a, cv2.COLOR_BGR2RGB), cv2.cvtColor(b, cv2.COLOR_BGR2RGB)],
     ["Left: chosen points", "Right: epipolar lines (match lies on the line)"], figsize=(16, 6))

hL, wL = L.shape
_, H1, H2 = cv2.stereoRectifyUncalibrated(pl_in, pr_in, F, (wL, hL))
rectL = cv2.warpPerspective(L, H1, (wL, hL))
rectR = cv2.warpPerspective(Rr, H2, (wL, hL))
show([rectL, rectR], ["Rectified left", "Rectified right (epipolar lines now horizontal)"])

# ============================================================
# PART E: Disparity map and depth, Z = f * B / d
# ============================================================
sgbm = cv2.StereoSGBM_create(minDisparity=0, numDisparities=96, blockSize=5,
                              P1=8 * 25, P2=32 * 25, uniquenessRatio=10,
                              speckleWindowSize=100, speckleRange=2)
disp = sgbm.compute(L, Rr).astype(np.float32) / 16.0       # SGBM returns fixed-point x16

f_px, baseline_m = 600.0, 0.10                              # ASSUMED camera values for demo
depth = np.where(disp > 1, f_px * baseline_m / disp, 0)

show([L, disp, np.clip(depth, 0, 5)],
     ["Left image", "Disparity (bright = near)", "Depth in metres (assumed f=600px, B=10cm)"])
print("Depth resolution worsens with distance: dZ ~ Z^2 / (f*B) * d_disparity_error.")

# ============================================================
# PART F: Essential matrix, pose recovery, triangulation (3D reconstruction)
# ============================================================
Kg = np.array([[wL, 0, wL / 2], [0, wL, hL / 2], [0, 0, 1]], dtype=float)   # guessed intrinsics
E, maskE = cv2.findEssentialMat(pl, pr, Kg, cv2.RANSAC, 0.999, 1.0)
_, Rm, tm, maskP = cv2.recoverPose(E, pl, pr, Kg)
print("\nRecovered rotation:\n", np.round(Rm, 3))
print("Recovered translation direction (scale unknown):", np.round(tm.ravel(), 3))

P1 = Kg @ np.hstack([np.eye(3), np.zeros((3, 1))])
P2 = Kg @ np.hstack([Rm, tm])
sel_in = maskP.ravel() > 0
X = cv2.triangulatePoints(P1, P2, pl[sel_in].T.astype(float), pr[sel_in].T.astype(float))
X = (X[:3] / X[3]).T
X = X[(X[:, 2] > 0) & (X[:, 2] < np.percentile(X[:, 2], 95))]

fig = plt.figure(figsize=(7, 6))
ax = fig.add_subplot(111, projection='3d')
ax.scatter(X[:, 0], X[:, 2], -X[:, 1], s=3)
ax.set_title(f"Sparse 3D reconstruction ({len(X)} points, up to unknown scale)")
plt.show()

# ============================================================
# PART G: Camera calibration with a checkerboard (Zhang's method)
# ============================================================
cal_base = "https://raw.githubusercontent.com/opencv/opencv/4.x/samples/data/"
pattern = (9, 6)
objp = np.zeros((pattern[0] * pattern[1], 3), np.float32)
objp[:, :2] = np.mgrid[0:pattern[0], 0:pattern[1]].T.reshape(-1, 2)

obj_points, img_points, img_size = [], [], None
for i in range(1, 15):
    name = f"left{i:02d}.jpg"
    try:
        im = cv2.imread(fetch(cal_base + name, name), cv2.IMREAD_GRAYSCALE)
    except Exception:
        continue
    if im is None:
        continue
    ok, corners = cv2.findChessboardCorners(im, pattern)
    if ok:
        corners = cv2.cornerSubPix(im, corners, (11, 11), (-1, -1),
                                   (cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER, 30, 0.001))
        obj_points.append(objp); img_points.append(corners); img_size = im.shape[::-1]

print(f"\nCheckerboard found in {len(obj_points)} images")
rms, Kc, dist, rvecs, tvecs = cv2.calibrateCamera(obj_points, img_points, img_size, None, None)
print("RMS reprojection error (px):", round(rms, 4))
print("Camera matrix K:\n", np.round(Kc, 2))
print("Distortion coefficients:", np.round(dist.ravel(), 4))

test = cv2.imread("left01.jpg")
show([cv2.cvtColor(test, cv2.COLOR_BGR2RGB),
      cv2.cvtColor(cv2.undistort(test, Kc, dist), cv2.COLOR_BGR2RGB)],
     ["Original", "Undistorted"])

print("\nAuto-calibration note: with no target, intrinsics can still be recovered from")
print("vanishing points, the absolute conic, or via bundle adjustment with the focal length")
print("as a free parameter -- this is how SfM tools self-calibrate drone cameras.")
```

---

## Practical 2 (Google Colab): Segmentation (Region Growing, Edges, GrabCut, Mean-Shift, MRF, Texture) & Object Detection

**Covers:** region growing → edge-based segmentation → graph-cut (GrabCut) → mean-shift → MRF (ICM) → texture segmentation → HOG+SVM detection, IoU and NMS

```python
# ============================================================
# CV Module 3 - Practical 2
# Segmentation and Object Detection
# Run on Google Colab
# ============================================================

!pip install opencv-python-headless matplotlib numpy scikit-learn -q

import cv2
import numpy as np
import matplotlib.pyplot as plt
from sklearn.cluster import KMeans, MeanShift, estimate_bandwidth
from google.colab import files

uploaded = files.upload()
img_path = list(uploaded.keys())[0]
img_bgr = cv2.imread(img_path)
scale = 400.0 / max(img_bgr.shape[:2])
if scale < 1:
    img_bgr = cv2.resize(img_bgr, None, fx=scale, fy=scale)
img_rgb = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB)
gray = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2GRAY)
h, w = gray.shape

def show(images, titles, figsize=(16, 5)):
    plt.figure(figsize=figsize)
    for i, (im, t) in enumerate(zip(images, titles)):
        plt.subplot(1, len(images), i + 1)
        plt.imshow(im, cmap='gray' if im.ndim == 2 else None)
        plt.title(t); plt.axis('off')
    plt.tight_layout(); plt.show()

# ============================================================
# PART A: Region growing from a seed (running-mean homogeneity predicate)
# ============================================================
def region_growing(img, seed, thresh=12):
    hh, ww = img.shape
    seg = np.zeros((hh, ww), np.uint8)
    stack = [seed]
    total, count = float(img[seed[1], seed[0]]), 1
    seg[seed[1], seed[0]] = 1
    while stack:
        x, y = stack.pop()
        for dx, dy in [(1, 0), (-1, 0), (0, 1), (0, -1), (1, 1), (-1, -1), (1, -1), (-1, 1)]:
            nx, ny = x + dx, y + dy
            if 0 <= nx < ww and 0 <= ny < hh and not seg[ny, nx]:
                if abs(float(img[ny, nx]) - total / count) < thresh:
                    seg[ny, nx] = 1
                    total += float(img[ny, nx]); count += 1
                    stack.append((nx, ny))
    return seg

seed = (w // 2, h // 2)
blur = cv2.GaussianBlur(gray, (5, 5), 0)
seg_low = region_growing(blur, seed, thresh=8)
seg_high = region_growing(blur, seed, thresh=25)
show([img_rgb, seg_low, seg_high],
     ["Original (seed at centre)", "Region growing, thresh=8", "Region growing, thresh=25 (leaks)"])

# ============================================================
# PART B: Edge-based segmentation (Canny -> close gaps -> fill contours)
# ============================================================
edges = cv2.Canny(blur, 50, 150)
closed = cv2.morphologyEx(edges, cv2.MORPH_CLOSE, cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (7, 7)))
contours, _ = cv2.findContours(closed, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
filled = np.zeros_like(gray)
big = [c for c in contours if cv2.contourArea(c) > 0.01 * h * w]
cv2.drawContours(filled, big, -1, 255, thickness=cv2.FILLED)
show([edges, closed, filled], ["Canny edges", "After closing gaps", "Filled large contours"])

# ============================================================
# PART C: Graph-cut segmentation with GrabCut
# ============================================================
mask = np.zeros(gray.shape, np.uint8)
bgd, fgd = np.zeros((1, 65), np.float64), np.zeros((1, 65), np.float64)
rect = (int(w * 0.05), int(h * 0.05), int(w * 0.9), int(h * 0.9))
cv2.grabCut(img_bgr, mask, rect, bgd, fgd, 5, cv2.GC_INIT_WITH_RECT)
fg = np.where((mask == 1) | (mask == 3), 1, 0).astype(np.uint8)
show([img_rgb, img_rgb * fg[:, :, None]], ["Original (init rectangle = 90% of image)", "GrabCut foreground"])
print("GrabCut = iterated min-cut on a graph whose data term comes from GMM colour models.")

# ============================================================
# PART D: Mean-shift segmentation (no preset number of clusters)
# ============================================================
ms_cv = cv2.pyrMeanShiftFiltering(img_bgr, sp=20, sr=40)

small = cv2.resize(img_rgb, (80, max(1, int(80 * h / w))))
yy, xx = np.mgrid[0:small.shape[0], 0:small.shape[1]]
feats = np.hstack([small.reshape(-1, 3).astype(float), 0.5 * np.c_[xx.ravel(), yy.ravel()]])
bw = estimate_bandwidth(feats, quantile=0.1, n_samples=500)
ms = MeanShift(bandwidth=bw, bin_seeding=True).fit(feats)
print(f"\nMean-shift found {len(np.unique(ms.labels_))} modes automatically (bandwidth={bw:.1f})")
centers = ms.cluster_centers_[:, :3].astype(np.uint8)
ms_img = centers[ms.labels_].reshape(small.shape)
show([img_rgb, cv2.cvtColor(ms_cv, cv2.COLOR_BGR2RGB), ms_img],
     ["Original", "OpenCV mean-shift filtering", "sklearn mean-shift (colour + position)"])

# ============================================================
# PART E: Markov Random Field segmentation using ICM (Potts prior)
# ============================================================
sm = cv2.resize(gray, (100, 100)).astype(np.float32)
Hs, Ws = sm.shape
Kcls = 3
km = KMeans(Kcls, n_init=5, random_state=0).fit(sm.reshape(-1, 1))
labels = km.labels_.reshape(sm.shape).copy()
init_labels = labels.copy()
mu = km.cluster_centers_.flatten()
var = np.array([sm[labels == k].var() + 1e-3 for k in range(Kcls)])
beta = 2.0                                   # smoothness weight of the Potts prior

for it in range(6):
    changed = 0
    for y in range(Hs):
        for x in range(Ws):
            nbrs = []
            if y > 0: nbrs.append(labels[y - 1, x])
            if y < Hs - 1: nbrs.append(labels[y + 1, x])
            if x > 0: nbrs.append(labels[y, x - 1])
            if x < Ws - 1: nbrs.append(labels[y, x + 1])
            energies = [(sm[y, x] - mu[k]) ** 2 / (2 * var[k]) + 0.5 * np.log(var[k])
                        + beta * sum(1 for n in nbrs if n != k) for k in range(Kcls)]
            best = int(np.argmin(energies))
            if best != labels[y, x]:
                labels[y, x] = best; changed += 1
    print(f"ICM iteration {it + 1}: {changed} pixels changed")
    if changed == 0:
        break

show([sm, init_labels, labels], ["Input (100x100)", "k-means labels (no spatial prior)", "MRF / ICM labels (smooth)"])

# ============================================================
# PART F: Texture segmentation (Gabor feature bank + k-means)
# ============================================================
gf = gray.astype(np.float32)
responses = []
for theta in np.arange(0, np.pi, np.pi / 4):
    for lambd in (6, 12):
        kern = cv2.getGaborKernel((31, 31), 4.0, theta, lambd, 0.5)
        r = np.abs(cv2.filter2D(gf, cv2.CV_32F, kern))
        responses.append(cv2.GaussianBlur(r, (0, 0), 8))
feat = np.stack(responses, axis=-1).reshape(-1, len(responses))
feat = (feat - feat.mean(0)) / (feat.std(0) + 1e-6)
tex_labels = KMeans(3, n_init=3, random_state=0).fit_predict(feat).reshape(h, w)
show([img_rgb, tex_labels], ["Original", "Texture segmentation (Gabor features + k-means)"])

# ============================================================
# PART G: Object detection -- HOG + SVM, IoU and Non-Maximum Suppression
# ============================================================
hog = cv2.HOGDescriptor()
hog.setSVMDetector(cv2.HOGDescriptor_getDefaultPeopleDetector())
rects, weights = hog.detectMultiScale(img_bgr, winStride=(8, 8), padding=(8, 8), scale=1.05)
det_img = img_rgb.copy()
for (x, y, bw_, bh_) in rects:
    cv2.rectangle(det_img, (x, y), (x + bw_, y + bh_), (0, 255, 0), 2)
show([det_img], [f"HOG+SVM people detector: {len(rects)} raw detections (upload a street/pedestrian image)"])

def iou(a, b):
    ax2, ay2, bx2, by2 = a[0] + a[2], a[1] + a[3], b[0] + b[2], b[1] + b[3]
    iw = max(0, min(ax2, bx2) - max(a[0], b[0]))
    ih = max(0, min(ay2, by2) - max(a[1], b[1]))
    inter = iw * ih
    return inter / (a[2] * a[3] + b[2] * b[3] - inter + 1e-9)

def nms(boxes, scores, thr=0.4):
    order = list(np.argsort(scores)[::-1])
    keep = []
    while order:
        i = order.pop(0)
        keep.append(i)
        order = [j for j in order if iou(boxes[i], boxes[j]) < thr]
    return keep

demo_boxes = [(50, 50, 100, 200), (55, 60, 100, 190), (300, 80, 90, 180), (310, 85, 95, 175)]
demo_scores = [0.9, 0.7, 0.8, 0.6]
print("\nIoU of first two boxes:", round(iou(demo_boxes[0], demo_boxes[1]), 3))
print("Boxes kept after NMS (indices):", nms(demo_boxes, demo_scores))
print("\nDiscussion: HOG+SVM + sliding window was state of the art ~2005-2012; CNN detectors")
print("(Faster R-CNN, YOLO, DETR) replaced hand-crafted features but still use IoU, NMS and mAP.")
```

---

## Assessment Ideas Tied to Module 3

- **Quiz:** Given a pair of images and a set of matches containing outliers, explain why RANSAC beats least squares and how many iterations are needed.
- **Mini-assignment:** Stereo-based parcel dimensioning and segmentation pipeline (see the quiz/assignment file).
- **Viva question bank:** "Why does F have rank 2?", "Why is depth error quadratic in distance?", "What is the energy function minimized by GrabCut?", "Why does mean-shift need no cluster count but does need a bandwidth?"
