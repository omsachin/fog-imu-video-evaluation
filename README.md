# Multimodal IMU + video freezing-of-gait detection: evaluation pipeline

Code for the poster/paper **"Why window-level accuracy misleads: statistically rigorous evaluation of multimodal IMU+video freezing-of-gait detection"**
(S. Sharma, J. Demšar; SPIE Medical Imaging 2027, paper 14521-39).

The notebook runs the full pipeline on the public turning-in-place dataset of
Ribeiro De Souza et al., *Front. Neurosci.* 16:832463 (2022): 35 Parkinson's patients, shank IMU (128 Hz) and video (~30 fps),
freeze episodes labelled by two movement-disorder specialists.

## What the notebook does

1. Loads and pairs IMU and video files; checks the video–IMU time correspondence.
2. Extracts IMU window statistics (mean, SD, min, max over 2 s windows) and MediaPipe Pose video features (joint angles, trunk lean, velocity, stride).
3. Trains IMU-only, video-only and fused (feature concatenation) Random Forests for concurrent detection and for prediction 1, 2 and 3 s ahead (2 s primary).
4. Evaluates beyond window-level AUC: event-level false alarms per hour with a time-shuffled permutation null, Leave-One-Subject-Out validation, calibration (reliability diagram, ECE, Brier), McNemar's test and bootstrap confidence intervals.
5. SHAP explainability with video-vs-IMU attribution.
6. A compact 1D-CNN baseline on raw IMU (concurrent task).

## How to run

1. Obtain the dataset from the data-availability information in the paper above and place `IMU.rar`, `Videos.rar` and `PDFEinfo.csv` in one Google Drive folder.
2. Open the notebook in Google Colab (a GPU runtime speeds up the CNN and pose extraction).
3. Set `DRIVE_ROOT` in the Config cell to your Drive folder. `SUBSET_SUBJECTS = None` runs all 35 subjects.
4. Run all cells, starting with the install cell. It pins `protobuf==5.28.3` and `mediapipe==0.10.14` (installed with `--no-deps`) and hides pip's harmless dependency-conflict warnings. If a protobuf/MediaPipe import error appears afterwards, choose Runtime > Restart session and run all cells again; the install is skipped on the second pass.
5. MediaPipe pose extraction over all videos takes a while on Colab.

Outputs (tables and figures) are written to `/content/pd_fog_fusion_outputs/`. The saved notebook contains the outputs of the run reported in the paper.
The dataset itself is not included in this repository.

## Citation

If you use this code, please cite the paper above and the dataset paper (Ribeiro De Souza et al., 2022).

## Funding

This work has received funding from the European Union's Horizon Europe research and innovation programme under the Marie Skłodowska-Curie COFUND Postdoctoral Programme grant agreement No. 101081355 – SMASH. The operation (SMASH project) is co-funded by the Republic of Slovenia and the European Union from the European Regional Development Fund.

## Contact

Sachin Sharma – sharma.f@gmail.com
