> **Legacy, read-only, and describing INTENDED workflow.** This wiki is no longer
> maintained. This page sets out a proposed evaluation methodology; it has not yet
> been executed on this project's data, and its present tense should not be read as
> a record of established practice. The methodology itself is kept, verbatim and
> with execution notes, in the project's planning records.
> Current documentation ships with the code: see
> [`pipeline/README.md`](https://github.com/alex-feldman/jsps-dt4ag/blob/main/pipeline/README.md).

[Running the 3D Reconstruction Pipeline](Running-the-3D-Reconstruction-Pipeline) | [Home](Home)

# Performance Evaluation and Validation

The final step in the pipeline is to quantitatively evaluate the accuracy of your 3D reconstruction. This methodology evaluates performance by comparing 2D binarized segmentations of the original ground truth (GT) photos against synthetic "digital photos" rendered from the 3D Gaussian Splatting (3DGS) scene.

## 1. Obtaining Photos for Comparison

To perform a direct comparison, you need your ground truth images and matching synthetic images generated from your 3D model.

*   **Ground Truth (GT):** Use the undistorted 2D original images from your dataset. Using undistorted images ensures conformity to an ideal pinhole camera model.
*   **3DGS Digital Photos:** Use the Nerfstudio `ns-render` command to render a "digital photo" of the 3DGS scene. You must configure `ns-render` to use identical camera parameters, positions, and angles as the corresponding GT image.
    *   *Important Note:* Ideally, the images used for this evaluation should be excluded from the 3DGS training phase. Alternatively, you can capture a secondary verification dataset (e.g., offset the camera by 10 degrees and capture another rotation) specifically for evaluation.

*(Note: If you are comparing against standard Multi-View Stereo (MVS) point clouds, you can generate MVS digital photos using EasyIDP’s ROI Reversing module or Metashape's built-in functions).*

## 2. Binarization (Segmentation)

For each pair of images (GT and 3DGS), you must generate a binary image where each pixel is strictly classified as either "plant" (foreground) or "background".

*   **Primary Method:** Use our current masking pipeline based on Meta SAM3 (available in the `samask` project repository). If you are running the masking process multiple times on the same image, be sure to use a seed value to prevent randomization noise and ensure near-identical masks.

## 3. Evaluation of Binary Image Similarity

Once you have your binarized masks for both the ground truth and the 3DGS rendered photos, calculate the similarity between each pair to extract your final performance metrics. 

Our standard evaluation methodology utilizes the following metrics:
*   **Precision**
*   **Recall**
*   **Average Precision**
*   **Mean Average Precision**
*   **Intersection-over-Union (IoU)**

By calculating these metrics, you can mathematically validate the fidelity of the 3D reconstruction before moving the data downstream into the phenotypic trait extraction and parameterization phases of the digital twin framework.

---
[Running the 3D Reconstruction Pipeline](Running-the-3D-Reconstruction-Pipeline) | [Home](Home)