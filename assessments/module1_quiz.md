# Module 1 Quiz — Digital Image Formation and Low-Level Processing

# PART A — 20 Multiple Choice Questions (1 mark each)

1. In the pinhole camera model, the parameter that relates the 3D world coordinates to 2D image coordinates without lens distortion is called the:
 a) Extrinsic matrix
 b) Intrinsic matrix
 c) Fundamental matrix
 d) Homography matrix

2. Which color space separates luminance (brightness) from chrominance (color) information, making it useful for compression?
 a) RGB
 b) HSV
 c) YCbCr
 d) CMYK

3. Bayer filter mosaicing is primarily used to:
 a) Compress images
 b) Capture color information on a single sensor using color filter arrays
 c) Remove motion blur
 d) Perform edge detection

4. Reducing an 8-bit image to 2 bits per pixel primarily introduces which visual artifact?
 a) Aliasing
 b) Posterization/banding
 c) Chromatic aberration
 d) Vignetting

5. A transformation that preserves angles, length ratios, and parallelism, and allows rotation, translation, and uniform scaling is called:
 a) Affine transformation
 b) Similarity transformation
 c) Projective transformation
 d) Euclidean transformation

6. Which transformation has the highest degrees of freedom among the following for a 2D image?
 a) Euclidean (rigid)
 b) Similarity
 c) Affine
 d) Projective

7. A projective transformation (homography) is essential in which of the following industry applications?
 a) Grayscale conversion
 b) Document scanning / perspective correction apps
 c) Salt-and-pepper noise removal
 d) Histogram equalization

8. In homogeneous coordinates, a 2D affine transformation matrix has how many independent degrees of freedom?
 a) 4
 b) 6
 c) 8
 d) 9

9. The Fourier Transform of an image primarily helps in analyzing:
 a) Color depth
 b) Frequency content of the image
 c) Camera focal length
 d) Sensor noise floor only

10. Which of the following is TRUE about the convolution theorem?
 a) Convolution in spatial domain = addition in frequency domain
 b) Convolution in spatial domain = multiplication in frequency domain
 c) Convolution in frequency domain = subtraction in spatial domain
 d) Convolution has no frequency domain equivalent

11. In a Fourier magnitude spectrum, the low-frequency components (near the center after fftshift) correspond to:
 a) Fine details and edges
 b) Random noise only
 c) Smooth/slowly varying regions of the image
 d) Color information

12. JPEG compression internally relies on which transform (a close cousin of the Fourier Transform)?
 a) Hough Transform
 b) Discrete Cosine Transform (DCT)
 c) Wavelet Packet Transform
 d) Radon Transform

13. Which filter is best suited for removing salt-and-pepper noise while preserving edges?
 a) Mean filter
 b) Gaussian filter
 c) Median filter
 d) Laplacian filter

14. The Laplacian filter is primarily used for:
 a) Smoothing/blurring
 b) Edge/detail enhancement (second derivative based)
 c) Color correction
 d) Noise addition

15. Unsharp masking achieves sharpening by:
 a) Adding a blurred version of the image to itself
 b) Subtracting a blurred version from the original and adding back the difference
 c) Applying median filtering twice
 d) Increasing the bit-depth

16. Gamma correction with gamma > 1 applied to an image will generally:
 a) Brighten the image
 b) Darken the image
 c) Have no effect
 d) Convert the image to grayscale

17. CLAHE (Contrast Limited Adaptive Histogram Equalization) is preferred over global histogram equalization in medical imaging because:
 a) It is computationally simpler
 b) It equalizes contrast locally, avoiding over-amplification of noise in uniform regions
 c) It converts images to binary
 d) It removes color information

18. The image restoration degradation model is typically expressed as:
 a) g(x,y) = f(x,y) × h(x,y) − n(x,y)
 b) g(x,y) = f(x,y) ⊗ h(x,y) + n(x,y)
 c) g(x,y) = f(x,y) + h(x,y) × n(x,y)
 d) g(x,y) = h(x,y) − f(x,y)

19. Wiener filtering is considered superior to simple inverse filtering for restoration because it:
 a) Ignores noise completely
 b) Balances deblurring with noise suppression using statistical assumptions
 c) Works only on binary images
 d) Requires no knowledge of the blur kernel

20. In an industrial visual inspection line, applying Gaussian smoothing before threshold-based defect detection primarily helps to:
 a) Increase image resolution
 b) Reduce false positives caused by sensor noise
 c) Convert the image to a different color space
 d) Perform camera calibration

---

# PART B — 5 Fill in the Blanks (1 mark each)

1. The process of converting a continuous image signal into discrete pixel values is called __________, while converting continuous intensity values into discrete levels is called __________.

2. A __________ transformation preserves parallelism of lines but not angles, whereas a __________ transformation can map parallel lines to converging lines.

3. In frequency-domain filtering, a __________-pass filter removes high-frequency components and results in a blurred/smoothed image.

4. __________ noise is characterized by randomly occurring black and white pixels, and is best removed using a median filter.

5. __________ is the histogram-based technique that limits contrast amplification in local regions to avoid over-enhancing noise, commonly used in medical and satellite imaging.

---

# PART C — 5 True/False (1 mark each)

1. Perspective (projective) transformation preserves the parallelism of lines. **(True/False)**

2. The Fourier Transform of a real image can have complex values, represented by magnitude and phase. **(True/False)**

3. Median filtering is a linear filtering operation. **(True/False)**

4. Histogram equalization is a global operation applied identically across the entire image regardless of local contrast variation. **(True/False)**

5. Gaussian noise is best modeled and removed using a median filter rather than a Wiener or Gaussian filter. **(True/False)**

---

# PART D — Match the Following (5 pairs, 1 mark each)

Match each item in **Column A** with its most appropriate counterpart in **Column B**.

| Column A | Column B |
|---|---|
| 1. Homography | A. Removes salt-and-pepper noise |
| 2. Median Filter | B. Global luminance/chrominance separation used in JPEG |
| 3. CLAHE | C. Perspective correction (e.g., document scanning apps) |
| 4. YCbCr | D. Model-based restoration balancing deblurring and noise |
| 5. Wiener Filter | E. Adaptive contrast enhancement used in medical imaging |

---

# ANSWER KEY (For Instructor Use)

**Part A (MCQ):**
1-b, 2-c, 3-b, 4-b, 5-b, 6-d, 7-b, 8-b, 9-b, 10-b, 11-c, 12-b, 13-c, 14-b, 15-b, 16-b, 17-b, 18-b, 19-b, 20-b

**Part B (Fill in the blanks):**
1. Sampling; Quantization
2. Affine; Projective
3. Low
4. Salt-and-pepper (impulse)
5. CLAHE (Contrast Limited Adaptive Histogram Equalization)

**Part C (True/False):**
1. False (projective transformation does NOT preserve parallelism — that's affine)
2. True
3. False (median filtering is a non-linear operation)
4. True
5. False (median filter is best for salt-and-pepper noise; Gaussian/Wiener filters are better for Gaussian noise)

**Part D (Match the following):**
1-C, 2-A, 3-E, 4-B, 5-D

