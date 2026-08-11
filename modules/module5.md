# Module 5: Shape from X
**Maps to CO5** — *Design computer vision solutions by integrating shape-from-X methods, reflectance models, and photometric techniques for real-world applications.*

## 1. Light at Surfaces and the Surface Smoothness Constraint (1–2 lectures)

**Content**
- How light interacts with surfaces: reflection, absorption, scattering basics
- Ill-posed nature of shape recovery from a single image; role of smoothness/regularization constraints
- Overview of the "shape-from-X" family of problems

**Industry Illustrations**
- Industrial surface-inspection systems (detecting dents/deformations using controlled lighting)
- Quality control in metal/glass manufacturing using structured lighting

## 2. Shape from Texture (1–2 lectures)

**Content**
- Texture gradient as a depth/orientation cue
- Estimating surface orientation from texture element distortion

**Industry Illustrations**
- Terrain-surface orientation estimation from aerial/satellite texture patterns
- Fabric-drape and garment-shape estimation in fashion-tech applications

## 3. Shape from Color, Motion, and Edges (1–2 lectures)

**Content**
- Color-based shading cues for shape recovery
- Shape-from-motion: recovering structure from a moving camera/object (links back to Module 3's SfM)
- Edge-based shape cues (occluding contours, silhouettes)

**Industry Illustrations**
- Silhouette-based 3D reconstruction in low-cost motion capture (multi-camera silhouette carving)
- E-commerce 360° product-view generation from turntable video (shape-from-motion + silhouette)

## 4. Albedo Estimation (1 lecture)

**Content**
- Separating surface reflectance (albedo) from illumination effects
- Intrinsic image decomposition: image = albedo × shading (conceptual)

**Industry Illustrations**
- Relighting effects in computational photography (portrait mode relighting on smartphones)
- Material/texture classification pipelines that need illumination-invariant surface properties

## 5. Photometric Stereo (2 lectures)

**Content**
- Recovering surface normals using multiple images under varying, known lighting directions
- Surface normal integration to recover full 3D shape
- Assumptions: Lambertian surface, fixed viewpoint, varying illumination

**Industry Illustrations**
- Cultural-heritage artifact digitization (recovering fine surface relief of sculptures/manuscripts)
- Industrial defect detection on reflective/metallic surfaces using multi-light-source rigs

## 6. Phong Model and Reflectance Map (2 lectures)

**Content**
- Phong illumination model: ambient, diffuse, specular components
- Reflectance map: relating surface orientation to observed brightness under the Phong (or Lambertian) model
- Using the reflectance map for shape-from-shading

**Industry Illustrations**
- Realistic rendering in game engines and VFX (Phong/Blinn-Phong shading — foundational to graphics pipelines)
- Shape-from-shading in endoscopic/medical imaging (recovering tissue surface shape from single-camera brightness variation)

---

## Suggested Labs — Module 5

| # | Practical | Concepts Covered |
|---|-----------|-------------------|
| 1 | Implement shape-from-shading on a synthetic Lambertian sphere/object to recover surface normals | Reflectance map, smoothness constraint |
| 2 | Estimate surface orientation from a textured surface image using texture-gradient analysis | Shape from texture |
| 3 | Photometric stereo: given 3–4 images under different known light directions, recover a normal map and reconstruct depth | Photometric Stereo |
| 4 | Implement/visualize the Phong reflectance model for a synthetic 3D object and compare rendered vs real image brightness patterns | Phong Model |
| 5 | Silhouette-based shape recovery from a short turntable video (shape from motion/edges) | Shape from motion/edges |

---
---

-e 
[← Back to index](../index.html)
