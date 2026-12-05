# Module 5: Shape from X
### Detailed Teaching Outline — M.Tech Computer Vision (DCSA250020)

**Maps to CO5** — *Design computer vision solutions by integrating shape-from-X methods, reflectance models, and photometric techniques for real-world applications.*

---

## 1. Light at Surfaces (2 lectures)

**Content**
- Radiometry in one page: irradiance, radiance, the image-formation chain light source → surface → camera
- Surface geometry: normal **n**, light direction **l**, view direction **v**; the angles that control brightness
- Reflectance: the BRDF idea; **Lambertian** (diffuse) surfaces — brightness ∝ albedo × (n·l), independent of viewpoint; **specular** surfaces — mirror-like, view-dependent; real surfaces = diffuse + specular
- The "shape from X" family: why one image gives brightness but we want 3D, and which cue (shading, texture, motion, silhouette, multiple lights, stereo) suits which situation

**Industry Illustrations**
- Controlled-lighting surface inspection on metal, glass and plastic parts (dents and scratches show up only under the right light direction)
- Computer graphics and VFX: physically based rendering is the forward model that shape-from-X inverts
- Medical endoscopy, where a single moving light source and camera make shading the main depth cue

## 2. The Surface Smoothness Constraint (2 lectures)

**Content**
- Ill-posed inverse problems: one brightness value per pixel, two unknown surface-gradient components (p, q)
- Regularization: prefer smooth surfaces — energy E = Σ (I − R(p,q))² + λ·(smoothness); the role of λ (noise vs over-smoothing)
- Integrability: p = ∂z/∂x and q = ∂z/∂y must come from one surface (∂p/∂y = ∂q/∂x); enforcing it by integrating the gradient field
- Boundary conditions (occluding contours, known normals) and the **convex/concave ambiguity** of single-light shading
- Where else smoothness priors appear: optical flow (Horn–Schunck, Module 4), MRF segmentation (Module 3), denoising

**Industry Illustrations**
- Depth refinement in phone portrait mode: fusing coarse depth with shading-based detail
- Face and body shape recovery for AR try-on and avatars
- Relief reconstruction from single images in heritage and archaeology (inscriptions, coins)

## 3. Shape from Texture (2 lectures)

**Content**
- Assumption: texture elements ("texels") are statistically homogeneous on the surface, so their image distortion reveals surface orientation
- Cues: **foreshortening** (circular texels become ellipses; axis ratio ≈ cos σ), **size gradient** (perspective), and **density gradient**
- Slant σ (angle between surface normal and viewing direction) and tilt τ (direction in which the surface recedes); estimating them from ellipse aspect ratio and major-axis orientation
- Limits: non-homogeneous textures (a brick wall with irregular bricks), weak or absent texture

**Industry Illustrations**
- Terrain and field-slope estimation from aerial or drone texture
- Road-surface and floor-plane estimation for robots and driver assistance
- Garment and fabric drape analysis in fashion-tech

## 4. Shape from Color, Motion and Edges (3 lectures)

**Content**
- **Color:** the dichromatic reflection model — pixel colour = body (diffuse) colour × shading + illuminant colour × specular; separating the two gives a clean diffuse image for shading methods, and the specular highlight position gives the normal directly (the normal at a highlight bisects l and v)
- **Motion:** structure from motion under orthographic projection — the Tomasi–Kanade factorization: centred 2F×P measurement matrix has rank 3, SVD gives motion and shape up to an affine ambiguity, resolved with orthonormality constraints (links to Module 3's multi-view reconstruction and Module 4's tracking)
- **Edges / silhouettes:** occluding contours and the **visual hull** (intersection of silhouette cones); more views tighten the hull but concavities can never be recovered

**Industry Illustrations**
- Specular-highlight removal in photography and e-commerce product capture
- Turntable-based 360° product models (shape from silhouette + motion) for online retail
- Low-cost markerless motion capture from multi-camera silhouettes; match-moving with factorization methods

## 5. Albedo Estimation (1–2 lectures)

**Content**
- Intrinsic image model: image = albedo × shading; why separating them matters (shadows are not texture, texture is not shape)
- Single-image heuristics: shading is smooth, albedo changes sharply (Retinex idea; log-domain high-pass / homomorphic filtering) — and where it fails (halos, shading edges, textured surfaces)
- Photometric stereo gives albedo for free as the length of the recovered vector ρ·n
- Albedo as an illumination-invariant material signature

**Industry Illustrations**
- Relighting and virtual try-on in computational photography
- Material and texture capture for game and film assets (albedo maps for PBR pipelines)
- Illumination-robust surface and print-defect detection

## 6. Photometric Stereo (3 lectures)

**Content**
- Setup: fixed camera and object, K images under K different known light directions
- Lambertian model per pixel: I_k = ρ (n·l_k) → I = L g with g = ρ n; least-squares solution g = (LᵀL)⁻¹ Lᵀ I; ρ = |g|, n = g/|g|; minimum K = 3
- Choosing lights (spread in azimuth, moderate elevation), noise sensitivity, conditioning of L
- Shadows and specular highlights break the Lambertian assumption: per-pixel valid-observation masks, dropping brightest/darkest samples, robust estimators
- Normal integration to depth (Frankot–Chellappa FFT method; Poisson solvers); uncalibrated photometric stereo and the generalized bas-relief ambiguity (conceptual)
- Evaluation: mean angular error on benchmarks (DiLiGenT)

**Industry Illustrations**
- Inline inspection of machined, stamped and embossed parts, coins, labels and seals (multi-light photometric stereo tools from machine-vision vendors)
- Cultural-heritage digitization of reliefs, manuscripts and sculptures
- Skin and cosmetics imaging; forensic imaging of tool marks and footprints

## 7. Phong Model and Reflectance Map (3 lectures)

**Content**
- **Phong model:** I = k_a + k_d (n·l) + k_s (r·v)^α — ambient, diffuse and specular terms; shininess exponent α; Blinn–Phong variant using the half vector
- **Reflectance map** R(p, q): brightness as a function of surface gradient for a fixed light and viewer; the Lambertian map R = (1 + p·p_s + q·q_s) / (√(1+p²+q²) √(1+p_s²+q_s²)) and its iso-brightness contours (conics in gradient space)
- The image irradiance equation E(x, y) = R(p, q) and what a single pixel tells us: a curve of possible gradients, not a point
- Using the reflectance map for shape from shading (characteristic strips, variational methods) and for photometric stereo (intersecting curves from several lights)

**Industry Illustrations**
- Real-time shading in game engines and GPUs (Phong/Blinn–Phong are the foundation of the graphics pipeline)
- Differentiable rendering and inverse graphics in modern 3D reconstruction (NeRF-style and neural relighting build on these reflectance models)
- Material-aware inspection: choosing light angles that make specular defects visible

---

## Suggested Labs — Module 5

| # | Practical | Concepts Covered |
|---|-----------|-------------------|
| 1 | Render a surface with Lambertian and Phong models under different lights | Light at surfaces, Phong model |
| 2 | Plot Lambertian and Phong reflectance maps and iso-brightness contours | Reflectance map |
| 3 | Shape from shading with a smoothness prior; effect of λ | Smoothness constraint |
| 4 | Photometric stereo: normals, albedo, depth; effect of the number of lights | Photometric stereo |
| 5 | Specular highlights vs Lambertian assumption; robust photometric stereo | Phong model, robustness |
| 6 | Albedo estimation: single-image homomorphic filtering vs photometric stereo | Albedo estimation |
| 7 | Shape from texture: slant from ellipse aspect ratio, texture gradient | Shape from texture |
| 8 | Dichromatic separation and highlight-based normal estimation | Shape from color |
| 9 | Tomasi–Kanade factorization from tracked points | Shape from motion |
| 10 | Visual hull from silhouettes; effect of the number of views and of concavities | Shape from edges |

Below, **Practical 1** and **Practical 2** together cover the *complete* module. Both run offline on synthetic data with known ground truth, so every result can be checked numerically.

---
---

## Practical 1 (Google Colab): Reflectance, Shape from Shading, Photometric Stereo & Albedo

**Covers:** Lambertian and Phong rendering → reflectance map → shape from shading with a smoothness constraint → photometric stereo with depth integration → specular failure and robust fix → albedo estimation

```python
# ============================================================
# CV Module 5 - Practical 1
# Light at Surfaces, Reflectance Map, Shape from Shading, Photometric Stereo, Albedo
# Run on Google Colab (fully synthetic, ground truth known)
# ============================================================

!pip install numpy matplotlib scipy -q

import numpy as np
import matplotlib.pyplot as plt
from scipy import sparse
from scipy.optimize import minimize
from scipy.ndimage import gaussian_filter, binary_erosion

def show(images, titles, cmap='gray', figsize=(16, 4)):
    plt.figure(figsize=figsize)
    for i, (im, t) in enumerate(zip(images, titles)):
        plt.subplot(1, len(images), i + 1)
        plt.imshow(im, cmap=cmap); plt.title(t); plt.axis('off')
    plt.tight_layout(); plt.show()

def unit(v):
    v = np.asarray(v, float)
    return v / np.linalg.norm(v)

# ============================================================
# PART A: A test surface and the Lambertian / Phong reflectance models
# ============================================================
N = 96
yy, xx = np.mgrid[0:N, 0:N].astype(float)
def gauss(cx, cy, s, h):
    return h * np.exp(-((xx - cx) ** 2 + (yy - cy) ** 2) / (2 * s ** 2))
Z_true = gauss(34, 38, 12, 20) + gauss(64, 58, 11, -13) + gauss(62, 28, 9, 11)   # hill, dent, hill

def normals_from_depth(Z):
    q, p = np.gradient(Z)                 # np.gradient returns d/dy first, then d/dx
    n = np.dstack([-p, -q, np.ones_like(Z)])
    return n / np.linalg.norm(n, axis=2, keepdims=True), p, q

def lambertian(n, l, albedo=1.0, ambient=0.0):
    # I = albedo * (n . l), clipped at 0 (attached shadow)
    return albedo * (ambient + (1 - ambient) * np.clip(n @ unit(l), 0, None))

def phong(n, l, v=(0, 0, 1), ka=0.05, kd=0.7, ks=0.6, shininess=30):
    # I = ka + kd (n.l) + ks (r.v)^alpha,  r = 2(n.l)n - l
    l, v = unit(l), unit(v)
    ndl = n @ l
    r = 2 * ndl[..., None] * n - l
    spec = np.clip(r @ v, 0, None) ** shininess * (ndl > 0)
    return ka + kd * np.clip(ndl, 0, None) + ks * spec

n_true, p_true, q_true = normals_from_depth(Z_true)
lights = {"light from left": (-0.7, 0.0, 0.7), "light from top": (0.0, -0.7, 0.7), "light from right": (0.7, 0.0, 0.7)}
show([Z_true] + [lambertian(n_true, l) for l in lights.values()],
     ["True depth (hill, dent, hill)"] + [f"Lambertian, {k}" for k in lights], figsize=(18, 4))
show([lambertian(n_true, (0.4, -0.3, 0.9)), phong(n_true, (0.4, -0.3, 0.9), shininess=10),
      phong(n_true, (0.4, -0.3, 0.9), shininess=80)],
     ["Lambertian only", "Phong, shininess 10 (broad highlight)", "Phong, shininess 80 (tight highlight)"])
print("The same surface looks completely different under different lights -- the brightness we measure")
print("mixes shape, material and lighting. Shape-from-X methods separate them using extra constraints.")

# ============================================================
# PART B: Reflectance map R(p, q) and iso-brightness contours in gradient space
# ============================================================
pp, qq = np.meshgrid(np.linspace(-2, 2, 400), np.linspace(-2, 2, 400))
n_grid = np.dstack([-pp, -qq, np.ones_like(pp)])
n_grid /= np.linalg.norm(n_grid, axis=2, keepdims=True)
l_map = unit((0.4, 0.3, 0.9))
ps, qs = -l_map[0] / l_map[2], -l_map[1] / l_map[2]            # source position in gradient space

R_lamb = lambertian(n_grid, l_map)
R_phong = phong(n_grid, l_map, shininess=30)
fig, axs = plt.subplots(1, 2, figsize=(11, 5))
for ax, R, name in zip(axs, [R_lamb, R_phong], ["Lambertian reflectance map", "Phong reflectance map"]):
    cs = ax.contour(pp, qq, R, levels=np.linspace(0.1, 0.95, 10), cmap='viridis')
    ax.clabel(cs, fontsize=7); ax.plot(ps, qs, 'r*', markersize=12, label="light source (ps, qs)")
    ax.set_title(name + "\n(each curve = one brightness value)"); ax.set_xlabel("p = dz/dx"); ax.set_ylabel("q = dz/dy")
    ax.set_aspect('equal'); ax.legend(loc='lower left', fontsize=8)
plt.tight_layout(); plt.show()
print("A single pixel's brightness fixes only a CURVE of possible (p, q): one equation, two unknowns.")
print("Shape from shading adds a smoothness prior (Part C); photometric stereo adds more lights (Part D).")

# ============================================================
# PART C: Shape from shading with the surface smoothness constraint
# minimise  E(z) = sum (I - R(p,q))^2 + lambda * ||Laplacian(z)||^2
# ============================================================
ps_, qs_ = 0.4, 0.3
l_sfs = unit([-ps_, -qs_, 1.0])
I_sfs = lambertian(n_true, l_sfs)

D1 = sparse.diags([-1.0, 1.0], [0, 1], shape=(N, N), dtype=float).tolil(); D1[-1, :] = 0; D1 = D1.tocsr()
D2 = sparse.diags([1.0, -2.0, 1.0], [-1, 0, 1], shape=(N, N), dtype=float).tolil()
D2[0, :2] = [-1, 1]; D2[-1, -2:] = [1, -1]; D2 = D2.tocsr()
Id = sparse.identity(N, format="csr")
Dx = sparse.kron(Id, D1).tocsr(); Dy = sparse.kron(D1, Id).tocsr()
Lap = (sparse.kron(Id, D2) + sparse.kron(D2, Id)).tocsr()
LtL = (Lap.T @ Lap).tocsr()

def sfs_energy(zv, lam):
    p, q = Dx @ zv, Dy @ zv
    s_ = np.sqrt(1 + ps_ ** 2 + qs_ ** 2)
    nrm = np.sqrt(1 + p ** 2 + q ** 2)
    num = 1 + p * ps_ + q * qs_
    R = num / (nrm * s_)
    lit = R > 0
    res = I_sfs.ravel() - np.where(lit, R, 0)
    Rp = (ps_ * nrm ** 2 - num * p) / (nrm ** 3 * s_) * lit
    Rq = (qs_ * nrm ** 2 - num * q) / (nrm ** 3 * s_) * lit
    E = (res ** 2).sum() + lam * zv @ (LtL @ zv)
    grad = Dx.T @ (-2 * res * Rp) + Dy.T @ (-2 * res * Rq) + 2 * lam * (LtL @ zv)
    return E, grad

zt = Z_true - Z_true.mean()
results = []
for lam in [0.01, 0.1, 1.0, 10.0]:
    out = minimize(sfs_energy, np.zeros(N * N), args=(lam,), jac=True, method="L-BFGS-B", options={"maxiter": 800})
    z = out.x.reshape(N, N); z -= z.mean()
    err = min(np.sqrt(((z - zt) ** 2).mean()), np.sqrt(((-z - zt) ** 2).mean()))   # allow convex/concave flip
    results.append((lam, z, err))
    print(f"lambda = {lam:5.2f}   depth RMSE = {err:5.2f}  (true depth range {zt.min():.1f} .. {zt.max():.1f})")

show([I_sfs, zt] + [r[1] for r in results],
     ["Input image (one light)", "True depth"] + [f"SFS, lambda={r[0]}  (RMSE {r[2]:.2f})" for r in results],
     cmap='viridis', figsize=(20, 3.6))
print("Small lambda: noisy, ambiguity-prone depth. Large lambda: over-smoothed, relief flattened.")
print("The smoothness constraint turns an ill-posed problem into a solvable one, at the cost of a bias.")

# ============================================================
# PART D: Photometric stereo -- normals, albedo, depth
# ============================================================
def integrate_gradients(p, q):
    # Frankot-Chellappa: least-squares integrable surface from a gradient field, via FFT
    H, W = p.shape
    wx = np.fft.fftfreq(W) * 2 * np.pi; wy = np.fft.fftfreq(H) * 2 * np.pi
    WX, WY = np.meshgrid(wx, wy)
    P, Q = np.fft.fft2(p), np.fft.fft2(q)
    den = WX ** 2 + WY ** 2; den[0, 0] = 1
    Zf = (-1j * WX * P - 1j * WY * Q) / den
    Zf[0, 0] = 0
    return np.real(np.fft.ifft2(Zf))

def make_lights(K, slant_deg=40):
    az = np.linspace(0, 2 * np.pi, K, endpoint=False) + 0.3
    s = np.deg2rad(slant_deg)
    return np.stack([np.sin(s) * np.cos(az), np.sin(s) * np.sin(az), np.cos(s) * np.ones(K)], axis=1)

def photometric_stereo(Is, L, shadow_thr=0.02, drop_brightest=0):
    K, H, W = Is.shape
    G = np.zeros((H * W, 3))
    obs = Is.reshape(K, -1)
    for i in range(obs.shape[1]):
        o = obs[:, i]
        valid = o > shadow_thr                                     # ignore shadowed observations
        if drop_brightest and valid.sum() > 3 + drop_brightest:   # ignore likely specular outliers
            idx = np.where(valid)[0]
            idx = idx[np.argsort(o[idx])[:-drop_brightest]]
            valid = np.zeros(K, bool); valid[idx] = True
        if valid.sum() >= 3:
            G[i] = np.linalg.lstsq(L[valid], o[valid], rcond=None)[0]
    G = G.reshape(H, W, 3)
    rho = np.linalg.norm(G, axis=2)
    return G / (rho[..., None] + 1e-9), rho

def angular_error(n, nt):
    return np.degrees(np.arccos(np.clip((n * nt).sum(2), -1, 1))).mean()

def depth_from_normals(n):
    nz = np.clip(n[..., 2], 1e-3, None)
    return integrate_gradients(-n[..., 0] / nz, -n[..., 1] / nz)

albedo_true = np.where(((xx // 12).astype(int) + (yy // 12).astype(int)) % 2 == 0, 0.9, 0.4)   # checkerboard paint
rng = np.random.default_rng(0)

print("\nPhotometric stereo (Lambertian, noise sigma=0.01, shadows included):")
ps_out = {}
for K in [3, 4, 6, 8]:
    L = make_lights(K)
    Is = np.stack([albedo_true * np.clip(n_true @ l, 0, None) for l in L]) + rng.normal(0, 0.01, (K, N, N))
    Is = np.clip(Is, 0, None)
    n_est, rho = photometric_stereo(Is, L)
    z_est = depth_from_normals(n_est)
    rmse = np.sqrt(((z_est - zt) ** 2).mean())
    ps_out[K] = (n_est, rho, z_est, Is)
    print(f"  K={K} lights: mean angular error {angular_error(n_est, n_true):5.2f} deg | "
          f"albedo corr {np.corrcoef(rho.ravel(), albedo_true.ravel())[0, 1]:.3f} | depth RMSE {rmse:.2f}")

n_e, rho_e, z_e, Is_e = ps_out[6]
show([Is_e[0], Is_e[2], (n_e + 1) / 2, rho_e, z_e],
     ["Input image (light 1 of 6)", "Input image (light 3 of 6)", "Recovered normal map", "Recovered albedo (|g|)", "Integrated depth"],
     cmap='viridis', figsize=(20, 3.6))
print("Three lights is the minimum; more lights average noise and cover shadowed pixels.")
print("Albedo comes for free: it is the length of the recovered vector g = rho * n.")

# ============================================================
# PART E: Phong specular highlights break the Lambertian assumption -> robust fix
# ============================================================
L8 = make_lights(8)
Is_phong = np.stack([phong(n_true, l) for l in L8])
n_naive, _ = photometric_stereo(Is_phong, L8)
n_robust, _ = photometric_stereo(Is_phong, L8, drop_brightest=2)
print(f"\nSurface with Phong specular highlights, 8 lights, Lambertian solver:")
print(f"  naive  (use all observations)         angular error {angular_error(n_naive, n_true):.2f} deg")
print(f"  robust (drop 2 brightest per pixel)   angular error {angular_error(n_robust, n_true):.2f} deg")
show([Is_phong[0], np.degrees(np.arccos(np.clip((n_naive * n_true).sum(2), -1, 1))),
      np.degrees(np.arccos(np.clip((n_robust * n_true).sum(2), -1, 1)))],
     ["One input image (note highlights)", "Naive angular error map (deg)", "Robust angular error map (deg)"],
     cmap='magma', figsize=(14, 4))
print("Highlights are view/light-dependent and violate n.l shading; discarding the brightest samples (or")
print("fitting a robust/Phong model) is the standard remedy for shiny industrial parts.")

# ============================================================
# PART F: Albedo estimation -- single-image intrinsic decomposition vs photometric stereo
# ============================================================
l_front = unit([0.2, 0.2, 0.96])
shading = 0.05 + 0.95 * np.clip(n_true @ l_front, 0, None)
I_one = albedo_true * shading                       # image = albedo x shading (checker paint on bumpy surface)
logI = np.log(I_one + 1e-3)
albedo_homo = np.exp(logI - gaussian_filter(logI, 6))        # shading is smooth, so high-pass in log domain keeps albedo
albedo_homo /= albedo_homo.mean()

def within_region_spread(est):
    # Std of log(estimate) inside regions that truly have constant albedo; 0 = shading fully removed
    out = []
    for a in (0.9, 0.4):
        m = binary_erosion(albedo_true == a, iterations=2)
        out.append(np.log(est[m] + 1e-3).std())
    return float(np.mean(out))

rho_ps = ps_out[4][1]
print("\nResidual shading inside constant-albedo regions (lower = better):")
print(f"  raw image                         {within_region_spread(I_one):.3f}")
print(f"  single-image homomorphic filter   {within_region_spread(albedo_homo):.3f}")
print(f"  photometric stereo (4 lights)     {within_region_spread(rho_ps):.3f}")
show([I_one, albedo_homo, rho_ps, albedo_true],
     ["Image = albedo x shading", "Homomorphic estimate", "Photometric-stereo albedo", "True albedo"], figsize=(16, 4))
print("The single-image filter removes most shading but leaves halos at paint edges and fails if shading")
print("has sharp edges or the albedo is smooth. Multiple lights (photometric stereo) solve it exactly.")
```

---

## Practical 2 (Google Colab): Shape from Texture, Color, Motion & Edges

**Covers:** slant from texel foreshortening and texture gradient → dichromatic separation and highlight-based normals → Tomasi–Kanade factorization → visual hull from silhouettes

```python
# ============================================================
# CV Module 5 - Practical 2
# Shape from Texture, Color, Motion and Edges
# Run on Google Colab (fully synthetic, ground truth known)
# ============================================================

!pip install opencv-python-headless numpy matplotlib -q

import cv2
import numpy as np
import matplotlib.pyplot as plt

def unit(v):
    v = np.asarray(v, float)
    return v / np.linalg.norm(v)

# ============================================================
# PART A: Shape from texture -- slant from foreshortening, texture gradient
# ============================================================
def render_textured_plane(slant_deg, size=400, f=500.0, dist=4.0, texel_r=0.07, n_texels=220, seed=0):
    # Circular texels of equal size on a plane rotated by `slant` about the horizontal axis, seen in perspective
    rng = np.random.default_rng(seed)
    s = np.deg2rad(slant_deg)
    img = np.zeros((size, size), np.uint8)
    centers, tries = [], 0
    while len(centers) < n_texels and tries < 20000:
        tries += 1
        c = rng.uniform(-1.6, 1.6, 2)
        if all(np.hypot(*(c - o)) > 2.6 * texel_r for o in centers):
            centers.append(c)
    th = np.linspace(0, 2 * np.pi, 32, endpoint=False)
    for cx, cy in centers:
        X = cx + texel_r * np.cos(th); Y = cy + texel_r * np.sin(th)
        Zc = dist + Y * np.sin(s)                       # lower part of the plane is farther away
        u = f * X / Zc + size / 2
        v = f * (Y * np.cos(s)) / Zc + size / 2
        cv2.fillPoly(img, [np.stack([u, v], axis=1).astype(np.int32)], 255)
    return img

def analyse_texels(img):
    # Per-texel centroid, area, axis ratio (minor/major) and major-axis orientation from image moments
    n, lab, stats, cent = cv2.connectedComponentsWithStats((img > 127).astype(np.uint8))
    H, W = img.shape
    rows = []
    for j in range(1, n):
        x, y, w, h, a = stats[j]
        if a < 25 or x == 0 or y == 0 or x + w >= W or y + h >= H:
            continue
        m = cv2.moments((lab[y:y + h, x:x + w] == j).astype(np.uint8), binaryImage=True)
        mu20, mu02, mu11 = m["mu20"] / m["m00"], m["mu02"] / m["m00"], m["mu11"] / m["m00"]
        common = np.sqrt(4 * mu11 ** 2 + (mu20 - mu02) ** 2)
        l1, l2 = 0.5 * (mu20 + mu02 + common), 0.5 * (mu20 + mu02 - common)
        rows.append((cent[j][0], cent[j][1], a, np.sqrt(max(l2, 1e-9) / l1),
                     np.degrees(0.5 * np.arctan2(2 * mu11, mu20 - mu02))))
    return np.array(rows)

fig, axs = plt.subplots(1, 3, figsize=(15, 5))
print("Shape from texture (central texels): slant = arccos(minor/major axis)")
for ax, sl in zip(axs, [20, 40, 60]):
    img = render_textured_plane(sl)
    r = analyse_texels(img)
    c = img.shape[0] / 2
    central = r[(np.abs(r[:, 0] - c) < 0.25 * img.shape[0]) & (np.abs(r[:, 1] - c) < 0.25 * img.shape[0])]
    est = np.degrees(np.arccos(np.clip(np.median(central[:, 3]), 0, 1)))
    area_slope = np.polyfit(r[:, 1], r[:, 2], 1)[0]
    print(f"  true slant {sl:2d} deg -> estimated {est:5.1f} deg | major-axis orientation {np.median(central[:, 4]):5.1f} deg "
          f"(0 = horizontal, so tilt is vertical) | texel-area change per image row {area_slope:+.3f} px^2")
    ax.imshow(img, cmap='gray'); ax.set_title(f"True slant {sl} deg, estimated {est:.1f} deg"); ax.axis('off')
plt.tight_layout(); plt.show()
print("Two cues: (1) foreshortening -> axis ratio gives slant, major-axis direction gives tilt;")
print("(2) texture gradient -> texel area shrinks steadily with distance, and the rate grows with slant.")
print("Assumes texels are really identical and isotropic; irregular textures break this.")

# ============================================================
# PART B: Shape from color -- dichromatic model: separate diffuse and specular, locate the highlight normal
# ============================================================
N = 128
yy, xx = np.mgrid[0:N, 0:N].astype(float)
Rs = 50
r2 = (xx - N / 2) ** 2 + (yy - N / 2) ** 2
inside = r2 < Rs ** 2
nrm = np.dstack([xx - N / 2, yy - N / 2, np.sqrt(np.clip(Rs ** 2 - r2, 0, None))]) / Rs
nrm[~inside] = [0, 0, 1]
l_dir, v_dir = unit([0.4, -0.3, 0.9]), np.array([0, 0, 1.0])
body = np.array([0.9, 0.25, 0.2])                                  # a red painted sphere
ndl = np.clip(nrm @ l_dir, 0, None)
refl = 2 * (nrm @ l_dir)[..., None] * nrm - l_dir
spec = np.clip(refl @ v_dir, 0, None) ** 40 * (nrm @ l_dir > 0)
shading_true = 0.08 + 0.85 * ndl
img = np.clip(shading_true[..., None] * body + 0.9 * spec[..., None], 0, 1) * inside[..., None]

# Dichromatic model: pixel = alpha * body_colour + beta * illuminant_colour (white)
lum = img.mean(axis=2)
body_pixels = inside & (lum < np.percentile(lum[inside], 70))      # darker pixels: assume no highlight
b_dir = unit((img[body_pixels] / (np.linalg.norm(img[body_pixels], axis=1, keepdims=True) + 1e-9)).mean(axis=0))
A = np.stack([b_dir, unit([1, 1, 1])], axis=1)
coef = np.linalg.lstsq(A, img.reshape(-1, 3).T, rcond=None)[0]
diffuse = coef[0].reshape(N, N) * inside
specular = np.clip(coef[1].reshape(N, N), 0, None) * inside

iy, ix = np.unravel_index(np.argmax(specular), specular.shape)
bisector = unit(l_dir + v_dir)
err = np.degrees(np.arccos(np.clip(nrm[iy, ix] @ bisector, -1, 1)))
print(f"\nEstimated body colour direction {np.round(b_dir, 3)} (true {np.round(unit(body), 3)})")
print(f"Highlight peak at pixel ({ix}, {iy}); true normal there {np.round(nrm[iy, ix], 2)}, "
      f"light/view bisector {np.round(bisector, 2)} -> angle {err:.1f} deg")
print(f"Correlation of recovered diffuse image with true Lambertian shading: "
      f"{np.corrcoef(diffuse[inside], shading_true[inside])[0, 1]:.3f}")
fig, axs = plt.subplots(1, 3, figsize=(13, 4))
for ax, im, t in zip(axs, [img, diffuse, specular], ["Input (diffuse + highlight)", "Diffuse component", "Specular component"]):
    ax.imshow(im, cmap=None if im.ndim == 3 else 'gray'); ax.set_title(t); ax.axis('off')
plt.tight_layout(); plt.show()
print("The diffuse image is a clean Lambertian input for shape from shading / photometric stereo, and the")
print("highlight position gives one exact normal: it bisects the light and view directions.")

# ============================================================
# PART C: Shape from motion -- Tomasi-Kanade factorization (orthographic)
# ============================================================
rng = np.random.default_rng(1)
P, F = 60, 12
S_true = rng.normal(size=(3, P)) * np.array([[1.0], [0.6], [0.4]])
S_true -= S_true.mean(axis=1, keepdims=True)

def rot(axis, ang):
    c, s = np.cos(ang), np.sin(ang)
    return [np.array([[1, 0, 0], [0, c, -s], [0, s, c]]), np.array([[c, 0, s], [0, 1, 0], [-s, 0, c]]),
            np.array([[c, -s, 0], [s, c, 0], [0, 0, 1]])][axis]

W = np.zeros((2 * F, P))                          # rows: x-coords of all frames, then y-coords
for f in range(F):
    Rf = rot(0, 0.15 * f) @ rot(1, 0.2 * f + 0.1) @ rot(2, 0.05 * f)
    W[f], W[F + f] = Rf[0] @ S_true, Rf[1] @ S_true        # orthographic projection keeps first two rows
W += rng.normal(0, 0.01, W.shape)                          # tracking noise
Wc = W - W.mean(axis=1, keepdims=True)                     # register to centroid

U, s, Vt = np.linalg.svd(Wc, full_matrices=False)
print(f"\nSingular values of the centred measurement matrix: {np.round(s[:6], 3)}  (rank ~3: structure x motion)")
M_hat = U[:, :3] * np.sqrt(s[:3])
S_hat = np.sqrt(s[:3])[:, None] * Vt[:3]

def metric_row(a, b):
    return [a[0] * b[0], a[0] * b[1] + a[1] * b[0], a[0] * b[2] + a[2] * b[0],
            a[1] * b[1], a[1] * b[2] + a[2] * b[1], a[2] * b[2]]
rows, rhs = [], []
for f in range(F):                                          # camera axes must be unit length and orthogonal
    i_, j_ = M_hat[f], M_hat[F + f]
    rows += [metric_row(i_, i_), metric_row(j_, j_), metric_row(i_, j_)]
    rhs += [1, 1, 0]
sol = np.linalg.lstsq(np.array(rows), np.array(rhs), rcond=None)[0]
Lm = np.array([[sol[0], sol[1], sol[2]], [sol[1], sol[3], sol[4]], [sol[2], sol[4], sol[5]]])   # L = Q Q^T
ev, evec = np.linalg.eigh(Lm)
Q = evec @ np.diag(np.sqrt(np.clip(ev, 1e-9, None)))
S_rec = np.linalg.inv(Q) @ S_hat

def aligned_error(S_est, S_gt):
    # Best rotation (and reflection) + scale; shape from motion is only defined up to a similarity transform
    A_ = S_est - S_est.mean(axis=1, keepdims=True); B_ = S_gt - S_gt.mean(axis=1, keepdims=True)
    U1, _, V1t = np.linalg.svd(B_ @ A_.T)
    best = None
    for refl in (1, -1):
        R_ = U1 @ np.diag([1, 1, refl]) @ V1t
        al = R_ @ A_
        sc = (al * B_).sum() / (al * al).sum()
        e = np.sqrt((((sc * al) - B_) ** 2).sum(axis=0).mean())
        best = e if best is None else min(best, e)
    return best

print(f"RMS shape error after similarity alignment: {aligned_error(S_rec, S_true):.4f} "
      f"(shape size ~ {np.sqrt((S_true ** 2).sum(axis=0).mean()):.2f})")
print("Note the reflection ambiguity: orthographic structure from motion cannot tell a shape from its mirror image.")

# ============================================================
# PART D: Shape from edges -- visual hull from silhouettes
# ============================================================
res = 56
g = np.linspace(-1, 1, res)
GX, GY, GZ = np.meshgrid(g, g, g, indexing="ij")

def shape(X, Y, Z):
    body = (X / 0.7) ** 2 + (Y / 0.5) ** 2 + (Z / 0.5) ** 2 < 1
    horn = (X ** 2 + Z ** 2 < 0.12 ** 2) & (Y > 0.3) & (Y < 0.9)
    dent = (X - 0.45) ** 2 + Y ** 2 + Z ** 2 < 0.28 ** 2          # a concave dent on the +X side
    return (body | horn) & ~dent

truth = shape(GX, GY, GZ)
gd = np.linspace(-1, 1, 110)
DX, DY, DZ = np.meshgrid(gd, gd, gd, indexing="ij")
dense = shape(DX, DY, DZ)
surface_pts = np.stack([DX[dense], DY[dense], DZ[dense]], axis=1)

f_cam, d_cam, S = 220.0, 3.2, 160
def project(Pts, ang):                              # camera orbits the object about the vertical axis
    c, s_ = np.cos(ang), np.sin(ang)
    Xr = c * Pts[:, 0] + s_ * Pts[:, 2]
    Zc = -s_ * Pts[:, 0] + c * Pts[:, 2] + d_cam
    return f_cam * Xr / Zc + S / 2, f_cam * Pts[:, 1] / Zc + S / 2

def silhouette(ang):
    u, v = project(surface_pts, ang)
    m = np.zeros((S, S), np.uint8)
    ok = (u >= 0) & (u < S) & (v >= 0) & (v < S)
    m[v[ok].astype(int), u[ok].astype(int)] = 1
    return cv2.morphologyEx(cv2.dilate(m, np.ones((3, 3), np.uint8)), cv2.MORPH_CLOSE, np.ones((3, 3), np.uint8))

grid_pts = np.stack([GX.ravel(), GY.ravel(), GZ.ravel()], axis=1)
def carve(angles):
    keep = np.ones(len(grid_pts), bool)
    for a in angles:
        u, v = project(grid_pts, a)
        ui, vi = np.round(u).astype(int), np.round(v).astype(int)
        ok = (ui >= 0) & (ui < S) & (vi >= 0) & (vi < S)
        inside_sil = np.zeros(len(grid_pts), bool)
        inside_sil[ok] = silhouette(a)[vi[ok], ui[ok]] > 0
        keep &= inside_sil                          # a voxel survives only if it is inside EVERY silhouette
    return keep.reshape(truth.shape)

print("\nVisual hull from silhouettes (camera orbit over 180 deg):")
ious, views = [], [3, 4, 8, 16, 36]
for nv in views:
    hull = carve(np.linspace(0, np.pi, nv, endpoint=False))
    iou = (hull & truth).sum() / (hull | truth).sum()
    ious.append(iou)
    print(f"  {nv:2d} views: IoU with true shape {iou:.3f} | hull volume = {hull.sum() / truth.sum():.2f} x true volume")

plt.figure(figsize=(6, 3.5)); plt.plot(views, ious, 'o-'); plt.ylim(0.5, 1.0)
plt.xlabel("number of silhouettes"); plt.ylabel("IoU with true shape"); plt.title("Visual hull saturates below 1.0")
plt.grid(alpha=0.3); plt.show()
sil_show = [silhouette(a) * 255 for a in np.linspace(0, np.pi, 4, endpoint=False)]
fig, axs = plt.subplots(1, 4, figsize=(14, 3.5))
for ax, im, a in zip(axs, sil_show, np.degrees(np.linspace(0, np.pi, 4, endpoint=False))):
    ax.imshow(im, cmap='gray'); ax.set_title(f"Silhouette from {a:.0f} deg"); ax.axis('off')
plt.tight_layout(); plt.show()
print("More views tighten the hull, but IoU plateaus: the dent (a concavity) is never visible in any silhouette.")
print("Silhouettes give the visual hull, an upper bound on the shape; combine with shading, stereo or")
print("photometric stereo to recover concavities. In real use, silhouettes come from segmentation (Module 3).")
```

---

## Assessment Ideas Tied to Module 5

- **Quiz:** Given a reflectance-map contour plot, explain why a single pixel does not determine (p, q); name the minimum number of lights for photometric stereo and why.
- **Mini-assignment:** Photometric-stereo surface inspection for machined/embossed parts (see the quiz/assignment file).
- **Viva question bank:** "Why is shape from shading ill-posed and what does λ trade off?", "How do you tell an albedo defect from a geometric defect with photometric stereo?", "Why can the visual hull never recover a concavity?", "What is the reflection ambiguity in orthographic structure from motion?"
