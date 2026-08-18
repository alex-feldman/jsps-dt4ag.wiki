> **Legacy, read-only.** This wiki is no longer maintained. Current documentation
> ships with the code, so it matches the version you cloned:
> [`README.md`](https://github.com/alex-feldman/jsps-dt4ag/blob/main/README.md) and [`pipeline/README.md`](https://github.com/alex-feldman/jsps-dt4ag/blob/main/pipeline/README.md).
> Kept for reference and for incoming links.

# JSPS-DT4AG 3D Reconstruction Pipeline Documentation

Welcome to the official documentation for the [Pioneering Agricultural Digital Twin](https://alex-feldman.github.io/jsps-dt4ag/) project's 3D reconstruction pipeline. This project aims to build a practical, reproducible framework that converts 3D plant scans into parameterized representations and short-horizon growth predictions, validating them with real data. 

## Overview

Digital twins in agriculture require accurate, repeatable representations of plant structure and state over time. To address the fragmentation and inconsistencies of existing 3D plant phenotyping pipelines, this project establishes a standardized, reproducible pipeline from capture to prediction. 

The core reconstruction pipeline converts 2D photographs of plants into high-resolution 3D point clouds and models. It achieves this by leveraging **Structure-from-Motion (SfM)** and **Multi-View Stereo (MVS)** for camera pose estimation using COLMAP, followed by advanced reconstruction utilizing **Neural Radiance Fields (NeRF)** and **3D Gaussian Splatting (3DGS)** via Nerfstudio. 

This pipeline represents the first critical subgoal of the framework: standardizing time-series 3D capture and reconstruction. The subsequent downstream tasks in the broader project involve extracting multi-level phenotypic traits (skeleton, organ, crown), parameterizing mesh models using Blender geometry nodes, and training machine-learning models to predict and visualize short-horizon growth.

## Table of Contents

Use the links below to navigate through the documentation. By following these guides, you will be able to set up your environment and reproduce our 3D reconstruction results using the provided sample dataset.

*   **[Installation and Environment Setup](Installation-and-Environment-Setup)** 
    What you need before you start: Linux x86-64, the closed list of supported NVIDIA GPUs, what gets installed, and roughly what it costs in disk and time. The install commands themselves are not here. They live in [`pipeline/QUICKSTART.md`](https://github.com/alex-feldman/jsps-dt4ag/blob/main/pipeline/QUICKSTART.md) in the code repository, and they ship with the code so they always match the version you cloned.

*   **[Data Preparation and Configuration](Data-Preparation-and-Configuration)**
    Instructions for downloading the time-series 3D database sample dataset, which contains raw 2D camera images (in the future we may include undistorted 2D ground truth images based on an ideal pinhole camera model). This section also covers optional image preprocessing workflows (such as masking with Meta SAM3 to reduce background noise) and configuring paths in your scripts.

*   **[Running the 3D Reconstruction Pipeline](Running-the-3D-Reconstruction-Pipeline)**
    What the four stages of the run do and how to judge the result: COLMAP for camera poses, `ns-process-data`, training the 3DGS model with the *splatfacto* method via `ns-train`, and exporting the scene with `ns-export`. The pipeline is driven by a single config file through `pipeline/run_pipeline.py`.

*   **[Performance Evaluation and Validation](Performance-Evaluation-and-Validation)**
    A guide to reproducing our evaluation metrics by comparing 3DGS segmentation against ground truth 2D photos. Includes instructions for rendering "digital photos" from the 3DGS scene using identical camera parameters via the `ns-render` command, binarizing the images, and calculating similarity metrics including Precision, Recall, Average Precision, Mean Average Precision, and Intersection-over-Union (IoU).
