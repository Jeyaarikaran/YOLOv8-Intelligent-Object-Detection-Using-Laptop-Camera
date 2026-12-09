# VISION AI V1.0 — Intelligent Object Detection Using YOLOv8 and Laptop Camera

[![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Anaconda](https://img.shields.io/badge/Environment-Anaconda-44A833?logo=anaconda&logoColor=white)](https://www.anaconda.com/)
[![Jupyter Notebook](https://img.shields.io/badge/Platform-Jupyter%20Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![OpenCV](https://img.shields.io/badge/Vision-OpenCV-5C3EE8?logo=opencv&logoColor=white)](https://docs.opencv.org/)
[![Ultralytics YOLOv8](https://img.shields.io/badge/Model-YOLOv8n-00FFFF?logo=yolo&logoColor=black)](https://docs.ultralytics.com/models/yolov8/)
[![PyTorch](https://img.shields.io/badge/Framework-PyTorch-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Status](https://img.shields.io/badge/Status-IMPLEMENTED__NOT__EXECUTED-yellow)](docs/VALIDATION_REPORT.md)

---

## 1. Project Overview

**VISION AI V1.0** is an end-to-end, locally executed computer vision and digital image processing experiment built specifically for **Anaconda and Jupyter Notebook**. It integrates live laptop webcam image acquisition (with a visible five-second countdown), image preprocessing validation, pretrained **Ultralytics YOLOv8 (`yolov8n.pt`)** multi-object detection, side-by-side comparison rendering, Pandas analytics, performance telemetry, and automated academic submission validation across three distinct indoor scenes.

---

## 2. Aim

To acquire real-world images from an integrated laptop camera using OpenCV after a structured five-second countdown, detect multiple objects using the pretrained YOLOv8 deep learning model, render annotated bounding boxes with class labels and confidence scores, and evaluate quantitative detection outputs and latency metrics across three independent scenes inside Jupyter Notebook.

---

## 3. Problem Statement

Standalone object detection snippets often overlook critical engineering requirements in real academic experiments: camera hardware initialization and safe handle release, BGR-to-RGB color space separation, unmodified original archival, cold-start vs. warm-start latency profiling, zero-detection handling, and honest performance reporting without ground-truth inflation. **VISION AI V1.0** provides a structured, modular, notebook-centric solution engineered for reliable practical examination demonstrations.

---

## 4. Objectives

1. Probe and validate local camera connectivity across bounded indices (`0`, `1`, `2`) and Windows OpenCV backends (`CAP_DSHOW`, `CAP_MSMF`, `CAP_ANY`).
2. Implement a live notebook countdown (`5 -> 4 -> 3 -> 2 -> 1 -> CAPTURE`) that preserves an unmodified copy of the raw webcam frame.
3. Initialize and reuse the official pretrained `yolov8n.pt` model locally on CPU or CUDA GPU.
4. Capture and analyze three genuinely distinct environments (Study Desk, Indoor Room, Mixed Objects) with independent single-scene recapture capability.
5. Generate high-resolution before-and-after comparisons, CSV reports, six analytic charts, and a three-scene result dashboard.
6. Validate all outputs automatically and assemble a clean submission directory excluding virtual environments, temporary caches, and model weights.

---

## 5. Key Features

* **Bounded Camera Diagnostics:** Probes available indices and reports actual resolution and driver FPS transparently (marking `0.0` FPS as `Unavailable` rather than inventing values).
* **Five-Second Live Notebook Preview:** Throttled `IPython.display` live preview updates (`~10 Hz`) with guaranteed `cap.release()` in a `finally` block.
* **Single-Load YOLOv8n Engine:** Loads `models/yolov8n.pt` once and reuses it across all scenes, with CUDA timer synchronization and logged CPU fallback on GPU errors.
* **Zero-Fabrication Discipline:** Every saved original image, annotated frame, comparison chart, and CSV row originates strictly from real notebook execution; zero-detection scenes are handled gracefully without crashes.
* **Optional Interactive Control Panel & Image Uploader:** Built-in `ipywidgets` 3-scene control panel plus a `FileUpload` detector supporting both `yolov8n.pt` (80 MS COCO classes) and `yolov8n-oiv7.pt` (600 Open Images V7 classes) for arbitrary uploaded images.
* **Automated Submission Validation & Packaging:** Verifies image decodability, dimension equality, CSV schemas, confidence ranges `[0, 1]`, and bounding-box limits before copying deliverables into `submission/`.

---

## 6. Digital Image Processing Techniques

* **Color Space Management:** Captures raw `uint8` **BGR** tensors via OpenCV, passes BGR directly to Ultralytics without double normalization, and converts to **RGB** exclusively for Matplotlib plotting.
* **Resolution & Aspect Ratio Preservation:** Requests HD `1280x720` from camera hardware, documents actual negotiated dimensions, and preserves native camera aspect ratios in archived originals and rendered outputs.
* **Non-Destructive Preview Overlay:** Draws countdown banners onto temporary `.copy()` frames so the saved original frame remains completely clean.
* **Optional Custom Rendering:** Supports adaptive font sizing, deterministic per-class colors, boundary-clamped label boxes, and scene HUD overlays over the exact YOLOv8 detection coordinates.

---

## 7. YOLOv8 Architecture Overview

**YOLOv8 (Nano — `yolov8n.pt`)** is a single-stage, anchor-free object detector pretrained on the **MS COCO 80-class dataset**:
* **Backbone:** CSP-inspired feature extractor using **C2f** blocks for multi-scale gradient flow.
* **Neck:** **PAN-FPN** combining top-down semantic features with bottom-up spatial localization cues.
* **Head:** Decoupled anchor-free detection branches predicting class scores and bounding boxes directly.
* **Post-Processing:** Confidence thresholding (`CONFIDENCE_THRESHOLD = 0.35`) followed by **Non-Maximum Suppression (NMS)** (`IOU_THRESHOLD = 0.45`).

---

## 8. System Workflow

1. **Environment Audit & Setup** -> Verify packages and compute device (`CPU` or `CUDA`).
2. **Directory Initialization** -> Create `models/`, `captures/`, `outputs/`, `comparisons/`, `reports/`, `screenshots/`, `docs/`, and `submission/`.
3. **Camera Diagnostics** -> Probe indices `0–2` and record hardware capabilities.
4. **Model Initialization** -> Load `yolov8n.pt` once into `models/`.
5. **Scene Acquisition (x3)** -> Display scene prompt -> 5s live countdown -> save `captures/scene_XX_original.jpg`.
6. **Object Detection & Rendering** -> Run `detect_objects()` -> save `outputs/scene_XX_detected.jpg` and `comparisons/scene_XX_comparison.png`.
7. **Analytics & Dashboard** -> Export CSV reports, 6 charts, and `reports/final_result_dashboard.png`.
8. **Validation & Packaging** -> Run automated checks, capture live UI screenshot, and assemble `submission/`.

---

## 9. System Architecture Diagram

```mermaid
flowchart TD
    A[Laptop Webcam Hardware] -->|OpenCV VideoCapture| B[Camera Diagnostics & Warm-up]
    B --> C[5-Second Live Notebook Countdown]
    C -->|Unmodified Copy| D[captures/scene_XX_original.jpg]
    D --> E[Preprocessing & Integrity Validation]
    E -->|BGR uint8 NumPy Array| F[YOLOv8n Inference Engine - CPU / CUDA]
    F -->|xyxy, conf, cls| G[Bounding Box Rendering & NMS Output]
    G --> H[outputs/scene_XX_detected.jpg]
    D --> I[Before & After Comparison Generator]
    H --> I
    I --> J[comparisons/scene_XX_comparison.png]
    G --> K[Pandas Tables, CSVs & 6 Analytics Charts]
    J --> L[reports/final_result_dashboard.png]
    K --> M[Automated Validation & Submission Packager]
    L --> M
```

---

## 10. Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python 3.11 |
| Distribution | Anaconda (`vision_ai` isolated environment) |
| Execution Platform | Jupyter Notebook |
| Image Acquisition | OpenCV (`opencv-python`) |
| Object Detection | Ultralytics YOLOv8 (`yolov8n.pt`) |
| Deep Learning Backend | PyTorch (`torch`, `torchvision`) |
| Numerical & Tabular | NumPy, Pandas |
| Visualization | Matplotlib |
| Interactive Controls | `ipywidgets`, `IPython.display` |
| File & Timing Utilities | `pathlib`, `time.perf_counter`, `nbformat` |

---

## 11. Project Directory Structure

```text
VISION-AI-YOLOv8/
├── YOLOv8_Object_Detection.ipynb
├── README.md
├── requirements.txt
├── environment.yml
├── .gitignore
├── models/
│   └── yolov8n.pt                  (downloaded on initial model execution)
├── captures/
│   ├── scene_01_original.jpg       (generated on Scene 01 execution)
│   ├── scene_02_original.jpg       (generated on Scene 02 execution)
│   └── scene_03_original.jpg       (generated on Scene 03 execution)
├── outputs/
│   ├── scene_01_detected.jpg       (generated on Scene 01 execution)
│   ├── scene_02_detected.jpg       (generated on Scene 02 execution)
│   └── scene_03_detected.jpg       (generated on Scene 03 execution)
├── comparisons/
│   ├── scene_01_comparison.png     (generated on Scene 01 execution)
│   ├── scene_02_comparison.png     (generated on Scene 02 execution)
│   └── scene_03_comparison.png     (generated on Scene 03 execution)
├── reports/
│   ├── detection_results.csv
│   ├── scene_summary.csv
│   ├── performance_metrics.csv
│   ├── object_distribution.png
│   ├── confidence_analysis.png
│   ├── performance_comparison.png
│   ├── final_result_dashboard.png
│   └── validation_report.json
├── screenshots/
│   └── final_result.png            (student-captured Jupyter Notebook screenshot)
├── samples/
│   ├── sample_vehicle.jpg              (static vehicle sample input image)
│   ├── sample_vehicle_detected.jpg     (real YOLOv8n COCO annotated output)
│   ├── sample_vehicle_comparison.png   (side-by-side vehicle comparison figure)
│   ├── sample_tiger.jpg                (static wildlife sample input image)
│   ├── sample_tiger_detected.jpg       (real YOLOv8n-OIV7 annotated Tiger output)
│   └── sample_tiger_comparison.png     (side-by-side tiger comparison figure)
├── uploads/                        (outputs from interactive ipywidgets image upload detection)
├── docs/
│   ├── ALGORITHM.md
│   ├── PROJECT_REPORT.md
│   ├── USER_GUIDE.md
│   ├── TROUBLESHOOTING.md
│   └── VALIDATION_REPORT.md
└── submission/                     (populated by Section 21 packaging cell)
```

---

## 12. Anaconda Environment Setup

Open **Anaconda Prompt** and create an isolated Python 3.11 environment:

```bash
conda create -n vision_ai python=3.11 -y
conda activate vision_ai
python -m pip install ultralytics opencv-python numpy pandas matplotlib ipywidgets notebook ipykernel
python -m ipykernel install --user --name vision_ai --display-name "Python (Vision AI)"
jupyter notebook
```

Alternatively, create the environment from `environment.yml`:

```bash
conda env create -f environment.yml
conda activate vision_ai
python -m ipykernel install --user --name vision_ai --display-name "Python (Vision AI)"
jupyter notebook
```

---

## 13. Jupyter Notebook Execution Guide

1. Launch `jupyter notebook` inside the project root directory using the `vision_ai` environment.
2. Open [YOLOv8_Object_Detection.ipynb](YOLOv8_Object_Detection.ipynb).
3. Select **Kernel -> Change Kernel -> Python (Vision AI)**.
4. Execute **Sections 03 to 12** sequentially to run diagnostics, initialize directories, load `yolov8n.pt`, and define all functions.
5. Position each physical scene and execute **Scene 01**, **Scene 02**, and **Scene 03** cells in **Section 13** one by one.
6. Run **Sections 14, 15, and 16** to export CSVs, 6 charts, and the final dashboard.
7. Capture an actual OS screenshot of the executed Jupyter Notebook and save it to `screenshots/final_result.png`.
8. Run **Section 20** (Validation), press **Ctrl + S** to save all outputs in the notebook, and run **Section 21** (Submission Packaging).

---

## 14. Camera Acquisition Workflow

Each call to `capture_scene(scene_id, camera_index=0, countdown=5, width=1280, height=720)`:
1. Opens the webcam using the optimal verified backend (`CAP_DSHOW` with `CAP_MSMF`/`CAP_ANY` fallback on Windows).
2. Requests `1280x720` resolution and warms up the camera sensor.
3. Streams throttled live preview frames directly into the Jupyter cell output.
4. Counts down **`5 -> 4 -> 3 -> 2 -> 1 -> CAPTURE`** on a temporary display copy while keeping frames fresh.
5. Captures and preserves an unmodified original frame at `captures/scene_XX_original.jpg`.
6. Guarantees hardware cleanup via `finally: cap.release()`.

---

## 15. Three-Scene Experiment Description

| Scene | Environment | Suggested Objects (Present Only If Detected) |
|---|---|---|
| **Scene 01** | Study Desk Environment | Laptop, Keyboard, Mouse, Book, Bottle, Cup, Cell phone |
| **Scene 02** | Indoor Room Environment | Person (with permission), Chair, Backpack, Television, Potted plant, Clock |
| **Scene 03** | Mixed Object Environment | Handbag, Bottle, Scissors, Cell phone, Umbrella, Household items |

---

## 16. Before-and-After Result Showcase

### Static Sample 01 — Vehicle Detection (`yolov8n.pt`, MS COCO 80 Classes)
Executed with the official `yolov8n.pt` model inside the isolated `vision_ai` Python 3.11 environment (CPU inference: `91.50 ms`, resolution `1024x575`, `conf=0.35`):

| Input Image | YOLOv8n Detected Output |
|---|---|
| ![Sample Vehicle Input](samples/sample_vehicle.jpg) | ![Sample Vehicle Detected Output](samples/sample_vehicle_detected.jpg) |

![Sample Vehicle Before and After Comparison](samples/sample_vehicle_comparison.png)

| Object_Name | Class_ID | Confidence | Confidence_Percentage | Bounding Box `(X1, Y1, X2, Y2)` | Inference Latency |
|---|---|---|---|---|---|
| `car` | `2` | `0.5930` | `59.30%` | `(102.60, 168.51, 718.54, 501.93)` | `91.50 ms` (CPU, cold start) |

### Static Sample 02 — Wildlife Detection (`yolov8n-oiv7.pt`, Open Images V7 600 Classes)
Because standard MS COCO (`yolov8n.pt`, 80 classes) does not contain a `tiger` class, the notebook's **Upload Image** module optionally supports official Ultralytics `yolov8n-oiv7.pt` (601 Open Images V7 classes, including class `534: Tiger`). Executed at `conf=0.25` (CPU inference: `69.29 ms`, resolution `547x365`):

| Input Image | YOLOv8n-OIV7 Detected Output |
|---|---|
| ![Sample Tiger Input](samples/sample_tiger.jpg) | ![Sample Tiger Detected Output](samples/sample_tiger_detected.jpg) |

![Sample Tiger Before and After Comparison](samples/sample_tiger_comparison.png)

| Object_Name | Class_ID | Confidence | Confidence_Percentage | Bounding Box `(X1, Y1, X2, Y2)` | Inference Latency |
|---|---|---|---|---|---|
| `Tiger` | `534` | `0.3133` | `31.33%` | `(239.05, 136.22, 492.39, 275.54)` | `69.29 ms` (CPU) |

### Three-Scene Laptop Webcam Experiment (Pending Live Execution)
> **Execution Notice:** The three mandatory webcam scenes (`Scene 01`, `Scene 02`, `Scene 03`) and the notebook UI screenshot must be executed interactively with your physical laptop camera inside `YOLOv8_Object_Detection.ipynb`. Once executed, their generated outputs will populate:
> - Scene 01 Comparison: `comparisons/scene_01_comparison.png`
> - Scene 02 Comparison: `comparisons/scene_02_comparison.png`
> - Scene 03 Comparison: `comparisons/scene_03_comparison.png`
> - Final Dashboard: `reports/final_result_dashboard.png`
> - Student Notebook Screenshot: `screenshots/final_result.png`

---

## 17. Object Detection Analytics

After running Sections 14–15, the notebook exports six charts across three visual files:
* `reports/object_distribution.png` — **Chart 01** (Object Class Distribution) & **Chart 02** (Scene-Wise Object Count)
* `reports/confidence_analysis.png` — **Chart 03** (Confidence Score Distribution) & **Chart 04** (Average Confidence by Class)
* `reports/performance_comparison.png` — **Chart 05** (Inference Latency Comparison) & **Chart 06** (Processing Stage Breakdown)

---

## 18. Actual Performance Results

* **Sample 01 (`samples/sample_vehicle.jpg`, `yolov8n.pt`):** Real inference completed in `91.50 ms` on CPU (`1024x575` input -> `640` `imgsz`, `1` detection: `car` at `59.30%`).
* **Sample 02 (`samples/sample_tiger.jpg`, `yolov8n-oiv7.pt`):** Real inference completed in `69.29 ms` on CPU (`547x365` input -> `640` `imgsz`, `conf=0.25`, `1` detection: `Tiger` at `31.33%`).
* **Three-Scene Webcam Experiment Status:** `IMPLEMENTED_NOT_EXECUTED` (live webcam captures and 3-scene benchmarks have not yet been executed interactively in Jupyter Notebook).
* Execute `YOLOv8_Object_Detection.ipynb` across Scenes 01–03 to populate `reports/performance_metrics.csv` and `reports/scene_summary.csv` with measured multi-scene telemetry.

---

## 19. Error Handling

* Explicit exception handling for missing camera, denied Windows privacy permissions, camera busy in another app, empty frames, mid-countdown camera disconnection, invalid indices, keyboard interruption, and failed file writes.
* Automatic CPU fallback with warning logs if CUDA GPU inference raises a runtime error.
* Clear recovery instructions if `models/yolov8n.pt` is missing or corrupted.

---

## 20. Testing and Validation

* Static notebook structure validation (`nbformat.validate`), Python syntax checks across all code cells (`ast.parse`), and non-camera helper verification have been executed.
* Full end-to-end camera capture, real-world inference, and submission validation (`reports/validation_report.json` / `docs/VALIDATION_REPORT.md`) run dynamically inside **Section 20** of the notebook.

---

## 21. Known Limitations

* Pretrained `yolov8n.pt` recognizes only the **80 MS COCO classes**; unseen custom object categories are not detected or may be misclassified.
* Small, heavily occluded, motion-blurred, or poorly lit items may fall below `CONFIDENCE_THRESHOLD = 0.35`.
* Some Windows camera drivers (e.g., `CAP_DSHOW`) report `0.0` FPS via `CAP_PROP_FPS`; live throughput depends on camera hardware and CPU/GPU speed.
* Ground-truth metrics (Precision, Recall, mAP) cannot be computed without manually labeled bounding boxes.

---

## 22. Future Enhancements

* Optional fine-tuning on custom academic/campus object datasets using YOLOv8 transfer learning.
* Multi-camera synchronized views and automated brightness normalization benchmarks.
* Export of aggregated reports directly to formatted PDF lab records.

---

## 23. Academic Significance

Demonstrates practical mastery of digital image acquisition, color-space transformations, single-stage deep object detection, NMS post-processing, quantitative performance profiling, and reproducible scientific documentation.

---

## 24. Developer Information

* **Developer:** JEYAARIKARAN P
* **Department:** Artificial Intelligence and Machine Learning
* **Institution:** Saveetha Engineering College
* **Project:** VISION AI V1.0 — Intelligent Object Detection Using YOLOv8 and Laptop Camera

---

## 25. References

1. Ultralytics GitHub Repository: https://github.com/ultralytics/ultralytics
2. Ultralytics YOLOv8 Documentation: https://docs.ultralytics.com/models/yolov8/
3. Ultralytics Predict Mode Guide: https://docs.ultralytics.com/modes/predict/
4. OpenCV Documentation: https://docs.opencv.org/
5. PyTorch Documentation: https://pytorch.org/
6. Project Jupyter Documentation: https://jupyter.org/

---

## 26. Licensing Considerations

* All project source code and academic documentation in this repository are prepared for educational and examination purposes.
* **Ultralytics YOLOv8** is governed by the **AGPL-3.0** license for open-source usage (commercial deployments require an Ultralytics Enterprise license). Please verify third-party package licenses (`OpenCV`, `PyTorch`, `NumPy`, `Pandas`, `Matplotlib`, `Jupyter`) before redistribution.
