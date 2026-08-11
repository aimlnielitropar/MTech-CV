# MINI-ASSIGNMENT: Industrial PCB Defect Inspection Pipeline

## Title
**Building a Low-Level Vision Preprocessing Pipeline for Automated PCB Defect Inspection**

## Industry Context (share this with students)
Automated Optical Inspection (AOI) systems are used on every major electronics assembly line (Foxconn, Flex, Jabil, and Indian EMS players like Dixon Technologies, Syrma SGS) to catch PCB defects — missing components, solder bridges, short circuits, scratches, misalignment — at production speed, since manual inspection cannot scale to modern throughput. Before any defect classifier (deep learning or otherwise) runs, **every AOI system depends on a robust low-level preprocessing pipeline** — exactly what Module 1 covers. This assignment asks students to build that preprocessing stage and justify each design decision the way a vision engineer would in industry.

## Dataset
Use a publicly available PCB defect dataset, for example:
- **DeepPCB** (open-source, GitHub) — paired template/defective PCB images
- **PCB-DATASET (Open Lab on Human Robot Interaction, Peking University)** — 6 defect classes (missing hole, mouse bite, open circuit, short, spur, spurious copper)
- Alternative: students may substitute any real "defective product" dataset (fabric defect, casting defect, or surface-crack datasets) with instructor approval — but PCB is strongly recommended for direct industry relevance.

Each student/team must select **at least 5 images**: a mix of defective and non-defective boards, and ideally images with visible acquisition issues (tilt, uneven lighting, noise) to make the pipeline meaningful.

## Assignment Tasks

### Task 1 — Image Formation Analysis (10 marks)
- Load the chosen PCB images and report: resolution, bit-depth, color space.
- Convert each image to grayscale, HSV, and YCbCr; briefly explain **which color space would a real AOI system prefer** for detecting copper-trace vs solder-mask defects, and why.
- Simulate reduced bit-depth (8→4→2 bits) and discuss at what point defect visibility is lost — relate this to why AOI cameras use high bit-depth sensors.

### Task 2 — Geometric Correction (15 marks)
- If any PCB image is captured at an angle (or artificially tilt one using a projective warp), apply a **homography-based perspective correction** to align it to a top-down reference view — mirroring how AOI systems register a captured board against a reference template.
- Justify why **affine** correction alone would be insufficient if the camera is not perfectly perpendicular to the board.

### Task 3 — Frequency-Domain Analysis (15 marks)
- Compute and visualize the FFT magnitude spectrum of a PCB image.
- Apply a high-pass filter to isolate trace edges/fine defects, and a low-pass filter to suggest what gets lost (fine solder-bridge defects, small scratches).
- Discuss: why might a real AOI pipeline avoid aggressive low-pass filtering despite it reducing sensor noise?

### Task 4 — Convolution-Based Enhancement (15 marks)
- Apply Gaussian smoothing to reduce acquisition noise, then apply a Laplacian/unsharp-mask filter to sharpen trace edges.
- Compare defect visibility (qualitatively, with side-by-side crops) before and after this two-stage filtering.
- Justify the **order** of operations (smoothing before sharpening) — what happens if reversed?

### Task 5 — Contrast Enhancement & Histogram Processing (15 marks)
- Apply global histogram equalization and CLAHE separately on a PCB image with uneven illumination (simulate this by darkening one half of the image if a naturally uneven-lit sample isn't available).
- Compare and justify which method an AOI system should use in production, referencing what happens to noise in uniformly dark/copper regions.

### Task 6 — Noise Modeling & Restoration (15 marks)
- Add simulated Gaussian noise and salt-and-pepper noise separately to a clean PCB image (to mimic sensor noise / dust-particle interference on the lens).
- Restore using an appropriate filter for each noise type (median for salt-and-pepper, Gaussian/Wiener for Gaussian noise) and justify the filter choice with reference to the noise statistics.

### Task 7 — Pipeline Justification Report (15 marks)
Write a 1–2 page technical justification (as if documenting a production AOI preprocessing module) covering:
- The exact **order** of operations you would deploy in production (formation → correction → filtering → enhancement → restoration) and why that order matters
- Trade-offs made (e.g., speed vs quality, noise removal vs detail preservation)
- One paragraph: how this low-level pipeline would feed into Module 2's feature extraction (edges/SIFT) for actual defect classification

## Deliverables
1. Google Colab notebook (`.ipynb`) with all code, outputs, and inline markdown explanations for Tasks 1–6
2. A short technical report (PDF, 1–2 pages) for Task 7
3. A one-slide summary (optional but recommended) showing "before vs after" pipeline output on one defect image, suitable for a stand-up/demo presentation — mirrors how engineers present pipeline results to a team

## Evaluation Rubric

| Criterion | Weight |
|---|---|
| Correctness of implementation (Tasks 1–6) | 50% |
| Depth of technical justification / industry reasoning (Task 7) | 25% |
| Code quality, documentation, and reproducibility | 15% |
| Presentation clarity (report + optional slide) | 10% |

## Suggested Timeline
- Week 1: Dataset selection, Tasks 1–2
- Week 2: Tasks 3–4
- Week 3: Tasks 5–6, begin report
- Week 4: Finalize report and submit

## Learning Outcome Alignment
This assignment directly evaluates **CO1** and reinforces the transition into **CO2** (feature extraction), by requiring students to reason about preprocessing choices the way a real computer vision/AOI engineer would — not just apply functions, but justify *why* each low-level operation belongs (or doesn't) in a production defect-inspection pipeline.
