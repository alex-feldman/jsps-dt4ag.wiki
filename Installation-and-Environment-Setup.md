[Home](Home) | [Data Preparation and Configuration](Data-Preparation-and-Configuration)

# Installation and Environment Setup

This page provides step-by-step instructions to prepare your system and install the necessary dependencies for the JSPS-DT4AG 3D reconstruction pipeline. 

## System Requirements
The current pipeline is designed for a Linux environment and has been explicitly tested on **Ubuntu 24.04.3 LTS**. We highly recommend using a machine with a dedicated NVIDIA GPU to support CUDA operations for 3D Gaussian Splatting (3DGS).

### 1. System-Level Dependencies
Begin by updating your system and installing essential core packages like `wget`, `git`, and `gcc/g++`.

```bash
sudo apt update && sudo apt full-upgrade
sudo apt install -y wget git gcc-10 g++-10
```

### 2. Conda Installation and Configuration
The pipeline relies heavily on a Conda environment to manage complex dependencies. We recommend installing Miniconda and configuring it to use the `libmamba` solver for faster dependency resolution.

```bash
# Download and install Miniconda
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash ~/Miniconda3-latest-Linux-x86_64.sh

# Restart your terminal before proceeding

# Configure Conda
conda config --set solver libmamba
conda config --add channels conda-forge
conda config --set channel_priority strict
```

### 3. Create the Conda Environment
Next, create a dedicated environment (we'll call it `dt4ag-env`, similar to the `ns-l-oci` setup used in development) specifying Python 3.10.19, and install the CUDA 12.1.0 toolkit and Ceres solver.

```bash
conda create --name dt4ag-env -y python=3.10.19
conda activate dt4ag-env
conda install -c "nvidia/label/cuda-12.1.0" cuda-toolkit ceres-solver -y
```

### 4. Build and Install COLMAP (v3.12.0)
COLMAP is required for Structure-from-Motion (SfM) to estimate camera poses. Install the build prerequisites via Conda, and compile COLMAP 3.12.0 from source.

```bash
# Install COLMAP dependencies
conda install -y cmake ninja boost ccache eigen freeimage metis glog gtest glew sqlite cgal-cpp

# Assuming you have cloned colmap 3.12.0 into ~/colmap-3.12.0
cd ~/colmap-3.12.0
mkdir build && cd build
cmake .. -GNinja -DBLA_VENDOR=Intel10_64lp -DCMAKE_CUDA_ARCHITECTURES="75;86" -DCMAKE_BUILD_WITH_INSTALL_RPATH=true -DCMAKE_INSTALL_PREFIX=$CONDA_PREFIX
ninja && ninja install

# Verify the installation
colmap --version  # Should return 3.12.0
```

### 5. Install PyTorch, Nerfstudio, and 3DGS Tools
The core of the reconstruction uses Nerfstudio (v1.1.5) with PyTorch. 

```bash
# Install PyTorch (v2.5.0) for CUDA 12.1
python -m pip install --upgrade pip
pip install torch==2.5.0+cu121 torchvision==0.20.0+cu121 --extra-index-url https://download.pytorch.org/whl/cu121

# Install tiny-cuda-nn bindings
# Assuming you have cloned tiny-cuda-nn into ~/tiny-cuda-nn
cd ~/tiny-cuda-nn/bindings/torch/
pip install --no-build-isolation .

# Install Nerfstudio (v1.1.5)
# Assuming you have cloned nerfstudio into ~/nerfstudio-1.1.5
cd ~/nerfstudio-1.1.5
pip install --upgrade pip setuptools
pip install --no-build-isolation -e .

# Install 3DGS-to-PC tool
# Assuming you have cloned 3DGS-to-PC into ~/3DGS-to-PC
cd ~/3DGS-to-PC/
pip install ./gaussian-pointcloud-rasterization --no-build-isolation
```

### 6. Install Jupyter and Image Processing Utilities
Finally, install Jupyter Notebook to run the pipeline scripts, FFmpeg for media handling, and the Python libraries necessary for image preprocessing (such as OpenCV and Albumentations).

```bash
# Install Jupyter and FFmpeg
conda install ffmpeg jupyter ipykernel -y

# Register the environment kernel with Jupyter
python -m ipykernel install --user --name dt4ag-env --display-name "Python (dt4ag-env)"

# Install image processing libraries needed for the Data Acquisition/Preprocessing phases
pip install opencv-python albumentations
```

Once these installations are complete, your environment is ready. You can launch Jupyter Notebook from your working directory (`jupyter notebook`) to begin processing data.

---
[Home](Home) | [Data Preparation and Configuration](Data-Preparation-and-Configuration)