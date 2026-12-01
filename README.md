# Tracking-Soccer-Models

## Project Overview

This repository contains the model development process and trained ONNX model files for soccer player, ball, and pitch tracking. The workflow is implemented in `tracking-pemainbola.ipynb` and exports three ONNX models for use in the main project, [Tracking-Soccer](https://github.com/Mahdanaa/Tracking-Soccer).

The repository is focused on training and exporting models only. It does not contain the inference application or deployment pipeline.

## Models Overview

| Model file | Task | Base model | Classes / keypoints |
|---|---|---|---|
| `football-player-detection.onnx` | Object detection | YOLOv8s | `ball`, `goalkeeper`, `player`, `referee` |
| `football-pitch-detection.onnx` | Pose / keypoint detection | YOLOv8s-pose | `pitch` with 32 keypoints (`kpt_shape: [32, 3]`) |
| `football-ball-detection.onnx` | Object detection | YOLOv8s | `ball` |

## Dataset

Datasets were downloaded from Roboflow Universe (`workspace: roboflow-jvuqo`) in YOLOv8 format.

| Model | Roboflow project | Version | Classes | License |
|---|---|---|---|---|
| Player detection | `football-players-detection-3zvbc` | 10 | `ball`, `goalkeeper`, `player`, `referee` (`nc: 4`) | CC BY 4.0 |
| Pitch detection | `football-field-detection-f07vi` | 12 | `pitch` (`nc: 1`) | CC BY 4.0 |
| Ball detection | `football-ball-detection-rejhg` | 2 | `ball` (from ONNX metadata) | Not stated in notebook output |

## Training Process

Training was performed in Kaggle using Ultralytics 8.4.219 (PyTorch 2.11.0, CUDA). The notebook installs `ultralytics`, `roboflow`, `onnx`, `onnxruntime`, and `onnxslim`, authenticates Roboflow with a Kaggle secret, downloads each dataset, trains, validates, and exports to ONNX.

Configurations explicitly used in the notebook:

| Model | Command settings |
|---|---|
| Player detection | `task=detect`, `model=yolov8s.pt`, `batch=16`, `epochs=50`, `imgsz=640`, `name=player_v8s`, `plots=True` |
| Pitch detection | `task=pose`, `model=yolov8s-pose.pt`, `batch=16`, `epochs=100`, `imgsz=640`, `mosaic=0.0`, `name=pitch_v8s_pose`, `plots=True` |
| Ball detection | `task=detect`, `model=yolov8s.pt`, `batch=16`, `epochs=50`, `imgsz=640`, `name=ball_v8s`, `plots=True` |

Each model was validated with `yolo ... mode=val` and exported with `yolo ... format=onnx imgsz=640`. Exported files were copied to the repository filenames shown above.

## Model Evaluation

Validation and test metrics recorded in the notebook (Ultralytics validation output):

### Player detection

| Split | Images | Instances | Precision | Recall | mAP@0.5 | mAP@0.5:0.95 |
|---|---:|---:|---:|---:|---:|---:|
| Validation | 43 | 1025 | 0.887 | 0.750 | 0.780 | 0.515 |
| Test | 19 | 454 | 0.809 | 0.778 | 0.768 | 0.520 |

### Pitch detection

| Metric group | Images | Instances | Precision | Recall | mAP@0.5 | mAP@0.5:0.95 |
|---|---:|---:|---:|---:|---:|---:|
| Box | 30 | 30 | 1.000 | 1.000 | 1.000 | 0.970 |
| Pose | 30 | 30 | 0.967 | 0.967 | 0.935 | 0.455 |

### Ball detection

| Split | Images | Instances | Precision | Recall | mAP@0.5 | mAP@0.5:0.95 |
|---|---:|---:|---:|---:|---:|---:|
| Validation | 121 | 121 | 0.864 | 0.682 | 0.722 | 0.348 |

## ONNX Models

All models use ONNX opset 18, IR version 8, producer `pytorch` 2.11.0, and Ultralytics 8.4.219. Input and output tensors are float32 with batch size 1.

| Property | Player | Pitch | Ball |
|---|---|---|---|
| Input | `images`: `[1, 3, 640, 640]` | `images`: `[1, 3, 640, 640]` | `images`: `[1, 3, 640, 640]` |
| Output | `output0`: `[1, 8, 8400]` | `output0`: `[1, 101, 8400]` | `output0`: `[1, 5, 8400]` |
| Stride | 32 | 32 | 32 |
| Exported (UTC) | 2026-11-25 23:41:29 | 2026-11-25 23:49:17 | 2026-11-26 00:11:45 |

The pitch model additionally stores `kpt_shape: [32, 3]` and 32 keypoint names in its ONNX metadata. ONNX metadata also records the Ultralytics license as `AGPL-3.0 License (https://ultralytics.com/license)`.

## Repository Structure

```text
Tracking-Soccer-Models/
├── README.md
├── tracking-pemainbola.ipynb
├── football-player-detection.onnx
├── football-pitch-detection.onnx
└── football-ball-detection.onnx
```

## Related Project

These models and the training notebook support [Tracking-Soccer](https://github.com/Mahdanaa/Tracking-Soccer). This repository provides the model development artifacts and ONNX files intended for use by that main project.

## Credits & License

- Models are trained with [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics). ONNX metadata lists the Ultralytics license as AGPL-3.0.
- Player and pitch datasets are from Roboflow Universe and are licensed CC BY 4.0 according to their `data.yaml` files.
- The ball dataset license is not stated in the notebook output.
- No separate repository license file is included in this repository.
PY