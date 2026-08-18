> **Legacy, read-only.** This wiki is no longer maintained. Current documentation
> ships with the code, so it matches the version you cloned:
> [`pipeline/RUN-FLOW.md`](https://github.com/alex-feldman/jsps-dt4ag/blob/main/pipeline/RUN-FLOW.md), which also carries the 'Judging the result' guidance that used to live on this page.
> Kept for reference and for incoming links.

[Data Preparation and Configuration](Data-Preparation-and-Configuration) | [Performance Evaluation and Validation](Performance-Evaluation-and-Validation)

# Running the 3D Reconstruction Pipeline

With your environment configured and your masked images prepared, you can run
the reconstruction. This workflow uses COLMAP for Structure-from-Motion (SfM) to
recover camera poses, followed by Nerfstudio for 3D Gaussian Splatting (3DGS).

**The supported way to run it is the command-line runner,
`pipeline/run_pipeline.py`, driven by a single INI config file.** It runs all
four stages in order, exits non-zero if any stage fails, and verifies the output
file rather than trusting a success message. The exact commands and every config
key are documented in [`pipeline/QUICKSTART.md`](https://github.com/alex-feldman/jsps-dt4ag/blob/main/pipeline/QUICKSTART.md) and `pipeline/configs/README.md`
in the code repository, which are the authoritative and version-matched source.
This page describes what the run does, not how to type it.

A Jupyter notebook that runs the same stages interactively is still in the
repository, but it is kept for exploration and retiring it is the intended
direction. It has not been run on a clean machine, so treat it as unverified.

## 1. Camera Pose Estimation (COLMAP)

Recovers the camera poses and a sparse point cloud from your images. The runner
creates a per-run COLMAP workspace, so runs never overwrite each other.

## 2. Preparing Data for Nerfstudio (`ns-process-data`)

Formats the reconstruction for Nerfstudio and writes the `transforms.json` that
maps camera poses and parameters for training. The runner passes `--skip-colmap`
because stage 1 has already done that work. Note that `ns-process-data` still
requires both `colmap` and `ffmpeg` to be on `PATH` regardless.

## 3. Training the 3DGS Model (`ns-train`)

Trains the 3D Gaussian Splatting model with the `splatfacto` method.

* **`splatfacto` does not start densifying or culling until step 500.** A run of
  500 iterations or fewer produces the raw COLMAP seed cloud, not a
  reconstruction. It is useful for proving the pipeline executes and useless as
  a result. Real runs use 30,000 iterations.
* Nerfstudio opens a web-based viewer called Viser. Do not leave old Viser tabs
  open in your browser during training: it slows the run down significantly.
* For unattended runs, the config must tell Nerfstudio to quit when training
  completes, otherwise the viewer keeps the process alive forever. The runner
  refuses to start otherwise.

## 4. Exporting the Results (`ns-export`)

Exports the trained scene as a `.ply` Gaussian splat. The runner locates the
generated `config.yml` itself and collects finished exports in one directory.

Converting a splat to a dense point cloud increases the file size massively
(roughly 1000x), so do that only if you actually need a point cloud.

## Judging the result

**Do not judge quality by gaussian count.** On data where the subject fills a
small part of the frame, more gaussians means worse. COLMAP seeds tens of
thousands of points across the background and training correctly deletes them. A
good reconstruction of a small subject may hold only around 1,300 gaussians
while a useless one holds 69,000. Judge with held-out views using `ns-eval`
instead. For reference, on the development dataset a 30,000-step run scored PSNR
46.5 and a 500-step run of the same data scored 10.4.

## Background removal

**You do not normally need to clean the background by hand.** When the input
images are masked, training drives the background gaussians to zero opacity and
the export drops them.

If you do reconstruct unmasked photos and want to clean the result manually, a
web editor such as `superspl.at/editor` will load an exported `.ply`, let you
select and invert the subject, delete the background, and export a `.splat`.

---
[Data Preparation and Configuration](Data-Preparation-and-Configuration) | [Performance Evaluation and Validation](Performance-Evaluation-and-Validation)
