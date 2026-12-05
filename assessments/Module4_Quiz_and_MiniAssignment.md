# Module 4: Motion Analysis
## Quiz + Mini-Assignment (M.Tech Computer Vision, DCSA250020)

---

# PART A — 20 Multiple Choice Questions (1 mark each)

1. The brightness constancy assumption states that:
 a) Image brightness is the same in every pixel
 b) Camera exposure never changes
 c) The intensity of a moving scene point stays the same between consecutive frames
 d) The background never changes

2. The optical flow constraint equation is:
 a) Ix·u + Iy·v + It = 0
 b) Ix·u − Iy·v = 1
 c) Ix + Iy + It = u + v
 d) u·v = It

3. The aperture problem means that, looking through a small window at a straight edge, you can recover:
 a) The full 2D motion
 b) Only the speed but not the direction
 c) Nothing at all
 d) Only the motion component normal (perpendicular) to the edge

4. The Lucas–Kanade method assumes that within a small window the flow is:
 a) Zero
 b) Constant, so u and v are found by least squares
 c) Random
 d) Equal to the camera frame rate

5. The Horn–Schunck method differs from Lucas–Kanade because it:
 a) Works only on colour images
 b) Tracks only corners
 c) Minimizes a global energy with a smoothness term and gives dense flow
 d) Needs two cameras

6. Lucas–Kanade is best conditioned at pixels where the 2×2 structure matrix has:
 a) Two large eigenvalues (corner-like texture)
 b) One large and one near-zero eigenvalue
 c) Two near-zero eigenvalues
 d) A negative determinant

7. Shi–Tomasi "good features to track" are selected using:
 a) The largest eigenvalue of the structure matrix
 b) The image histogram
 c) The Hough accumulator
 d) The smaller eigenvalue of the structure matrix

8. Pyramidal (coarse-to-fine) Lucas–Kanade is used mainly to:
 a) Speed up colour conversion
 b) Handle large displacements that violate the small-motion assumption
 c) Remove noise
 d) Increase the frame rate

9. A forward–backward error check in KLT tracking is used to:
 a) Increase image resolution
 b) Convert flow to colour
 c) Detect unreliable tracks by tracking a point forward and then back and comparing positions
 d) Estimate camera focal length

10. In an XT slice of a video (one image row stacked over time), a point moving at constant velocity appears as:
 a) A slanted line whose slope encodes its velocity
 b) A single dot
 c) A vertical line
 d) A circle

11. A weakness of simple frame differencing is that it:
 a) Is too slow for real-time use
 b) Needs a calibrated camera
 c) Works only on night video
 d) Misses the interior of uniformly coloured moving objects and cannot detect objects that stop moving

12. In a running-average background model, a larger learning rate α makes the model:
 a) Adapt more slowly
 b) Adapt faster but also absorb slow-moving or stopped objects into the background
 c) Ignore illumination change
 d) Use more memory

13. A Gaussian Mixture Model (Stauffer–Grimson / MOG2) background model is preferred over a single Gaussian per pixel because it:
 a) Needs no parameters
 b) Is faster to compute
 c) Can represent multimodal backgrounds such as waving trees or flickering water
 d) Removes the need for morphology

14. In OpenCV's MOG2 with detectShadows=True, pixels classified as shadow are marked with the value:
 a) 127
 b) 255
 c) 0
 d) 64

15. A sudden global change in illumination typically causes a background subtraction method to:
 a) Detect nothing
 b) Flag a large part of the frame as foreground (false positives)
 c) Improve accuracy
 d) Switch to colour mode automatically

16. Dynamic stereo refers to:
 a) Stereo with a moving display
 b) Stereo using three cameras
 c) Stereo at night
 d) Combining stereo depth with motion over time to estimate 3D structure and 3D motion

17. Scene flow is:
 a) The 2D motion of pixels in one camera
 b) The flow of colours across an image
 c) The 3D motion field of points in the scene
 d) The path of a drone

18. How many parameters does a 2D affine motion model have?
 a) 4
 b) 6
 c) 8
 d) 3

19. Why is RANSAC used when estimating global (camera) motion from feature tracks?
 a) It rejects tracks on independently moving objects as outliers
 b) It increases image contrast
 c) It computes disparity
 d) It removes lens distortion

20. The usual video stabilization pipeline is:
 a) Detect faces → blur → crop
 b) Subtract background → threshold → count
 c) Compute histogram → equalize → warp
 d) Estimate inter-frame motion → accumulate the camera path → smooth it → warp frames to the smooth path

---

# PART B — 5 Fill in the Blanks (1 mark each)

1. The fact that only the motion component perpendicular to an edge can be measured locally is known as the __________ problem.

2. Lucas–Kanade requires the __________ matrix, built from sums of Ix², IxIy and Iy² over a window, to be well conditioned (invertible).

3. The Horn–Schunck energy combines a brightness-constancy data term with a __________ term that penalizes non-smooth flow.

4. In OpenCV, MOG2 stands for Mixture of __________ background subtractor.

5. Large motions are handled by estimating flow at coarse resolution first and refining at finer levels, i.e. a __________ (coarse-to-fine) approach.

---

# PART C — 5 True/False (1 mark each)

1. Optical flow is always identical to the true 3D motion field. **(True/False)**

2. Lucas–Kanade is a local method; Horn–Schunck is a global method. **(True/False)**

3. In an XT slice, a stationary background appears as vertical lines. **(True/False)**

4. A static median background model automatically adapts to sudden changes in illumination. **(True/False)**

5. An affine motion model needs at least 3 point correspondences to be determined. **(True/False)**

---

# PART D — Match the Following (5 pairs, 1 mark each)

| Column A | Column B |
|---|---|
| 1. Lucas–Kanade | A. Encodes how recently motion occurred at each pixel in a single image |
| 2. Horn–Schunck | B. Global, smoothness-regularized dense flow |
| 3. MOG2 | C. 3D motion field obtained from stereo plus motion |
| 4. Motion History Image | D. Local window, least-squares flow estimation |
| 5. Scene flow | E. Per-pixel Gaussian mixture with shadow detection |

---

# ANSWER KEY (For Instructor Use)

**Part A (MCQ):**
1-c, 2-a, 3-d, 4-b, 5-c, 6-a, 7-d, 8-b, 9-c, 10-a, 11-d, 12-b, 13-c, 14-a, 15-b, 16-d, 17-c, 18-b, 19-a, 20-d

**Part B (Fill in the blanks):**
1. Aperture
2. Structure (second-moment / normal-equations)
3. Smoothness (regularization)
4. Gaussians
5. Pyramidal (multi-resolution)

**Part C (True/False):**
1. False (they coincide only under favourable conditions; shading, specular highlights and uniform surfaces break the equivalence)
2. True
3. True
4. False (a static model never adapts)
5. True (6 unknowns, 2 equations per correspondence)

**Part D (Match the following):**
1-D, 2-B, 3-E, 4-A, 5-C

---
---

# MINI-ASSIGNMENT: Smart-City Traffic Analytics — Vehicle Counting and Speed Estimation

## Title
**Building a Motion-Analysis Pipeline for Fixed-Camera Traffic Monitoring**

## Industry Context (share this with students)
Indian cities are rolling out Intelligent Traffic Management Systems (ITMS) in which pole- and
gantry-mounted cameras count vehicles, estimate speed, detect wrong-way driving and trigger
e-challans. Vendors and integrators use the same ingredients as this module: **background
modeling** to find moving vehicles, **feature tracking (KLT)** to follow them, **optical flow** to
judge direction of travel, and **global motion compensation** because poles sway in the wind.
This assignment asks students to build a simplified but working version of that pipeline and to
evaluate it honestly against manual ground truth.

## Dataset
- A **traffic video of at least 60 seconds** from a fixed camera (a phone clip from a footbridge or
  overpass is fine; or a public dataset such as UA-DETRAC with instructor approval).
- **Ground truth**: a manual count of vehicles crossing a chosen line, for at least 30 vehicles,
  plus one **known real-world distance** along the road (e.g. the length of a lane marking, usually
  3 m, or the distance between two poles) for converting pixels to metres.

## Assignment Tasks

### Task 1 — Background Modeling and Vehicle Detection (20 marks)
- Implement at least **three** background subtraction approaches (frame differencing, running
  average or median, and MOG2/KNN) and compare them visually and by foreground fraction over time.
- Clean the masks (morphology, connected components, area filter) and show detected vehicle boxes.
- Run the illumination stress test (Practical 2, Part B) and discuss how a cloud passing over the
  road or headlight glare would affect your chosen method.

### Task 2 — Vehicle Counting by Line Crossing (15 marks)
- Track the detected blobs (nearest-neighbour or centroid tracking) and count each vehicle once
  when it crosses a virtual counting line.
- Report counting accuracy against your manual ground truth (precision, recall, and relative
  count error) and analyse the failure cases (occlusion/merging blobs, shadows, stopped vehicles).

### Task 3 — Speed Estimation with KLT and Calibration (20 marks)
- Track features on vehicles with KLT (forward–backward check on) and convert pixel motion to
  metres using a ground-plane homography built from your known real-world distance (Module 3).
- Estimate the speed of at least 5 vehicles in km/h; validate at least two against a measured
  value (e.g. from timing a vehicle between two marked points on the video).
- Discuss error sources: perspective foreshortening, frame-rate jitter, homography accuracy.

### Task 4 — Direction Analysis with Optical Flow (15 marks)
- Compute dense optical flow (Farneback) in the lane regions and classify the dominant direction
  of travel per lane; flag any vehicle moving against the lane direction (wrong-way detection).
- Show a colour-coded flow visualization and explain how the aperture problem affects flow on
  plain, texture-poor vehicle surfaces.

### Task 5 — Camera-Shake Compensation (10 marks)
- Add synthetic shake to your clip (as in Practical 2, Part D) or use a genuinely shaky clip.
- Use feature tracks with RANSAC to estimate global motion, stabilize, and show how detection
  false positives drop after stabilization. Report the foreground fraction before and after.

### Task 6 — Pipeline Justification Report (20 marks)
Write a 1–2 page report, as if documenting an ITMS analytics module, covering:
- The stage order (stabilize → background model → detect → track → count/speed/direction) and why
  stabilization has to come first
- Where classical motion analysis fails in Indian road conditions (dense mixed traffic, two-wheelers
  weaving, night and rain, occlusions) and what you would change
- One paragraph on how a deep detector + tracker (e.g. YOLO + ByteTrack/DeepSORT) would replace
  background subtraction and KLT, and what the classical pipeline still gives you (no training data,
  interpretability, low compute on edge devices)
- (Optional extension, bonus) How a stereo camera and dynamic stereo would give 3D speed without a
  ground-plane assumption

## Deliverables
1. A Google Colab notebook (`.ipynb`) with all code, outputs and inline explanations for Tasks 1–5
2. A short technical report (PDF, 1–2 pages) for Task 6
3. (Optional) A short annotated output video or a one-slide summary showing counts, speeds and flow

## Evaluation Rubric

| Criterion | Weight |
|---|---|
| Correctness of implementation (Tasks 1–5) | 55% |
| Depth of technical justification / industry reasoning (Task 6) | 25% |
| Quantitative evaluation against ground truth | 10% |
| Code quality, documentation and presentation | 10% |

## Suggested Timeline
- Week 1: Data collection, Task 1
- Week 2: Tasks 2–3
- Week 3: Tasks 4–5
- Week 4: Finalize report and submit

## Learning Outcome Alignment
This assignment evaluates **CO4** end to end (optical flow, tracking, spatio-temporal modeling,
background subtraction, global motion estimation) and sets up **CO5** by asking what the *appearance*
of a moving vehicle (shading, reflectance, shadow) tells us beyond its motion — the starting point for
Shape from X in Module 5.
