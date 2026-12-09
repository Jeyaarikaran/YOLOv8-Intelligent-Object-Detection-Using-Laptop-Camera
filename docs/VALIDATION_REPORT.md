# Validation Report — VISION AI V1.0

**Overall Project Status:** `IMPLEMENTED_NOT_EXECUTED`  
**Audit Timestamp:** `2026-12-09T21:20:00+05:30`  
**Target Environment:** Windows 11 (`10.0.26300`, 64-bit) — Anaconda (`C:\ProgramData\anaconda3`, conda `23.5.2`)

> **Important Scope Notice:** This pre-execution validation report records all static checks, environment audits, and isolated non-camera unit tests actually executed after creating the source deliverables. Real-world laptop camera captures (`captures/scene_01..03_original.jpg`), live YOLOv8n inference (`outputs/scene_01..03_detected.jpg`), UI screenshots (`screenshots/final_result.png`), and final submission packaging remain `NOT_EXECUTED` until the student executes `YOLOv8_Object_Detection.ipynb` interactively inside the `vision_ai` Jupyter kernel. Running **Section 20** inside the notebook dynamically updates `reports/validation_report.json` and this file.

---

## 1. Environment Audit Summary (Observed)

| Component | Observed Status |
|---|---|
| Operating System | Windows 11 (`10.0.26300`, 64-bit AMD64) |
| CPU | 13th Gen Intel Core i5-1335U (10 cores / 12 logical processors) |
| GPU Hardware | NVIDIA GeForce MX550 (2048 MiB, Driver 596.71, CUDA Driver 13.2) |
| Conda Installation | `conda 23.5.2` (`base`, `opencv-env`, `lane37` detected; `vision_ai` not yet created) |
| Conda Environment (`vision_ai`) | `C:\Users\admin\.conda\envs\vision_ai\python.exe` — Python 3.11.18 (`ultralytics 8.4.231`, `torch 2.15.0+cpu`, `cv2 5.1.0`, `numpy 2.4.6`, `pandas 3.1.2`, `matplotlib 3.11.2`, `ipywidgets 8.1.9`, `notebook 7.6.6`) |
| Registered Jupyter Kernel | `Python (Vision AI)` in `C:\Users\admin\AppData\Roaming\jupyter\kernels\vision_ai` |
| Camera Hardware Probe (Index 0) | Accessible on `CAP_DSHOW` (`1280x720`, driver FPS `0.0`) and `CAP_MSMF` (`1280x720`, `30.0 FPS`) |

---

## 2. Pre-Execution Validation Matrix

| Test_Name | Expected_Result | Actual_Result | Status |
|---|---|---|---|
| Notebook File Exists | `YOLOv8_Object_Detection.ipynb` present | Verified (23 code cells, 0 markdown cells — code-only) | `PASS` |
| Notebook Schema Validation | Passes `nbformat.validate` (v4) | Valid nbformat v4 notebook | `PASS` |
| Code Cell AST Syntax Check | All code cells parse with Python `ast.parse` | All 21 code cells parsed cleanly | `PASS` |
| Code Hygiene & Constraints | No wildcard imports, prohibited frameworks, placeholders, or hardcoded paths | Clean across all checks | `PASS` |
| Directory Structure Verification | Required project & submission folders exist | All 13 directories verified (including `samples/` & `uploads/`) | `PASS` |
| Static Sample Image | `samples/sample_vehicle.jpg` present & decodes | Decoded `(575, 1024, 3) uint8` (`403,078` bytes) | `PASS` |
| Source Deliverables Check | 10 required source/doc files present | All 10 files verified | `PASS` |
| Isolated Non-Camera Pipeline Tests | Config, preprocessing, mock `detect_objects` (0 & 2 boxes), custom renderer, 300 DPI comparisons, 6 analytics charts, dashboard, validation, and packager execute cleanly in temp workspace | All unit checks passed (`15` packaged items, zero fabricated screenshots) | `PASS` |
| Isolated `vision_ai` Conda Kernel Setup | `vision_ai` env with `ultralytics` & `torch` ready | Created `vision_ai` (Python 3.11.18, `ultralytics 8.4.231`, `torch 2.15.0+cpu`) and registered `Python (Vision AI)` kernel | `PASS` |
| YOLOv8n Model Download (`models/yolov8n.pt`) | Official weights loaded in `models/` | Downloaded & loaded `models/yolov8n.pt` (80 COCO classes, `2.212s`) | `PASS` |
| Real YOLOv8n Sample Detection | Detect objects in `samples/sample_vehicle.jpg` (`yolov8n.pt`) & `samples/sample_tiger.jpg` (`yolov8n-oiv7.pt`) | Vehicle: `car` (`59.30%`, `91.50 ms` CPU); Tiger: `Tiger` (`31.33%`, `69.29 ms` CPU at `conf=0.25`) | `PASS` |
| Scene 01–03 Real Camera Captures | `captures/scene_01..03_original.jpg` exist & decode | Pending student physical scene setup & live execution | `NOT_EXECUTED` |
| Scene 01–03 YOLOv8 Annotated Outputs | `outputs/scene_01..03_detected.jpg` match original dims | Pending live execution | `NOT_EXECUTED` |
| Scene 01–03 Comparison Plots | `comparisons/scene_01..03_comparison.png` exist | Pending live execution | `NOT_EXECUTED` |
| Result CSVs & Report Charts | `reports/*.csv` and `reports/*.png` generated | Pending live execution | `NOT_EXECUTED` |
| Student Notebook Screenshot | `screenshots/final_result.png` captured manually | Pending live execution | `NOT_EXECUTED` |
| Final Submission Packaging | `submission/` populated with executed outputs | Pending live execution & validation | `NOT_EXECUTED` |

---

## 3. Completion Criteria to Reach `SUBMISSION_READY`

1. Create and activate the `vision_ai` Conda environment (`Python 3.11`) and install dependencies.
2. Execute **Sections 03–16** inside `YOLOv8_Object_Detection.ipynb` using your physical laptop webcam for Scene 01, Scene 02, and Scene 03.
3. Capture an actual OS screenshot of your executed Jupyter Notebook and save it as `screenshots/final_result.png`.
4. Run **Section 20** to overwrite `reports/validation_report.json` and this file with live verification checks confirming `SUBMISSION_READY`.
5. Save the notebook (**Ctrl + S**) and run **Section 21** to build the final `submission/` bundle.
