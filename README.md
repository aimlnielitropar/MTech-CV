# Computer Vision — DCSA250020

**M.Tech Artificial Intelligence | NIELIT Deemed to be University**
Credits: 3-0-2-4 (Lecture-Tutorial-Practical-Credits)

Course materials for **Computer Vision**, covering digital image formation, feature extraction, multi-view geometry, motion analysis, and shape-from-X methods. This repository hosts the module-wise teaching outlines, industry-linked practicals, quizzes, and assignments used in this course.

▶ **[Open the course site](https://<your-username>.github.io/<your-repo-name>/)** (once GitHub Pages is enabled — see below), or browse `index.html` directly.

---

## Course Outcomes

| CO | Description |
|----|-------------|
| CO1 | Explain the fundamentals of digital image formation, transformations, and low-level image processing techniques such as filtering, enhancement, and restoration. |
| CO2 | Apply various feature extraction and representation methods (edges, corners, histograms, texture, SIFT, SURF, etc.) for image analysis and recognition. |
| CO3 | Analyze depth estimation, multi-view geometry, and segmentation techniques to perform object detection and 3D reconstruction. |
| CO4 | Evaluate motion analysis approaches including optical flow, spatio-temporal modeling, and background subtraction for dynamic scene interpretation. |
| CO5 | Design computer vision solutions by integrating shape-from-X methods, reflectance models, and photometric techniques for real-world applications. |

---

## Repository Structure

```
.
├── index.html                          # Course landing page (linking all modules)
├── README.md                           # You are here
├── modules/
│   ├── module1.md                      # Digital Image Formation & Low-Level Processing
│   ├── module2.md                      # Feature Extraction
│   ├── module3.md                      # Depth Estimation, Multi-Camera Views & Segmentation
│   ├── module4.md                      # Motion Analysis
│   ├── module5.md                      # Shape from X
│   └── capstone_synthesis.md           # Cross-module wrap-up (warehouse-robot case study)
├── notebooks/
│   ├── module1_practical1.ipynb        # Formation, Transformations, Fourier Transform (Colab)
│   └── module1_practical2.ipynb        # Convolution, Enhancement, Restoration, Histograms (Colab)
└── assessments/
    ├── module1_quiz.md                 # 20 MCQ + 5 Fill-in-blank + 5 T/F + 5 Match-the-following
    └── module1_assignment.md           # PCB defect-inspection mini-assignment (industry use case)
```

---

## How to Use This Repository

### For students
1. Start at `index.html` (or the GitHub Pages link above) and work through Modules 1–5 in order.
2. Each module page lists the topics, industry illustrations, and a suggested lab table.
3. Module 1 includes two ready-to-run **Google Colab** notebooks — open them directly:
   - Click the notebook in `notebooks/`, then use **"Open in Colab"** (or `File > Open notebook > GitHub` in Colab and paste this repo's URL).
4. Attempt the quiz and mini-assignment in `assessments/` after completing Module 1.

### For instructors
- All content is plain Markdown/HTML — fork or clone the repo, edit directly, and push updates each semester.
- Notebooks are self-contained: each uses `google.colab.files.upload()` so students can test on their own images, with a commented-out sample-image fallback (`wget` from OpenCV's sample data) if no image is uploaded.
- Additional Colab practicals for Modules 2–5 can be added under `notebooks/` following the same naming convention (`module<N>_practical<M>.ipynb`).

### Enabling GitHub Pages (optional, for a hosted course site)
1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Source**, select the `main` branch and `/ (root)` folder.
4. Your site will be live at `https://<username>.github.io/<repo-name>/` within a few minutes, with `index.html` as the homepage.

---

## References

1. Richard Szeliski, *Computer Vision: Algorithms and Applications*, Springer-Verlag London Limited, 2011.
2. D. A. Forsyth, J. Ponce, *Computer Vision: A Modern Approach*, Pearson Education, 2003.
3. Richard Hartley and Andrew Zisserman, *Multiple View Geometry in Computer Vision*, 2nd Edition, Cambridge University Press, 2004.
4. R.C. Gonzalez and R.E. Woods, *Digital Image Processing*, Addison-Wesley, 1992.
5. K. Fukunaga, *Introduction to Statistical Pattern Recognition*, 2nd Edition, Academic Press/Morgan Kaufmann, 1990.

---

## License / Usage

Course material prepared for internal teaching use at NIELIT Deemed to be University. Students may fork and use for personal study; please retain attribution if redistributing.
