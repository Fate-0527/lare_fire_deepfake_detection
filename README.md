# Reconstruction Error & Custom Models for DeepFake Image Detection

This repository contains the main research models, frameworks, and evaluation tools for DeepFake image detection, focusing on reconstruction errors (DIRE, LaRE) and custom frequency analysis models (Mymodel).

## 📂 Directory Structure

1. **`Mymodel/` (Core Custom Model)**
   - Our custom deepfake detection model module under active development.
   - **`mymodel/`**: Core model architecture logic (note: the virtual environment folder is git-ignored).
   - **`SupCon/`**: Training code and logs for applying Supervised Contrastive Learning (SupCon).
   - **`idea1_radial_profile/` & `idea1_scatter_plot/`**: Research folders analyzing frequency characteristics (Radial Profile, etc.) and scatter plot visualizations.
   - **`compare/`**: Feature comparison code analyzing frequency bands, GLCM (Gray-Level Co-occurrence Matrix), Local Variance, and Gradient Analysis.
   - **`freq/`**: Analysis and visualization scripts for error patterns across different frequency bands.

2. **`DIRE/` (Diffusion Reconstruction Error)**
   - A detection framework that identifies generated images using the reconstruction error of Diffusion Models.
   - Includes guided-diffusion codebase, DIRE map generation script (`generate_dire.py`), training (`train.py`), and evaluation (`test.py`, `test_dire.py`) scripts.

3. **`LaRE/` (Language-guided Reconstruction Error)**
   - A detection framework combining textual/language guides with image reconstruction errors.
   - Contains scripts to extract LaRE maps (`extract_lare.py`), generate image lists, and train classifiers.

4. **`FIRE/`**
   - A generic deepfake/synthetic image detection framework.
   - Provides training (`train.py`), evaluation (`eval.py`), and runner scripts (`train_df.sh`, `eval_df.sh`, etc.).

5. **`Comparison_imbedding/`**
   - Tools to compare embedding vectors (using models like DINOv3) and visualize them.
   - Scripts: `comparison.py`, `Dinov3_Comparsion.py` for comparison, and `ex_visual.py` for visualization.

6. **`T_Step/`**
   - Experimental search to find and visualize the optimal timestep $T$ for diffusion-based detection methods (such as DIRE).

---

## 📄 Root Scripts

- `mixed_dataset.py`: Utility script to mix real and fake datasets (e.g. 50:50) for detector training.
- `png_to_jpg.py` / `tif_to_png.py`: Preprocessing scripts for image format conversions.
- `사용법.txt`: Reference notes for setting paths and running DIRE, UFD (CLIP-based), and LaRE.

---

## 🛠 Git Management & Cleanup Policy

To keep the repository slim and prevent upload errors with large binary files, the following policies are enforced:

1. **Exclusion of Large Files (`.gitignore`)**:
   - Virtual environment folders (`Mymodel/mymodel/`, `Comparison_imbedding/imbedding/`, etc.) are excluded.
   - Model weight checkpoints (`*.pth`, `*.ckpt`, `*.pt`, `*.onnx`, `*.dat`, `*.bin`, `*.hash`) and logs/cache outputs are excluded.
   - Image datasets and compressed archives (`*.zip`, `*.tar`, `*.gz`, etc.) are excluded.
2. **Subdirectory `.git` Backup**:
   - For cloned open-source projects (`DIRE`, `FIRE`, `LaRE`, etc.), internal `.git` folders have been safely renamed to `.git_backup`. This allows the root repository to track all modifications as normal source files.
