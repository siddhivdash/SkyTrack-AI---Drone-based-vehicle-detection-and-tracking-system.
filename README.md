# SkyTrack AI

### Drone-based vehicle detection, tracking and traffic analytics

SkyTrack AI turns raw drone video into traffic intelligence. It detects vehicles with **YOLOv8**, tracks them across frames with **ByteTrack**, filters detections to the road with a **segmentation model**, and computes **speed, flow, congestion and speed heatmaps**.

![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-111F68?style=flat-square)
![ByteTrack](https://img.shields.io/badge/ByteTrack-tracking-2E7D32?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

> Team project at SRMIST, Kattankulathur, built with Kushagra Chauhan, Utsav Majumdar and K. Sornalakshmi.

![Vehicle detections on validation images](assets/val_batch0_pred.jpg)

## Results

### Vehicle detector

YOLOv8n trained on aerial footage (single class: `vehicle`), about 120 epochs, evaluated on the validation split.

| Metric | Value |
|---|---|
| Precision | ~96% |
| Recall | ~92% |
| **mAP@0.5** | **96.1%** |
| mAP@0.5:0.95 | 51.1% |

mAP@0.5:0.95 is much lower than mAP@0.5 because the stricter IoU thresholds are hard on tiny, tightly packed vehicles seen from the air.

![Training curves: mAP50 and mAP50-95 over epochs](assets/map_curves.png)

### Traffic analytics on a sample clip

Output of the full pipeline on one dark, rainy drone clip:

| Metric | Value |
|---|---|
| Unique vehicles tracked | 29 |
| Total detections | 4,448 |
| Vehicles that crossed the counting line | 6 |
| Estimated traffic flow | 670.6 vehicles/hour |
| Average speed | 36.3 km/h |
| Density / congestion | High / High |
| Weather | Dark / rainy |

The speed heatmap shows where vehicles slowed down. Low-speed zones mark congestion, high-speed zones mark free flow.

![Speed heatmap](assets/speed_heatmap.png)

> Speed uses an approximate pixels-per-meter scale, so absolute speeds are estimates. See [Limitations](#limitations).

## Pipeline

```mermaid
flowchart TD
    A[Drone video] --> B[Vehicle detection<br/>YOLOv8]
    B --> C[Multi-object tracking<br/>ByteTrack]
    C --> D[Road filter<br/>segmentation model]
    D --> E[Speed estimation]
    E --> F[Line-crossing flow count]
    F --> G[Weather detection]
    G --> H[Trajectory and congestion analysis]
    H --> I[Speed heatmap and traffic report]
```

## Datasets

| Task | Dataset |
|---|---|
| Vehicle detection | [VisDrone-VID](https://github.com/VisDrone/VisDrone-Dataset), [UAVDT](https://zenodo.org/records/14575517) (merged with `merge_datasets.py`) |
| Road segmentation | [DLR SkyScapes](https://www.dlr.de/en/eoc/desktopdefault.aspx/tabid-9626/16654_read-48703/) (masks converted with `convert_skyscapes_masks.py`) |

Datasets are not included in this repository.

## Repository structure

```
skytrack-ai/
├── phase4/                       # end-to-end pipeline
│   └── scripts/run_drone_system.py
├── runs/
│   ├── drone_training/yolov8n_Trained2/   # YOLOv8n training run
│   └── detect/val/                        # validation predictions
├── assets/                       # figures used in this README
├── merge_datasets.py             # merge VisDrone and UAVDT annotations
├── check_dataset.py, check_coco.py        # dataset sanity checks
├── convert_skyscapes_masks.py    # build road masks from SkyScapes
├── train_road_segmentation.py    # train the road-segmentation model
├── evaluate_pipeline.py          # evaluate the pipeline
└── road_segmentation_model.pth   # trained road-segmentation weights
```

## Getting started

```bash
git clone https://github.com/siddhivdash/skytrack-ai.git
cd skytrack-ai
conda create -n skytrack python=3.10 -y
conda activate skytrack
pip install -r requirements.txt
```

Run the full pipeline on a drone video:

```bash
python phase4/scripts/run_drone_system.py
```

Outputs: annotated video, trajectory plots, speed heatmap and a JSON/CSV traffic report.

## Limitations

- **Single class.** The detector is trained for vehicles only. Other classes are future work.
- **Speed is approximate.** It relies on a fixed pixels-per-meter scale, not camera calibration.
- **Hard conditions.** Low light and bad weather reduce detection quality, as in the dark, rainy sample clip.
- **One sample clip.** The analytics table above comes from a single clip and is a demonstration, not a benchmark.

## Roadmap

- [ ] Camera calibration or homography for accurate real-world speeds
- [ ] Tracking metrics (IDF1, MOTA) on UAVDT MOT
- [ ] More object classes (pedestrians, buses, trucks)
- [ ] Model quantization and an on-device benchmark for edge deployment
- [ ] FastAPI service with a live dashboard
