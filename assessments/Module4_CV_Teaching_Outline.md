# Module 4: Motion Analysis
### Detailed Teaching Outline — M.Tech Computer Vision (DCSA250020)

**Maps to CO4** — *Evaluate motion analysis approaches including optical flow, spatio-temporal modeling, and background subtraction for dynamic scene interpretation.*

---

## 1. Optical Flow (3 lectures)

**Content**
- Motion field vs optical flow (they are not the same: the barber-pole illusion, uniform surfaces under moving light)
- Brightness constancy assumption and the optical flow constraint equation: Ix·u + Iy·v + It = 0
- The aperture problem: one equation, two unknowns; only the normal component of flow is observable at an edge
- **Lucas–Kanade** (local, least squares over a window): the 2×2 normal equations, invertibility via the eigenvalues of the structure matrix, why corners track well and edges do not
- **Horn–Schunck** (global, variational): data term + smoothness term, iterative Jacobi-style update, effect of the regularization weight α
- Coarse-to-fine (pyramidal) estimation for large motions; modern dense methods (Farneback, DIS, deep: FlowNet, RAFT) — forward pointer
- Visualising flow (HSV colour wheel: hue = direction, saturation/value = magnitude); evaluating flow (endpoint error)

**Industry Illustrations**
- Frame interpolation and "super slo-mo" in smartphones and video editors (flow-guided warping)
- Video stabilization and rolling-shutter correction in consumer cameras
- Sports broadcast analytics: player and ball motion estimation for overlays
- Driver monitoring and ADAS: ego-motion and moving-obstacle cues; optical-flow sensors for drone hovering (PX4Flow)

## 2. KLT (Kanade–Lucas–Tomasi) Tracking (2 lectures)

**Content**
- Good features to track (Shi–Tomasi: minimum eigenvalue of the structure matrix) — direct link back to Harris corners in Module 2
- Iterative, pyramidal LK tracking of sparse points across frames; window size and pyramid depth trade-offs
- Failure handling: forward–backward error check, drift, occlusion, re-detection of lost features
- Affine consistency checks and track quality metrics (survival rate, track length)

**Industry Illustrations**
- Visual odometry and SLAM front-ends (feature tracking between keyframes)
- Auto-follow subject tracking in drone cinematography
- Motion capture and VFX match-moving (point tracking in post-production)

## 3. Spatio-Temporal Analysis (2 lectures)

**Content**
- Video as a 3D volume I(x, y, t); XT and YT slices: a moving point traces a slanted line whose slope is its velocity; stationary background gives vertical lines
- Spatio-temporal filtering: Gaussian derivatives in x, y and t; motion energy (Adelson–Bergen model, conceptual)
- Motion History Images (MHI) and Motion Energy Images for action description
- Spatio-temporal interest points (Harris-3D, conceptual) and the path to action recognition (dense trajectories → 3D CNNs / video transformers, forward pointer)

**Industry Illustrations**
- Gesture interfaces (gaming, smart TV) and fall detection for elder-care cameras
- Conveyor-belt speed estimation and anomaly detection in manufacturing
- Sports and surveillance action recognition

## 4. Background Subtraction and Modeling (3 lectures)

**Content**
- Pipeline: model the background → compare each frame → threshold → clean up (morphology, connected components)
- Frame differencing (and its failures: ghosts, holes inside uniform objects, stopped objects vanish)
- Static background / median model; running average (learning rate α, selective update)
- Per-pixel Gaussian model; **Gaussian Mixture Models** (Stauffer–Grimson, MOG2) for multimodal backgrounds (waving trees, water, flickering screens); KNN-based models
- Challenges: shadows, sudden and gradual illumination change, camouflage, bootstrapping with foreground present at start, camera jitter
- Evaluation: precision/recall/F-measure against ground-truth masks (e.g. CDnet benchmark)

**Industry Illustrations**
- CCTV intrusion and perimeter detection; smart-city traffic counting (vehicle counting by line crossing)
- Retail footfall and queue-length analytics
- Wildlife camera traps and motion-triggered recording; privacy-preserving occupancy sensing

## 5. Dynamic Stereo (1–2 lectures)

**Content**
- Combining stereo (spatial baseline) with motion (temporal baseline): estimating depth and 3D motion over time
- Scene flow: the 3D motion field; computing it from disparity at t and t+1 plus optical flow of the reference image
- Temporal consistency to stabilise disparity; time-to-contact from expansion (Z/ΔZ) — conceptual
- Error sources: disparity error grows with distance, flow errors on textureless regions, synchronisation between cameras

**Industry Illustrations**
- ADAS and autonomous driving: detecting moving obstacles and estimating their relative speed (6D-Vision, Daimler/Mercedes stereo systems)
- Robot navigation and collision avoidance in warehouses
- Depth + motion capture pipelines in VFX and sports biomechanics

## 6. Motion Parameter Estimation (2 lectures)

**Content**
- Global (camera/ego) motion vs local (object) motion
- Parametric motion models: translation (2), similarity (4), affine (6), projective (8) — fitting to flow fields by least squares
- Robust estimation: feature tracks + RANSAC (estimateAffinePartial2D) so independently moving objects are rejected as outliers (links to Module 3)
- Video stabilization pipeline: estimate inter-frame motion → accumulate trajectory → smooth → warp
- Motion segmentation: residual after global-motion compensation reveals moving objects

**Industry Illustrations**
- Digital/electronic image stabilization in phones, action cameras, and drones (EIS)
- Moving-object detection from pole-mounted or drone cameras after compensating wind shake and ego-motion
- Visual odometry and drone flight-path estimation

---

## Suggested Labs — Module 4

| # | Practical | Concepts Covered |
|---|-----------|-------------------|
| 1 | Lucas–Kanade and Horn–Schunck from scratch; compare with Farneback using endpoint error on known motion | Optical flow |
| 2 | Aperture problem demo: eigenvalue (cornerness) map of the LK normal equations | Optical flow, KLT link |
| 3 | KLT tracker with forward–backward check and re-detection; track statistics | KLT |
| 4 | XT slice, spatio-temporal velocity estimation, motion energy, Motion History Image | Spatio-temporal analysis |
| 5 | Frame differencing vs median vs running average vs per-pixel Gaussian vs MOG2 vs KNN | Background subtraction |
| 6 | Illumination-change stress test; connected-component object extraction and counting | Background modeling |
| 7 | Synthetic stereo sequence: disparity at t and t+1 + flow → 3D velocity of a moving object | Dynamic stereo |
| 8 | Affine motion fit to flow; RANSAC-based global motion; video stabilization | Motion parameter estimation |

Below, **Practical 1** and **Practical 2** together cover the *complete* module.

---
---

## Practical 1 (Google Colab): Optical Flow, KLT Tracking & Spatio-Temporal Analysis

**Covers:** brightness constancy and the aperture problem → Lucas–Kanade and Horn–Schunck from scratch → Farneback → endpoint-error evaluation → KLT tracking → XT slices, motion energy and Motion History Images

```python
# ============================================================
# CV Module 4 - Practical 1
# Optical Flow, KLT Tracking, Spatio-Temporal Analysis
# Run on Google Colab
# ============================================================

!pip install opencv-python-headless matplotlib numpy scipy -q

import cv2, os, urllib.request
import numpy as np
import matplotlib.pyplot as plt
from scipy.ndimage import gaussian_filter

def fetch(url, name):
    if not os.path.exists(name):
        urllib.request.urlretrieve(url, name)
    return name

def read_frames(path, max_frames=60, width=320):
    cap = cv2.VideoCapture(path)
    out = []
    while len(out) < max_frames:
        ok, f = cap.read()
        if not ok:
            break
        out.append(cv2.resize(f, None, fx=width / f.shape[1], fy=width / f.shape[1]))
    cap.release()
    return out

def show(images, titles, figsize=(16, 5)):
    plt.figure(figsize=figsize)
    for i, (im, t) in enumerate(zip(images, titles)):
        plt.subplot(1, len(images), i + 1)
        plt.imshow(im, cmap='gray' if im.ndim == 2 else None)
        plt.title(t); plt.axis('off')
    plt.tight_layout(); plt.show()

def flow_to_color(flow):
    mag, ang = cv2.cartToPolar(flow[..., 0], flow[..., 1])
    hsv = np.zeros((*flow.shape[:2], 3), np.uint8)
    hsv[..., 0] = ang * 180 / np.pi / 2
    hsv[..., 1] = 255
    hsv[..., 2] = cv2.normalize(mag, None, 0, 255, cv2.NORM_MINMAX)
    return cv2.cvtColor(hsv, cv2.COLOR_HSV2RGB)

# --- Load a short traffic video (OpenCV sample). To use your own, upload it instead: ---
# from google.colab import files; up = files.upload(); video_path = list(up.keys())[0]
VIDEO_URL = "https://raw.githubusercontent.com/opencv/opencv/4.x/samples/data/slow_traffic_small.mp4"
video_path = fetch(VIDEO_URL, "traffic.mp4")
frames = read_frames(video_path, max_frames=60, width=320)
grays = [cv2.cvtColor(f, cv2.COLOR_BGR2GRAY) for f in frames]
print("Frames loaded:", len(frames), "| frame shape:", frames[0].shape)
show([cv2.cvtColor(frames[0], cv2.COLOR_BGR2RGB), cv2.cvtColor(frames[20], cv2.COLOR_BGR2RGB)],
     ["Frame 0", "Frame 20"])

# ============================================================
# PART A: Lucas-Kanade (dense, from scratch) and the aperture problem
# Solves  [sum Ix^2  sum IxIy ; sum IxIy  sum Iy^2] [u v]^T = -[sum IxIt ; sum IyIt]  per window
# ============================================================
def spatial_temporal_derivs(I1, I2, sigma=1.5):
    I1 = cv2.GaussianBlur(I1.astype(np.float32), (0, 0), sigma)
    I2 = cv2.GaussianBlur(I2.astype(np.float32), (0, 0), sigma)
    Ix = cv2.Sobel(I1, cv2.CV_32F, 1, 0, ksize=3) / 8.0
    Iy = cv2.Sobel(I1, cv2.CV_32F, 0, 1, ksize=3) / 8.0
    return Ix, Iy, I2 - I1

def lucas_kanade_dense(I1, I2, win=15, min_eig_frac=0.05):
    Ix, Iy, It = spatial_temporal_derivs(I1, I2)
    s = lambda a: cv2.boxFilter(a, -1, (win, win))
    a, b, c = s(Ix * Ix), s(Ix * Iy), s(Iy * Iy)
    d, e = s(Ix * It), s(Iy * It)
    det = a * c - b * b
    lam_min = 0.5 * (a + c - np.sqrt((a - c) ** 2 + 4 * b * b))      # smaller eigenvalue
    u = (-c * d + b * e) / (det + 1e-6)
    v = (b * d - a * e) / (det + 1e-6)
    valid = lam_min > min_eig_frac * lam_min.max()
    flow = np.stack([u, v], axis=-1)
    flow[~valid] = 0
    return flow, valid, lam_min

g0, g1 = grays[10], grays[12]
flow_lk, valid_lk, lam_min = lucas_kanade_dense(g0, g1)
show([g0, lam_min, valid_lk.astype(np.uint8) * 255],
     ["Frame 10", "Smaller eigenvalue of LK matrix", "Pixels where LK is well-conditioned"])
print("Aperture problem: on straight edges one eigenvalue is ~0 (flow along the edge is")
print("unobservable); only corner-like / textured pixels (both eigenvalues large) give reliable flow.")
print("These are exactly the Shi-Tomasi 'good features to track' used by KLT in Part C.")

# ============================================================
# PART B: Horn-Schunck (global smoothness, from scratch), Farneback, and endpoint-error test
# ============================================================
def horn_schunck(I1, I2, alpha=15.0, iters=150):
    Ix, Iy, It = spatial_temporal_derivs(I1, I2, sigma=1.0)
    u = np.zeros_like(Ix); v = np.zeros_like(Ix)
    avg_k = np.array([[1/12, 1/6, 1/12], [1/6, 0, 1/6], [1/12, 1/6, 1/12]], np.float32)
    for _ in range(iters):
        ub = cv2.filter2D(u, -1, avg_k); vb = cv2.filter2D(v, -1, avg_k)
        num = Ix * ub + Iy * vb + It
        den = alpha ** 2 + Ix ** 2 + Iy ** 2
        u = ub - Ix * num / den
        v = vb - Iy * num / den
    return np.stack([u, v], axis=-1)

def farneback(I1, I2):
    return cv2.calcOpticalFlowFarneback(I1, I2, None, 0.5, 4, 15, 3, 5, 1.2, 0)

# Known ground truth: translate frame 10 by (u, v) = (1.5, 1.0) pixels
true_u, true_v = 1.5, 1.0
M = np.float32([[1, 0, true_u], [0, 1, true_v]])
I_a = grays[10]
I_b = cv2.warpAffine(I_a, M, (I_a.shape[1], I_a.shape[0]), flags=cv2.INTER_LINEAR, borderMode=cv2.BORDER_REFLECT)

def endpoint_error(flow, mask=None, margin=20):
    err = np.sqrt((flow[..., 0] - true_u) ** 2 + (flow[..., 1] - true_v) ** 2)
    err = err[margin:-margin, margin:-margin]
    if mask is not None:
        err = err[mask[margin:-margin, margin:-margin]]
    return err.mean()

lk_f, lk_valid, _ = lucas_kanade_dense(I_a, I_b)
hs_f = horn_schunck(I_a, I_b)
fb_f = farneback(I_a, I_b)
print("\nMean endpoint error on a known (1.5, 1.0) px translation:")
print(f"  Lucas-Kanade (valid pixels only): {endpoint_error(lk_f, lk_valid):.3f} px   "
      f"(coverage {100 * lk_valid.mean():.0f}% of pixels)")
print(f"  Horn-Schunck (dense):             {endpoint_error(hs_f):.3f} px")
print(f"  Farneback (dense, pyramidal):     {endpoint_error(fb_f):.3f} px")

# Real motion between two video frames
hs_real = horn_schunck(grays[10], grays[12])
fb_real = farneback(grays[10], grays[12])
show([flow_to_color(flow_lk), flow_to_color(hs_real), flow_to_color(fb_real)],
     ["Lucas-Kanade (0 where unreliable)", "Horn-Schunck", "Farneback"])
print("LK = local & sparse-ish (reliable only where textured); HS = global & dense (smoothness fills")
print("textureless regions but blurs motion boundaries). Single-scale LK/HS break down for large motion;")
print("Farneback (and OpenCV's LK) use image pyramids: coarse-to-fine.")

# ============================================================
# PART C: KLT tracking with forward-backward check and re-detection
# ============================================================
feature_params = dict(maxCorners=200, qualityLevel=0.2, minDistance=7, blockSize=7)
lk_params = dict(winSize=(21, 21), maxLevel=3,
                 criteria=(cv2.TERM_CRITERIA_EPS | cv2.TERM_CRITERIA_COUNT, 30, 0.01))

prev = grays[0]
p0 = cv2.goodFeaturesToTrack(prev, mask=None, **feature_params)
ages = np.zeros(len(p0))
trail = np.zeros_like(frames[0])
alive_counts, lost_total = [], 0

for i in range(1, len(grays)):
    cur = grays[i]
    p1, st, _ = cv2.calcOpticalFlowPyrLK(prev, cur, p0, None, **lk_params)
    p0r, _, _ = cv2.calcOpticalFlowPyrLK(cur, prev, p1, None, **lk_params)   # track back
    fb_err = np.abs(p0 - p0r).reshape(-1, 2).max(axis=-1)
    good = (st.ravel() == 1) & (fb_err < 1.0)                                   # forward-backward test
    lost_total += int((~good).sum())
    for a, b in zip(p0[good].reshape(-1, 2), p1[good].reshape(-1, 2)):
        cv2.line(trail, tuple(int(v) for v in a), tuple(int(v) for v in b), (0, 255, 0), 1)
    p0 = p1[good].reshape(-1, 1, 2)
    ages = ages[good] + 1
    if len(p0) < 80 or i % 20 == 0:                                            # re-detect new features
        m = np.full(cur.shape, 255, np.uint8)
        for x, y in p0.reshape(-1, 2):
            cv2.circle(m, (int(x), int(y)), 7, 0, -1)
        new = cv2.goodFeaturesToTrack(cur, mask=m, **feature_params)
        if new is not None:
            p0 = np.vstack([p0, new]); ages = np.concatenate([ages, np.zeros(len(new))])
    alive_counts.append(len(p0))
    prev = cur

overlay = cv2.add(frames[-1], trail)
show([cv2.cvtColor(overlay, cv2.COLOR_BGR2RGB)], ["KLT feature trails over the sequence"], figsize=(8, 5))
print(f"\nFeatures lost (failed or inconsistent forward-backward): {lost_total}")
print(f"Mean age of surviving tracks: {ages.mean():.1f} frames, longest: {int(ages.max())} frames")
plt.figure(figsize=(7, 3)); plt.plot(alive_counts); plt.title("Active tracked features per frame")
plt.xlabel("frame"); plt.ylabel("count"); plt.show()

# ============================================================
# PART D: Spatio-temporal analysis -- XT slice, motion energy, Motion History Image
# ============================================================
V = np.stack(grays).astype(np.float32)          # video volume, shape (T, H, W)
T, Hh, Ww = V.shape
row = Hh // 2
xt = V[:, row, :]

# 1D Lucas-Kanade on the XT slice: for I(x,t) = f(x - v t),  v = -sum(Ix It) / sum(Ix^2)
xt_s = cv2.GaussianBlur(xt, (0, 0), 1.5)
gx = cv2.Sobel(xt_s, cv2.CV_32F, 1, 0, ksize=3) / 8.0
gt = cv2.Sobel(xt_s, cv2.CV_32F, 0, 1, ksize=3) / 8.0
Jxx = cv2.boxFilter(gx * gx, -1, (9, 9)); Jxt = cv2.boxFilter(gx * gt, -1, (9, 9))
v_map = -Jxt / (Jxx + 1e-6)
strong = Jxx > np.percentile(Jxx, 90)
print(f"\nDominant horizontal velocity on row {row}: median {np.median(v_map[strong]):.2f} px/frame "
      f"(sign = direction; spread = {np.std(v_map[strong]):.2f})")

# Motion energy from Gaussian derivative in time, averaged over the clip
Vt = gaussian_filter(V, sigma=(1.5, 1.0, 1.0), order=(1, 0, 0))
motion_energy = (Vt ** 2).mean(axis=0)

def motion_history_image(gs, thresh=20, tau=25):
    mhi = np.zeros(gs[0].shape, np.float32)
    for a, b in zip(gs[:-1], gs[1:]):
        moving = cv2.absdiff(a, b) > thresh
        mhi = np.where(moving, tau, np.maximum(mhi - 1, 0))
    return mhi / tau

mhi = motion_history_image(grays)
plt.figure(figsize=(16, 4))
plt.subplot(1, 3, 1); plt.imshow(xt, cmap='gray', aspect='auto')
plt.title(f"XT slice (row {row}): slanted lines = moving objects"); plt.xlabel("x"); plt.ylabel("t")
plt.subplot(1, 3, 2); plt.imshow(motion_energy, cmap='hot'); plt.title("Spatio-temporal motion energy"); plt.axis('off')
plt.subplot(1, 3, 3); plt.imshow(mhi, cmap='jet'); plt.title("Motion History Image (bright = recent motion)"); plt.axis('off')
plt.tight_layout(); plt.show()
print("Stationary background -> vertical lines in XT; a moving object -> a slanted line whose slope is its speed.")
print("MHI compresses a whole motion into one image, a classic input for action classifiers.")
```

---

## Practical 2 (Google Colab): Background Subtraction, Dynamic Stereo & Motion Parameter Estimation

**Covers:** frame differencing, median, running average, per-pixel Gaussian, MOG2 and KNN → illumination stress test → object extraction → synthetic dynamic-stereo scene flow → parametric (affine) motion fitting → RANSAC global motion and video stabilization

```python
# ============================================================
# CV Module 4 - Practical 2
# Background Subtraction, Dynamic Stereo, Motion Parameter Estimation
# Run on Google Colab
# ============================================================

!pip install opencv-python-headless matplotlib numpy -q

import cv2, os, urllib.request
import numpy as np
import matplotlib.pyplot as plt

def fetch(url, name):
    if not os.path.exists(name):
        urllib.request.urlretrieve(url, name)
    return name

def read_frames(path, max_frames=200, width=320):
    cap = cv2.VideoCapture(path)
    out = []
    while len(out) < max_frames:
        ok, f = cap.read()
        if not ok:
            break
        out.append(cv2.resize(f, None, fx=width / f.shape[1], fy=width / f.shape[1]))
    cap.release()
    return out

def show(images, titles, figsize=(16, 5)):
    plt.figure(figsize=figsize)
    for i, (im, t) in enumerate(zip(images, titles)):
        plt.subplot(1, len(images), i + 1)
        plt.imshow(im, cmap='gray' if im.ndim == 2 else None)
        plt.title(t); plt.axis('off')
    plt.tight_layout(); plt.show()

def flow_to_color(flow):
    mag, ang = cv2.cartToPolar(flow[..., 0], flow[..., 1])
    hsv = np.zeros((*flow.shape[:2], 3), np.uint8)
    hsv[..., 0] = ang * 180 / np.pi / 2
    hsv[..., 1] = 255
    hsv[..., 2] = cv2.normalize(mag, None, 0, 255, cv2.NORM_MINMAX)
    return cv2.cvtColor(hsv, cv2.COLOR_HSV2RGB)

# --- Static-camera pedestrian video (OpenCV sample). To use your own: upload instead. ---
PED_URL = "https://raw.githubusercontent.com/opencv/opencv/4.x/samples/data/vtest.avi"
frames = read_frames(fetch(PED_URL, "pedestrians.avi"), max_frames=200, width=320)
grays = [cv2.cvtColor(f, cv2.COLOR_BGR2GRAY) for f in frames]
print("Frames loaded:", len(frames), "| shape:", frames[0].shape)

# ============================================================
# PART A: Comparing background-subtraction methods
# ============================================================
class RunningGaussian:
    # Per-pixel single Gaussian, updated only where the pixel is classified as background
    def __init__(self, first, alpha=0.02, k=2.5):
        self.mean = first.astype(np.float32)
        self.var = np.full(first.shape, 225.0, np.float32)
        self.alpha, self.k = alpha, k
    def apply(self, g):
        g = g.astype(np.float32)
        d = g - self.mean
        fg = d * d > (self.k ** 2) * self.var
        bg = ~fg
        self.mean += self.alpha * d * bg
        self.var += self.alpha * (d * d - self.var) * bg
        self.var = np.maximum(self.var, 16.0)
        return fg

kernel = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (3, 3))
def clean(mask):
    return cv2.morphologyEx(mask.astype(np.uint8) * 255, cv2.MORPH_OPEN, kernel) > 0

def run_all(frs, grs, snapshot_idx):
    mog2 = cv2.createBackgroundSubtractorMOG2(history=200, varThreshold=25, detectShadows=True)
    knn = cv2.createBackgroundSubtractorKNN(history=200, dist2Threshold=400, detectShadows=True)
    rg = RunningGaussian(grs[0])
    bg_median = np.median(np.stack(grs[:30]), axis=0).astype(np.uint8)
    avg = grs[0].astype(np.float32)
    counts = {k: [] for k in ["Frame diff", "Median bg", "Running avg", "Running Gaussian", "MOG2", "KNN"]}
    snaps = {}
    for i, (f, g) in enumerate(zip(frs, grs)):
        masks = {
            "Frame diff": cv2.absdiff(g, grs[i - 1]) > 25 if i > 0 else np.zeros(g.shape, bool),
            "Median bg": cv2.absdiff(g, bg_median) > 30,
            "Running avg": cv2.absdiff(g, cv2.convertScaleAbs(avg)) > 30,
            "Running Gaussian": rg.apply(g),
            "MOG2": mog2.apply(f) == 255,          # 127 = shadow, ignored here
            "KNN": knn.apply(f) == 255,
        }
        cv2.accumulateWeighted(g, avg, 0.02)
        for name, m in masks.items():
            m = clean(m)
            counts[name].append(m.mean())
            if i == snapshot_idx:
                snaps[name] = m
    return counts, snaps

counts, snaps = run_all(frames, grays, snapshot_idx=120)
names = list(snaps.keys())
show([cv2.cvtColor(frames[120], cv2.COLOR_BGR2RGB)] + [snaps[n] for n in names[:3]],
     ["Frame 120"] + names[:3])
show([snaps[n] for n in names[3:]], names[3:], figsize=(12, 4))

plt.figure(figsize=(10, 3.5))
for n in names:
    plt.plot(counts[n], label=n)
plt.legend(ncol=3, fontsize=8); plt.title("Foreground fraction per frame"); plt.xlabel("frame"); plt.show()
print("Frame differencing: outlines only (interiors of uniform objects are missed, stopped objects vanish).")
print("Median/static background: fine until the scene or lighting changes. MOG2/KNN adapt and handle shadows.")

# ============================================================
# PART B: Illumination-change stress test + object extraction
# ============================================================
switch = 100
frames_ill = [f if i < switch else np.clip(f.astype(np.float32) * 1.4, 0, 255).astype(np.uint8)
              for i, f in enumerate(frames)]
grays_ill = [cv2.cvtColor(f, cv2.COLOR_BGR2GRAY) for f in frames_ill]
counts_ill, _ = run_all(frames_ill, grays_ill, snapshot_idx=switch + 2)

print(f"\nForeground fraction after a sudden 40% brightness jump at frame {switch}:")
print(f"  {'method':18s}{'no jump':>10s}{'+2..6 frames':>16s}{'+40..45 frames':>17s}")
for n in counts:
    base = np.mean(counts[n][switch + 40:switch + 46])
    shock = np.mean(counts_ill[n][switch + 2:switch + 7])
    later = np.mean(counts_ill[n][switch + 40:switch + 46])
    print(f"  {n:18s}{100 * base:9.1f}%{100 * shock:15.1f}%{100 * later:16.1f}%")
print("Right after the jump almost every model flags the whole frame (false positives). Running average,")
print("MOG2 and KNN relearn the new brightness and decay back toward normal. The static median background")
print("never recovers, and neither does our selective-update running Gaussian: when EVERY pixel is called")
print("foreground, nothing is ever used for updating -> a deadlock (fix: also blind-update at a small rate,")
print("or detect global brightness change and reset). Frame differencing is immune to the slow state but")
print("only fires on the transition frame itself -- no single method wins on every criterion.")

mog = cv2.createBackgroundSubtractorMOG2(history=200, varThreshold=25, detectShadows=True)
person_counts, snapshot = [], None
for i, f in enumerate(frames):
    m = (mog.apply(f) == 255).astype(np.uint8) * 255
    m = cv2.morphologyEx(m, cv2.MORPH_OPEN, kernel)
    m = cv2.morphologyEx(m, cv2.MORPH_CLOSE, cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (9, 9)))
    n, lab, stats, cent = cv2.connectedComponentsWithStats(m)
    boxes = [stats[j] for j in range(1, n) if stats[j][4] > 150]
    person_counts.append(len(boxes))
    if i == 120:
        snapshot = f.copy()
        for (x, y, bw, bh, _) in boxes:
            cv2.rectangle(snapshot, (x, y), (x + bw, y + bh), (0, 255, 0), 2)
show([cv2.cvtColor(snapshot, cv2.COLOR_BGR2RGB)], ["MOG2 + morphology + connected components"], figsize=(8, 5))
plt.figure(figsize=(8, 3)); plt.plot(person_counts); plt.title("Moving objects detected per frame (first ~30 frames = warm-up)")
plt.xlabel("frame"); plt.show()

# ============================================================
# PART C: Dynamic stereo -- 3D velocity (scene flow) from stereo + motion
# Synthetic random-dot stereo scene so ground truth is known exactly.
# ============================================================
rng = np.random.default_rng(3)
Hs, Ws, pad = 240, 320, 40
bg_tex = cv2.GaussianBlur(rng.integers(0, 255, (Hs, Ws + 2 * pad), dtype=np.uint8), (3, 3), 0)
fg_tex = cv2.GaussianBlur(rng.integers(0, 255, (80, 80), dtype=np.uint8), (3, 3), 0)

def make_pair(xs, ys, d_fg, d_bg=6):
    # Left sees background content at x+pad; right sees it shifted by the disparity
    L = bg_tex[:, pad:pad + Ws].copy()
    R = bg_tex[:, pad + d_bg:pad + d_bg + Ws].copy()
    L[ys:ys + 80, xs:xs + 80] = fg_tex
    R[ys:ys + 80, xs - d_fg:xs - d_fg + 80] = fg_tex       # nearer object -> larger disparity
    return L, R

xs0, ys0, d0 = 80, 80, 10          # time t
xs1, ys1, d1 = 90, 80, 16          # time t+1: moves 10 px right AND towards the cameras
L0, R0 = make_pair(xs0, ys0, d0)
L1, R1 = make_pair(xs1, ys1, d1)

sgbm = cv2.StereoSGBM_create(minDisparity=0, numDisparities=32, blockSize=7,
                              P1=8 * 49, P2=32 * 49, uniquenessRatio=5)
disp0 = sgbm.compute(L0, R0).astype(np.float32) / 16.0
disp1 = sgbm.compute(L1, R1).astype(np.float32) / 16.0
flow = cv2.calcOpticalFlowFarneback(L0, L1, None, 0.5, 4, 15, 3, 5, 1.2, 0)

def crop_median(a, x, y, m=15):
    return float(np.median(a[y + m:y + 80 - m, x + m:x + 80 - m]))

dm0, dm1 = crop_median(disp0, xs0, ys0), crop_median(disp1, xs1, ys1)
u = crop_median(flow[..., 0], xs0, ys0, m=20); v = crop_median(flow[..., 1], xs0, ys0, m=20)

f_px, B, fps = 500.0, 0.12, 10.0                     # ASSUMED focal length (px), baseline (m), frame rate
cx, cy = Ws / 2, Hs / 2

def to_3d(xc, yc, d):
    Z = f_px * B / d
    return np.array([(xc - cx) * Z / f_px, (yc - cy) * Z / f_px, Z])

c0 = (xs0 + 40, ys0 + 40)
c1 = (c0[0] + u, c0[1] + v)                          # follow the object with optical flow
P0_est, P1_est = to_3d(*c0, dm0), to_3d(*c1, dm1)
P0_true, P1_true = to_3d(*c0, d0), to_3d(xs1 + 40, ys1 + 40, d1)

print(f"\nMeasured disparity: {dm0:.1f} -> {dm1:.1f}  (true {d0} -> {d1});  measured flow: u={u:.1f}, v={v:.1f} px (true 10, 0)")
print(f"Estimated 3D velocity (m/s, assumed f={f_px:.0f}px, B={B}m, {fps:.0f} fps): {np.round((P1_est - P0_est) * fps, 2)}")
print(f"Ground-truth 3D velocity (m/s):                                  {np.round((P1_true - P0_true) * fps, 2)}")
print("Z = fB/d, so a disparity change gives motion in depth; flow gives lateral motion. Together = scene flow.")
print("Error grows with distance (Z error ~ Z^2/(fB) * disparity error), which limits dynamic stereo at range.")

show([L0, disp0, L1, disp1, flow_to_color(flow)],
     ["Left t", "Disparity t", "Left t+1", "Disparity t+1", "Optical flow (left)"], figsize=(18, 4))

# ============================================================
# PART D: Motion parameter estimation -- affine fit to flow, RANSAC global motion, stabilization
# ============================================================
# --- D1: fit u = a0 + a1 x + a2 y,  v = b0 + b1 x + b2 y to a dense flow field (least squares) ---
def fit_affine_flow(flow, mask=None):
    Hf, Wf = flow.shape[:2]
    ys, xs = np.mgrid[0:Hf, 0:Wf]
    xs = xs.ravel().astype(np.float64) - Wf / 2
    ys = ys.ravel().astype(np.float64) - Hf / 2
    A = np.stack([np.ones_like(xs), xs, ys], axis=1)
    sel = np.ones(len(xs), bool) if mask is None else mask.ravel()
    pu = np.linalg.lstsq(A[sel], flow[..., 0].ravel()[sel], rcond=None)[0]
    pv = np.linalg.lstsq(A[sel], flow[..., 1].ravel()[sel], rcond=None)[0]
    return pu, pv

ped = grays[60]
Hp, Wp = ped.shape
M_true = cv2.getRotationMatrix2D((Wp / 2, Hp / 2), 2.0, 1.02)       # 2 deg rotation, 2% zoom
M_true[:, 2] += (4.0, -3.0)                                          # plus translation
warped = cv2.warpAffine(ped, M_true, (Wp, Hp), borderMode=cv2.BORDER_REFLECT)

yy, xx = np.mgrid[0:Hp, 0:Wp]
true_flow = np.stack([M_true[0, 0] * xx + M_true[0, 1] * yy + M_true[0, 2] - xx,
                      M_true[1, 0] * xx + M_true[1, 1] * yy + M_true[1, 2] - yy], axis=-1).astype(np.float32)
est_flow = cv2.calcOpticalFlowFarneback(ped, warped, None, 0.5, 4, 15, 3, 5, 1.2, 0)

pu_t, pv_t = fit_affine_flow(true_flow)
pu_e, pv_e = fit_affine_flow(est_flow)
print("\nAffine parameters [const, x-coef, y-coef]  (coordinates centred on the image):")
print("  u true:", np.round(pu_t, 4), " estimated from Farneback:", np.round(pu_e, 4))
print("  v true:", np.round(pv_t, 4), " estimated from Farneback:", np.round(pv_e, 4))

# --- D2: robust global motion with feature tracks + RANSAC, then video stabilization ---
cam_frames = read_frames(fetch("https://raw.githubusercontent.com/opencv/opencv/4.x/samples/data/slow_traffic_small.mp4",
                               "traffic.mp4"), max_frames=90, width=320)
Hc, Wc = cam_frames[0].shape[:2]

# synthesise camera shake (e.g. wind on a pole-mounted camera): bounded random walk in x, y, rotation
rs = np.random.default_rng(1)
dx = dy = da = 0.0
shaky = []
for f in cam_frames:
    dx = 0.85 * dx + rs.normal(0, 2.5); dy = 0.85 * dy + rs.normal(0, 2.5); da = 0.85 * da + rs.normal(0, 0.006)
    Mshake = cv2.getRotationMatrix2D((Wc / 2, Hc / 2), np.degrees(da), 1.0)
    Mshake[:, 2] += (dx, dy)
    shaky.append(cv2.warpAffine(f, Mshake, (Wc, Hc), borderMode=cv2.BORDER_REFLECT))

def estimate_transforms(seq):
    prev = cv2.cvtColor(seq[0], cv2.COLOR_BGR2GRAY)
    out = []
    for f in seq[1:]:
        cur = cv2.cvtColor(f, cv2.COLOR_BGR2GRAY)
        pts = cv2.goodFeaturesToTrack(prev, maxCorners=300, qualityLevel=0.01, minDistance=20, blockSize=3)
        nxt, st, _ = cv2.calcOpticalFlowPyrLK(prev, cur, pts, None)
        ok = st.ravel() == 1
        m, _ = cv2.estimateAffinePartial2D(pts[ok], nxt[ok], method=cv2.RANSAC)   # RANSAC ignores moving cars
        if m is None:
            m = np.eye(2, 3)
        out.append([m[0, 2], m[1, 2], np.arctan2(m[1, 0], m[0, 0])])
        prev = cur
    return np.array(out)

def smooth_trajectory(traj, radius=15):
    k = np.ones(2 * radius + 1) / (2 * radius + 1)
    pad = np.pad(traj, ((radius, radius), (0, 0)), mode='edge')
    return np.stack([np.convolve(pad[:, j], k, mode='valid') for j in range(traj.shape[1])], axis=1)

trans = estimate_transforms(shaky)                  # inter-frame motion (dx, dy, dtheta)
traj = np.cumsum(trans, axis=0)                     # camera path
smooth = smooth_trajectory(traj)                    # intended smooth path
correction = smooth - traj                          # shift each frame from its shaky pose to the smooth pose

stabilized = [shaky[0]]
for i, (tx, ty, ta) in enumerate(correction):
    Mc = np.array([[np.cos(ta), -np.sin(ta), tx], [np.sin(ta), np.cos(ta), ty]], np.float32)
    stabilized.append(cv2.warpAffine(shaky[i + 1], Mc, (Wc, Hc), borderMode=cv2.BORDER_REFLECT))

def jitter(seq):
    # mean absolute difference between consecutive frames (centre crop): lower = steadier
    g = [cv2.cvtColor(f, cv2.COLOR_BGR2GRAY)[20:-20, 20:-20].astype(np.float32) for f in seq]
    return float(np.mean([np.abs(g[i + 1] - g[i]).mean() for i in range(len(g) - 1)]))

print(f"\nFrame-to-frame jitter (mean abs diff):  original {jitter(cam_frames):.2f} | "
      f"shaky {jitter(shaky):.2f} | stabilized {jitter(stabilized):.2f}")

plt.figure(figsize=(10, 3.5))
plt.plot(traj[:, 0], label="x path (shaky)"); plt.plot(smooth[:, 0], label="x path (smoothed)")
plt.plot(traj[:, 1], label="y path (shaky)", alpha=0.6); plt.plot(smooth[:, 1], label="y path (smoothed)", alpha=0.6)
plt.legend(ncol=2, fontsize=8); plt.title("Estimated camera trajectory before/after smoothing"); plt.xlabel("frame"); plt.show()

show([cv2.cvtColor(shaky[45], cv2.COLOR_BGR2RGB), cv2.cvtColor(stabilized[45], cv2.COLOR_BGR2RGB)],
     ["Shaky frame 45", "Stabilized frame 45"], figsize=(12, 4))
print("RANSAC makes the global-motion estimate ignore independently moving cars. The residual after")
print("compensating global motion is exactly what a moving-object detector on a shaky camera should use.")
```

---

## Assessment Ideas Tied to Module 4

- **Quiz:** Given an XT slice, read off the speed and direction of a moving object; explain why LK fails on a straight edge.
- **Mini-assignment:** Smart-city traffic analytics — vehicle counting and speed estimation from a fixed camera (see the quiz/assignment file).
- **Viva question bank:** "Why is optical flow not the same as the motion field?", "What does the smaller eigenvalue of the LK matrix tell you?", "Why does a single Gaussian per pixel fail for waving trees?", "How does RANSAC make global-motion estimation robust to moving objects?"
