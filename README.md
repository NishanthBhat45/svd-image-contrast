# Contrast Adjustment and SVD Image Reconstruction

A linear algebra mini project (UE25MA242A, PES University) that asks: **does changing an image’s contrast affect how well SVD can compress it?**

It combines two book projects: image matrices and contrast (2), and SVD and image compression (14).

## What it does

1. Loads an image of your choice as a grayscale matrix `A` with values in [0, 1].
2. Adjusts the contrast: `B = clip(1.25 · A, 0, 1)`.
3. Computes the SVD of both `A` and `B`.
4. Rebuilds both at ranks k = 20, 50 and 100.
5. Compares them using error maps, Frobenius error, relative error, MSE and storage cost.

## Concepts used

Matrix representation, scalar multiplication, SVD, rank, orthonormal bases, the eigenvalues of `AᵀA`, and best low-rank approximation.

## Expected behaviour

Without clipping, `B` would be exactly `1.25 · A`: its singular values and absolute errors would scale by 1.25, and its relative errors would match those of `A`. Clipping bright pixels breaks this, so the results differ by an amount that depends on the image.

## Getting started

```bash
pip install -r requirements.txt
jupyter notebook contrast_svd.ipynb
```

Run the cells in order. A file dialog opens so you can pick an image (PNG, JPG, BMP, TIFF or WebP). If it doesn’t appear, set `image_path` in the notebook. In Google Colab, upload the image in the Files panel and enter its name in `image_path`.

No dataset is included. Images larger than 640 px on the longer side are shrunk before processing.
