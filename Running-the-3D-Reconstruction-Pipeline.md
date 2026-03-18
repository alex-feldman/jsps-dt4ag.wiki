[Data Preparation and Configuration](Data-Preparation-and-Configuration) | [Performance Evaluation and Validation](Performance-Evaluation-and-Validation)

# Running the 3D Reconstruction Pipeline

With your environment configured and data prepared, you can now execute the core 3D reconstruction pipeline. This workflow uses COLMAP for Structure-from-Motion (SfM) to recover camera poses, followed by Nerfstudio for 3D Gaussian Splatting (3DGS). 

Use the **provided jupyter notebook** to carry out the following steps:

## 1. Camera Pose Estimation (COLMAP)
The first step is to recover the camera poses and generate a sparse point cloud from your 2D images. 
*   Using the Command Line Interface (CLI), execute the **COLMAP automatic reconstruction** command. 
*   Ensure your scripts point to the correct input image directories and output folders for the COLMAP workspace.

## 2. Preparing Data for Nerfstudio (`ns-process-data`)
Once the camera poses are estimated, the data must be formatted for Nerfstudio.
*   Run the `ns-process-data` command.
*   If you ran COLMAP as a standalone step, you can use the `--skip-colmap` flag. 
*   This step will generate a `transforms.json` file, which maps the camera poses and parameters for the training phase.

## 3. Training the 3DGS Model (`ns-train`)
Next, you will train the 3D Gaussian Splatting model.
*   Execute the `ns-train splatfacto` command. 
*   **Important Note:** Nerfstudio opens a web-based viewer called Viser; ensure that you do not leave old Viser tabs open in your browser during training, as this will cause the training process to run significantly slower.

## 4. Exporting the Results (`ns-export`)
After training completes, you need to export the generated scene into a usable 3D format.
*   First, you must locate the specific `config.yml` path that was generated for your training session. 
*   Using this config path, run the `ns-export gaussian-splat` command to export the model as a `.ply` file.
*   You can then use the pipeline's tools to export the 3DGS data into a standard point cloud. **Be aware that exporting 3DGS to a point cloud increases the file size massively (approximately 1000X)**.

## 5. Post-Processing and Cleanup (Optional)
If you need to manually clean up background noise from your exported splat:
*   You can use web tools such as `superspl.at/editor`.
*   Load your exported `splat.ply` file into the editor, use the selection tools to select and invert the plant, delete the background, and export the cleaned result as a `.splat` file.

Once you have successfully exported your point clouds or splat models, you can move on to evaluating the mathematical accuracy of your reconstruction.

---
[Data Preparation and Configuration](Data-Preparation-and-Configuration) | [Performance Evaluation and Validation](Performance-Evaluation-and-Validation)