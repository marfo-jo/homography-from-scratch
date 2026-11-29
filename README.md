# Homographies from Scratch: Picture Replacement and Panorama Mosaic

Estimating planar homographies with my own Direct Linear Transform (DLT) code. I use them to (1) replace a picture inside a photographed frame and (2) stitch five photos into a panorama with two blending methods.

Done as Homework 2 for **EECE7150 Autonomous Field Robotics** at Northeastern University.

![Picture replaced inside a frame using a 4-point homography](images/part1_replacement_4pts.png)

## Problem

A homography *H* maps points on one plane to another under perspective. Given hand-picked point correspondences, the tasks were to:

1. **Picture replacement:** warp a source image into the frame in a photo, using the 4 frame corners.
2. **Over-determined fit:** repeat the fit with 8 point pairs, and compare it with the 4-point solution.
3. **Mosaic:** chain pairwise homographies to warp five photos into a common reference frame, then blend them.

## Approach

- **DLT by hand:** each correspondence gives two linear equations in the 8 unknowns of *H* (with *h₃₃* = 1). One function solves the stacked system with `np.linalg.lstsq`.
  - 4 pairs: an 8×8 system with an exact solution.
  - 8 pairs: a 16×8 system, so `lstsq` minimizes the total squared error.
- **Warping and compositing:** I warp the source image and a white mask with `cv2.warpPerspective`, then use the mask to paste the warped image into the destination.
- **Mosaic:** I compute homographies between neighbouring images (0–1, 1–2, 2–3, 3–4) and chain them to the middle image (image 2) as the reference. The canvas size comes from the warped corners of every image.
- **Blending:** I compare a hard paste with no blending against per-pixel averaging of the overlapping images. In the notebook I also discuss why Burt–Adelson multiband blending handles seams better.

## Results

**4 vs 8 points** (reprojection error over all 8 points):

| Fit | Mean error | Max error |
|---|---|---|
| *H* from 4 points | 3.62 px | 13.67 px |
| *H* from 8 points | 4.18 px | 7.75 px |

The 4-point fit has a lower mean only because it is exact at its own 4 corners (zero error there). The 8-point least-squares fit nearly halves the worst-case error, so I'd trust it more.

**Mosaic:** five photos (downscaled to 1024×576) stitched onto a 1778×1599 canvas. The maximum reprojection error of each pairwise *H* on its clicked points ranged from 0.9 to 6.4 px.

| No blending | Averaged |
|---|---|
| ![Mosaic without blending](images/result_mosaic_noblend.jpg) | ![Mosaic with averaging](images/result_mosaic.jpg) |

Without blending the seams are hard, most visibly on the ceiling. Averaging softens the seams, but it ghosts any detail that isn't perfectly aligned.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook homography_from_scratch.ipynb
```

All input photos and the saved point correspondences (`*.npy`) are included, so the notebook runs as-is from the repository root. The interactive point-clicking cells are disabled (wrapped in string literals) because the clicked points are already saved. Re-enable them only if you want to pick new points. They need an interactive matplotlib backend (`%matplotlib tk`).

## What I learned

- The DLT is simple to write but sensitive to which points you pick. Fewer, exact points can look better on average while being worse in the worst case.
- I used the middle image as the reference so no image is more than two homographies away from it. Errors compound along a chain, and the outer images get the most stretched.
- Blending is a separate problem from alignment. Simple averaging hides seams but blurs misaligned detail, which is why multiband blending exists.
