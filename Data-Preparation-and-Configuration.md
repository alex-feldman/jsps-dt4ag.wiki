> **Legacy, read-only.** This wiki is no longer maintained. Current documentation
> ships with the code, so it matches the version you cloned:
> [`pipeline/LAYOUT.md`](https://github.com/alex-feldman/jsps-dt4ag/blob/main/pipeline/LAYOUT.md) for the directory structure, [`pipeline/MASKING.md`](https://github.com/alex-feldman/jsps-dt4ag/blob/main/pipeline/MASKING.md) for masking, and [`pipeline/configs/README.md`](https://github.com/alex-feldman/jsps-dt4ag/blob/main/pipeline/configs/README.md) for every config key.
> Kept for reference and for incoming links.

[Installation and Environment Setup](Installation-and-Environment-Setup) | [Running the 3D Reconstruction Pipeline](Running-the-3D-Reconstruction-Pipeline)

# Data Preparation and Configuration

Before running the 3D reconstruction pipeline, you need to prepare your input images and configure the necessary project directories. This step ensures that the camera pose estimation and 3D Gaussian Splatting (3DGS) models train correctly and produce clean results.

## 1. The Sample Dataset

To reproduce our results, download the provided time-series 3D database sample dataset [here](https://drive.google.com/file/d/1HS4yfKuP5EUzRahsgVWOVAMafvbXNw5F/view?usp=sharing). This dataset contains repeated captures of the same plant individual over time (for now only the first day is provided), which is necessary for training and validating short-horizon prediction models. 

Importantly, the dataset contains raw 2D images, straight from the cameras.

**There are two published datasets and they serve different purposes. Take the right one.** The link above is the RAW capture series, for people who want the full workflow including masking. If instead you are verifying a fresh install, use the [alpha sample dataset](https://drive.google.com/file/d/1Co9RLorlKGWBHSfN6WihAmzLryW_W2Ji/view?usp=sharing) (2.2 GB, 120 already-masked images): it is the exact data behind this project's reference numbers, so a correct install reproduces roughly 1,300 to 1,360 gaussians at PSNR around 46.5. The raw set has no reference value attached, so a run on it tells you the pipeline works but not whether your install matches ours. (In the future we may include undistorted images. Using undistorted images ensures that the data conforms to an ideal pinhole camera model, which is critical for accurate performance evaluation and digital photo rendering later in the pipeline.)

## 2. Image Preprocessing and Masking

**The reconstruction pipeline begins at masked images, and it does not create masks.** This is a property of the pipeline as it exists today, not a recommendation: its four stages are COLMAP, `ns-process-data`, `ns-train` and `ns-export`, and none of them invokes a masking step. Point it at raw photographs and it will reconstruct the background along with the subject.

So masking is a **manual pre-step** you carry out before the pipeline runs, in two parts:

1. **Generate binary masks**, classifying each pixel as "plant" (foreground) or "background".
2. **Apply them to the RGB images as an alpha channel.** `pipeline/scripts/rgb-mask/rgb-mask-batch.py` in the code repository does this; read its README first.

**Meta SAM3 Masking:** the current masking approach is based on Meta SAM3 via the [samask](https://github.com/alex-feldman/samask) project repository. If repeating the masking process, consider using a seed value to prevent randomization noise and ensure near-identical masks.

Two caveats worth knowing before you plan around this:

* `samask` lives in a separate repository, and at the time of writing **a fresh clone of it cannot be run**: the `sam2`/`sam3` packages it imports are not tracked. Closing that gap, and then folding masking into the pipeline so it covers photographs to splat end to end, is tracked work rather than finished work.
* Once your images are masked, point the pipeline's `[dataset] images_subpath` key at them. You do not need to remove the background by hand afterwards: training drives the masked-out gaussians to zero opacity and the export drops them.

## 3. Directory Structure and Configuration

**Nothing is hardcoded any more.** Every path and parameter the pipeline uses comes from a single INI configuration file, read by both the command-line runner and the notebook so the two cannot drift. The de-hardcoding work this page previously described as underway is done.

1.  **Working Directories:** you set one root, `[paths] data_root`, and the pipeline derives everything under it: the datasets, COLMAP workspaces, training outputs and exports directories. Each of those four names is itself a configurable key, so an existing data layout does not have to be reorganised to match ours.
2.  **Run identity:** each run gets an automatically derived id combining a prefix, the date, a per-day counter and the COLMAP version, and every path is derived from it, so runs cannot overwrite each other. A CSV run log records one row per run for provenance. You no longer need to locate the Nerfstudio `config.yml` by hand in order to export: the runner finds the checkpoint itself, and refuses to export from a crashed or stale training run rather than silently exporting the wrong weights.
3.  **Configuration Files:** keep your configs under version control. Versioning them is what makes camera pose QA and reproducibility across different species possible. Real configs carry real dataset paths, so the repository commits only a neutral `example.ini`.

The exact keys, including the handful a first run must set, are documented in [`pipeline/QUICKSTART.md`](https://github.com/alex-feldman/jsps-dt4ag/blob/main/pipeline/QUICKSTART.md) and `pipeline/configs/README.md` in the code repository. They ship with the code, so they always match the version you cloned.

Once your data is downloaded, masked, and your configuration file is written, you are ready to begin the reconstruction process.

---
[Installation and Environment Setup](Installation-and-Environment-Setup) | [Running the 3D Reconstruction Pipeline](Running-the-3D-Reconstruction-Pipeline)