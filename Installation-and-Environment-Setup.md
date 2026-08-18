> **Legacy, read-only.** This wiki is no longer maintained. Current documentation
> ships with the code, so it matches the version you cloned:
> [`pipeline/QUICKSTART.md`](https://github.com/alex-feldman/jsps-dt4ag/blob/main/pipeline/QUICKSTART.md).
> Kept for reference and for incoming links.

[Home](Home) | [Data Preparation and Configuration](Data-Preparation-and-Configuration)

# Installation and Environment Setup

**This page does not contain the install steps, and that is deliberate.** The
installation procedure lives in [`pipeline/QUICKSTART.md`](https://github.com/alex-feldman/jsps-dt4ag/blob/main/pipeline/QUICKSTART.md) inside the code
repository. That file is the authoritative source: it ships with the code, so it
always matches the version you cloned, and a copy of it here would drift within
weeks.

This page exists so you can decide, before downloading anything, whether you can
run this pipeline and whether you want to. Everything below was verified on
2026-08-11 by an install and a full run on a clean machine.

## Can you run it?

**Linux x86-64 with an NVIDIA GPU.** Developed and tested on Ubuntu 24.04.
**macOS and Windows are not supported.** Support for them is planned work, not
something you can make happen today.

**The list of supported GPUs is closed.** The pipeline compiles no CUDA code,
which is what lets it install in minutes instead of needing a CUDA toolkit. The
price is that the GPU support is whatever the prebuilt `gsplat` wheel already
contains, and it cannot be extended at install time.

| GPU family | Compute | Works |
|---|---|---|
| Pascal (GTX 10 series, P100) and older | 6.x and below | **No** |
| Volta (V100, Titan V) | 7.0 | Yes |
| Turing (RTX 20 series, GTX 16 series, T4) | 7.5 | Yes, the development GPU |
| Ampere (A100, RTX 30 series, A10, A40) | 8.0, 8.6 | Yes |
| Ada Lovelace (RTX 40 series, L4, L40) | 8.9 | Yes |
| Hopper (H100, H200) | 9.0 | Yes |
| Blackwell (RTX 50 series, B200) | 10.0, 12.0 | **No** |

The wheel embeds compiled code for `sm_70`, `sm_75`, `sm_80`, `sm_86` and
`sm_90` and carries no PTX, so there is no just-in-time fallback for any other
architecture, and no configuration setting works around it. The pipeline checks
your GPU at startup and refuses to begin on an unsupported one, rather than
failing ten minutes later in the middle of training.

**Blackwell is a known gap with a committed fix, not an accepted limit.** It is
a hard gate on the 1.0 release, and out of scope only for the current alpha,
whose purpose is to prove the install works at all on one platform.

## What gets installed

The commands for all of this are in [`pipeline/QUICKSTART.md`](https://github.com/alex-feldman/jsps-dt4ag/blob/main/pipeline/QUICKSTART.md).

* **A C/C++ compiler** (`build-essential`). Required. Two of nerfstudio's
  dependencies have no Linux wheels and are built from source during the
  install, and the first training step compiles a small C file through triton.
  Install it *before* the Python sync, not after.
* **`uv`**, a single static binary, which installs the Python side from a
  committed lockfile. It downloads its own CPython 3.10, so a machine with no
  Python at all is fine.
* **COLMAP 3.12.0**, the CUDA build, plus **ffmpeg**. Not installable by pip or
  uv. They are fetched as prebuilt conda-forge packages into a standalone prefix
  and put on `PATH`. Both binaries are required: the data-preparation stage
  checks for each of them unconditionally, even though the pipeline runs COLMAP
  itself as a separate step.
* **A few system runtime libraries** for X11 and OpenGL, which a desktop Ubuntu
  already has and a server image or container does not.

**No CUDA toolkit and no `nvcc`**, at install time or at run time. Torch ships
its own CUDA runtime and `gsplat` arrives prebuilt.

**No conda environment.** Earlier versions of this page told you to install
Miniconda and build COLMAP from source into a conda prefix. That is obsolete.
Fetching the prebuilt COLMAP uses `micromamba`, a single binary, which is not a
conda installation: it leaves no base environment and nothing on your `PATH`.
The original conda environment survives only as an unsupported fallback, and it
is not reproducible from a fresh clone.

## What it costs

The Python environment is 249 packages and about 7.4 GB; the COLMAP and ffmpeg
prefix is about 4 GB more. A first install is dominated by the download, so
budget generously for it.

Measured run times, 120 images at 5184x3456 on an RTX 2060: COLMAP 5m49s, data
preparation 2m55s, training at 30,000 iterations 10m21s, export 10s.

## Where the pipeline starts

**It starts at MASKED images, and it does not create masks.** Its four stages
are COLMAP, data preparation, training and export. Mask generation is the
separate [samask](https://github.com/alex-feldman/samask) repository, which at
the time of writing cannot be run from a fresh clone, and applying existing
masks is a manual step with a script in the repository.

## Next

**The pipeline was merged into `main` on 2026-08-13**, so a default clone now
contains everything:

```bash
git clone https://github.com/alex-feldman/jsps-dt4ag.git
cd jsps-dt4ag
scripts/install.sh
```

`scripts/install.sh` is the supported install route. It handles the system
packages, `uv`, the COLMAP prefix and the locked Python environment, then
verifies the result. If you followed instructions written before that date and
cloned `-b pipeline-alpha`, that branch still exists and still works; the flag
is simply no longer needed.

Then follow [`pipeline/QUICKSTART.md`](https://github.com/alex-feldman/jsps-dt4ag/blob/main/pipeline/QUICKSTART.md). After that see
[Data Preparation and Configuration](Data-Preparation-and-Configuration) for the
sample dataset and masking, and
[Running the 3D Reconstruction Pipeline](Running-the-3D-Reconstruction-Pipeline)
for what the run does.

---
[Home](Home) | [Data Preparation and Configuration](Data-Preparation-and-Configuration)
