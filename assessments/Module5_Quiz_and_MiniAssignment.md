# Module 5: Shape from X
## Quiz + Mini-Assignment (M.Tech Computer Vision, DCSA250020)

---

# PART A — 20 Multiple Choice Questions (1 mark each)

1. A Lambertian surface is characterized by the fact that:
 a) Its brightness depends strongly on the viewing direction
 b) It reflects light like a mirror
 c) Its radiance is independent of viewing direction and proportional to n·l
 d) It emits its own light

2. The image irradiance equation E(x, y) = R(p, q) relates:
 a) Image brightness to the surface gradient through the reflectance map
 b) Disparity to depth
 c) Optical flow to brightness
 d) Texture density to slant

3. In gradient space, a surface with p = ∂z/∂x and q = ∂z/∂y has a unit normal proportional to:
 a) (p, q, 1)
 b) (1, p, q)
 c) (p, q, 0)
 d) (−p, −q, 1)

4. The Phong illumination model is the sum of:
 a) Diffuse and albedo terms only
 b) Ambient, diffuse and specular terms
 c) Texture and colour terms
 d) Edge and corner terms

5. Shape from shading from a single image is ill-posed mainly because:
 a) Cameras cannot measure brightness
 b) Surfaces are never smooth
 c) Each pixel gives one brightness value but two unknowns (p, q)
 d) The light source is always unknown

6. The surface smoothness constraint helps shape from shading by:
 a) Regularizing the problem: preferring slowly varying surfaces among the many that explain the image
 b) Increasing the image resolution
 c) Removing the need for a light source
 d) Converting the image to the frequency domain

7. The convex/concave ambiguity in shape from shading means that:
 a) Convex surfaces cannot be imaged
 b) Concave surfaces are always shadowed
 c) Only specular surfaces are affected
 d) Under a single light, a bump and a dent can produce very similar images

8. What is the minimum number of images (different known lights) needed for Lambertian photometric stereo with unknown albedo?
 a) 2
 b) 3
 c) 4
 d) 6

9. In photometric stereo, for each pixel the solver finds g = ρ·n by:
 a) Thresholding the image
 b) Running RANSAC on feature matches
 c) Solving the linear system I = L g (least squares) using the known light directions
 d) Computing the optical flow between the images

10. In photometric stereo, the surface albedo at a pixel is obtained as:
 a) The length (norm) of g = ρ·n
 b) The direction of g
 c) The sum of the pixel intensities
 d) The disparity

11. The Frankot–Chellappa method is used to:
 a) Detect corners
 b) Segment images
 c) Estimate camera pose
 d) Integrate a gradient field (p, q) into a depth map by enforcing integrability in the Fourier domain

12. Shape from texture relies on the assumption that:
 a) Texture is absent
 b) Texture elements are statistically homogeneous on the surface, so image distortion reveals orientation
 c) The camera is moving
 d) The light source is behind the camera

13. Under perspective projection, the texture gradient cue means that texels:
 a) Keep the same size everywhere
 b) Grow larger with distance
 c) Become smaller and more compressed as the surface recedes or tilts away
 d) Become brighter with distance

14. The slant of a surface is:
 a) The angle between the surface normal and the viewing direction
 b) The direction of the light source
 c) The brightness of the texture
 d) The focal length of the camera

15. The dichromatic reflection model says that the colour of a pixel is:
 a) Always equal to the illuminant colour
 b) A random colour
 c) The average of the neighbouring pixel colours
 d) A linear combination of the body (diffuse) colour and the illuminant (specular) colour

16. In the Tomasi–Kanade factorization under orthographic projection, the centred 2F×P measurement matrix has rank:
 a) 2
 b) 3
 c) 4
 d) P

17. The visual hull of an object obtained from silhouettes:
 a) Is exactly the object for any number of views
 b) Is always smaller than the object
 c) Is the intersection of the silhouette cones and cannot capture concavities
 d) Needs structured light

18. The intrinsic image model decomposes an image as:
 a) Albedo × shading
 b) Albedo + noise
 c) Edges + corners
 d) Foreground + background

19. At a specular highlight on a smooth surface, the surface normal:
 a) Points toward the light source
 b) Points toward the camera
 c) Is perpendicular to the image plane
 d) Lies along the bisector of the light and view directions

20. Which cue is most suitable for recovering fine surface relief (scratches, embossing) on a metal part under controlled lighting?
 a) Shape from texture
 b) Photometric stereo
 c) Stereo with a wide baseline
 d) Visual hull

---

# PART B — 5 Fill in the Blanks (1 mark each)

1. The function R(p, q) that gives surface brightness as a function of surface orientation for a fixed light and viewer is called the __________ map.

2. __________ stereo recovers surface normals from several images taken from the same viewpoint under different known lighting directions.

3. The fraction of incident light that a surface reflects (its intrinsic brightness, independent of illumination) is called its __________.

4. In the Phong model, the specular term is (r·v) raised to a power α called the __________ exponent.

5. The measurement matrix in Tomasi–Kanade factorization has rank __________ under orthographic projection (after centring).

---

# PART C — 5 True/False (1 mark each)

1. A perfectly Lambertian surface shows specular highlights. **(True/False)**

2. Photometric stereo needs no correspondence matching between images because the camera and object do not move. **(True/False)**

3. Shape from shading from a single image is well-posed without any additional constraints. **(True/False)**

4. The visual hull always equals the exact shape of the object if enough views are used. **(True/False)**

5. Under orthographic projection, the centred measurement matrix of tracked points has rank at most 3. **(True/False)**

---

# PART D — Match the Following (5 pairs, 1 mark each)

| Column A | Column B |
|---|---|
| 1. Reflectance map | A. Intersection of back-projected silhouette cones |
| 2. Phong model | B. Ambient + diffuse + specular local illumination model |
| 3. Photometric stereo | C. Recovers normals and albedo from images under varying known lighting |
| 4. Visual hull | D. Brightness as a function of surface gradient (p, q) |
| 5. Shape from motion (factorization) | E. Rank-3 factorization of tracked points |

---

# ANSWER KEY (For Instructor Use)

**Part A (MCQ):**
1-c, 2-a, 3-d, 4-b, 5-c, 6-a, 7-d, 8-b, 9-c, 10-a, 11-d, 12-b, 13-c, 14-a, 15-d, 16-b, 17-c, 18-a, 19-d, 20-b

**Part B (Fill in the blanks):**
1. Reflectance
2. Photometric
3. Albedo
4. Shininess (specular exponent)
5. 3

**Part C (True/False):**
1. False (highlights are a specular effect; an ideal Lambertian surface has none)
2. True
3. False (needs extra constraints such as smoothness or boundary conditions)
4. False (concavities never appear in silhouettes, so the hull stays larger than the object)
5. True

**Part D (Match the following):**
1-D, 2-B, 3-C, 4-A, 5-E

---
---

# MINI-ASSIGNMENT: Photometric-Stereo Surface Inspection for Machined and Embossed Parts

## Title
**Designing a Multi-Light Inspection System to Detect Dents, Scratches and Print Defects**

## Industry Context (share this with students)
Small geometric defects, such as shallow dents, scratches, burrs and embossing errors on metal
brackets, stamped plates, seals, coins or moulded plastic parts, are often *invisible* under ordinary
diffuse light and are the reason for field failures and customer rejections. Inspection lines for
automotive, electronics and packaging components therefore use **multi-light (photometric-stereo)
imaging**: a fixed camera takes several images while lights from different directions switch on in
turn, and software recovers a normal map and an albedo map. A dent shows up in the normal map; a
stain or misprint shows up only in the albedo map, which lets the system tell *what kind* of defect it
is. Machine-vision vendors (for example MVTec HALCON and other major suppliers) ship photometric-stereo
tools for exactly this purpose. This assignment asks students to design and evaluate a simplified version.

## Dataset
- **Primary:** a **self-captured set** using a phone on a tripod and one LED torch moved to **at least 8
  azimuth positions** (roughly 40–50° elevation, about 1 m away) in a darkened room. Objects: a coin,
  an embossed metal plate or bottle cap, a textured leather or plastic part, each in a *good* state and
  with a *defect* (a dent or scratch you make, plus a marker stain for an albedo defect). Include a
  **matte ball** in the scene to calibrate light directions from its shading.
- **Benchmark:** the public **DiLiGenT** photometric-stereo benchmark (objects with ground-truth normals
  and many light directions) for quantitative evaluation, with instructor approval.

## Assignment Tasks

### Task 1 — Capture Design and Light Calibration (15 marks)
- Describe and justify your rig (light elevation, azimuth spacing, distance, exposure lock, RAW or
  linear images). Why do equal spacing in azimuth and moderate elevation improve conditioning?
- Estimate the light directions from the matte ball (brightest point plus shading fit) and report the
  uncertainty. Show how a 5° error in light direction changes your recovered normals (use the synthetic
  generator in Practical 1 to quantify it).

### Task 2 — Lambertian Photometric Stereo (20 marks)
- Implement per-pixel least-squares photometric stereo (do not use a ready-made solver), recovering a
  normal map and an albedo map.
- Integrate normals into a depth map (Frankot–Chellappa or a Poisson solver) and display a relief view.
- Study the effect of the number of lights (3, 4, 6, 8) on normal quality using DiLiGenT or synthetic data
  with mean angular error.

### Task 3 — Defect Detection and Classification (25 marks)
- Build a **geometric-defect map** (e.g. local deviation of the normal field from a smoothed version, or
  high-pass filtered depth) and an **albedo-defect map** (local deviation of the albedo).
- Detect defects by thresholding and connected components; classify each as geometric (dent, scratch),
  albedo (stain, misprint) or both. Report precision and recall on at least 10 defects.
- Show why a single diffuse-light image fails on at least one geometric defect (compare against your
  photometric-stereo result).

### Task 4 — Non-Lambertian Behaviour: Shadows and Highlights (15 marks)
- Identify shadowed and specular pixels in your data. Implement a robust variant (valid-observation mask,
  dropping the brightest and/or darkest samples) and quantify the improvement.
- Relate your observations to the Phong model: which parts of your object are shiny, and how would you
  choose lighting angles to avoid saturated highlights on defects?

### Task 5 — Choosing the Right Shape-from-X Method (10 marks)
- Run single-image shape from shading (Practical 1, Part C) on one of your images and compare with
  photometric stereo; explain the difference in quality.
- In a short table, state for this inspection problem whether stereo, structure from motion, shape from
  texture, silhouettes or photometric stereo is most appropriate, and why.

### Task 6 — System Report (15 marks)
Write a 1–2 page report, as if proposing the module to a production-line manager, covering:
- Throughput and cost: number of lights and exposures versus cycle time, and what you would do for a
  moving conveyor (e.g. strobed lights, light-multiplexing)
- Failure cases: very shiny, dark or translucent materials, inter-reflections on concave parts, and
  what you would change in each case
- One paragraph on how learned approaches (deep photometric stereo, neural inverse rendering) could
  extend the classical pipeline, and what you would lose in interpretability

## Deliverables
1. A Google Colab notebook (`.ipynb`) with code, outputs and inline explanations for Tasks 1–5
2. A short technical report (PDF, 1–2 pages) for Task 6
3. (Optional) One slide showing the original image, the normal map, the albedo map and the detected
   defects side by side

## Evaluation Rubric

| Criterion | Weight |
|---|---|
| Correctness of implementation (Tasks 1–5) | 55% |
| Depth of technical justification / industry reasoning (Tasks 5–6) | 25% |
| Quantitative evaluation (angular error, precision/recall) | 10% |
| Code quality, documentation and presentation | 10% |

## Suggested Timeline
- Week 1: Rig design, data capture, Task 1
- Week 2: Task 2
- Week 3: Tasks 3–4
- Week 4: Task 5, finalize report and submit

## Learning Outcome Alignment
This assignment evaluates **CO5** directly: students integrate reflectance models (Lambertian and Phong),
photometric techniques and shape-from-X reasoning into a working industrial solution, and justify the
choice of method. Together with Modules 1–4 it completes the end-to-end pipeline: image formation and
filtering (Module 1), features (Module 2), geometry and segmentation (Module 3), motion (Module 4) and
shape and material from appearance (Module 5).
