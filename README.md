# Computer Vision — DCSA250020

**M.Tech Artificial Intelligence | NIELIT Deemed to be University**
Credits: 3-0-2-4 (Lecture-Tutorial-Practical-Credits)

Course materials for **Computer Vision**, covering digital image formation, feature extraction, multi-view geometry, motion analysis, and shape-from-X methods. This repository hosts the module-wise teaching outlines, industry-linked practicals, quizzes, and assignments used in this course.

▶ **[Open the course site](https://aimlnielitropar.github.io/MTech-CV/)** .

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
│   ├── 2 Practicals for each module  
└── assessments/
    ├── module_quiz.md                 # 20 MCQ + 5 Fill-in-blank + 5 T/F + 5 Match-the-following
    └── module_assignment.md           # PCB defect-inspection mini-assignment (industry use case)
```

---

## How to Use This Repository

### For students
1. Start at `index.html` (or the GitHub Pages link above) and work through Modules 1–5 in order.
2. Each module page lists the topics, industry illustrations, and a suggested lab table.
3. Module 1 includes two ready-to-run **Google Colab** notebooks — open them directly:
   - Click the notebook in `notebooks/`, then use **"Open in Colab"** (or `File > Open notebook > GitHub` in Colab and paste this repo's URL).
4. Attempt the quiz and mini-assignment in `assessments/` after completing Module 1.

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
