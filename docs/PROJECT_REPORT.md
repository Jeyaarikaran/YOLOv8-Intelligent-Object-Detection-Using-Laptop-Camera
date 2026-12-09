# Academic Project Report — VISION AI V1.0

**Title:** Intelligent Object Detection Using YOLOv8 and Laptop Camera  
**Student / Developer:** JEYAARIKARAN P  
**Department:** Artificial Intelligence and Machine Learning  
**Institution:** Saveetha Engineering College  
**Platform:** Anaconda & Jupyter Notebook (Python, Windows 10 / Windows 11)

---

## 1. AIM
To acquire real-world digital images from an integrated laptop camera using OpenCV after a structured five-second visual countdown, perform multi-object detection using the pretrained YOLOv8 deep learning model (`yolov8n.pt`), render bounding boxes with class labels and confidence scores, and evaluate quantitative detection outputs and execution latency across three distinct indoor scenes inside Jupyter Notebook.

---

## 2. REQUIREMENTS

### 2.1 Software Requirements
* **Operating System:** Windows 10 / Windows 11 (64-bit)
* **Python Environment:** Anaconda (`vision_ai` environment, Python 3.11)
* **Interactive Platform:** Jupyter Notebook (`notebook`, `ipykernel`, `ipywidgets`)
* **Libraries:** `ultralytics`, `torch`, `torchvision`, `opencv-python`, `numpy`, `pandas`, `matplotlib`, `pillow`, `nbformat`

### 2.2 Hardware Requirements
* **Processor:** Multi-core x86-64 CPU (tested on 13th Gen Intel Core i5-1335U; full pipeline runs on CPU)
* **GPU (Optional):** CUDA-capable NVIDIA GPU (auto-detected if CUDA PyTorch is installed; automatic CPU fallback)
* **Camera:** Integrated laptop webcam or USB UVC camera supporting HD acquisition (`1280x720`)
* **Memory & Storage:** Minimum 8 GB RAM recommended; ~1 GB free disk space for dependencies, model weights, and high-DPI plots

---

## 3. THEORY

### 3.1 Digital Image Acquisition
A webcam converts optical scene reflections through a lens onto a CMOS sensor overlaid with a Bayer color filter array. An on-board Image Signal Processor (ISP) demosaics, balances, and quantizes light intensities into an 8-bit unsigned integer tensor $I(y, x, c) \in [0, 255]^{H \times W \times 3}$. OpenCV stores frames in **BGR** channel order, requiring explicit BGR-to-RGB conversion before Matplotlib visualization while allowing direct BGR NumPy input to Ultralytics YOLOv8.

### 3.2 Object Detection Fundamentals
* **Image Classification vs. Object Detection vs. Segmentation:** Classification assigns one label per image; object detection predicts axis-aligned bounding boxes $(x_1, y_1, x_2, y_2)$ and per-instance labels; segmentation predicts pixel-accurate masks.
* **Confidence Score:** Represents predicted objectness and class certainty in $[0, 1]$ (not equivalent to dataset precision or accuracy).
* **Intersection over Union (IoU):** $\text{IoU} = \frac{\text{Area}(A \cap B)}{\text{Area}(A \cup B)}$ measures spatial overlap between two boxes.
* **Non-Maximum Suppression (NMS):** Retains highest-confidence boxes per class and suppresses redundant overlapping proposals whose IoU exceeds `IOU_THRESHOLD` (`0.45`).

### 3.3 YOLOv8 Architecture
YOLOv8 is a single-stage, anchor-free detector combining a **C2f** backbone, **PAN-FPN** multi-scale feature fusion neck, and decoupled anchor-free detection heads. The lightweight **YOLOv8n** (`yolov8n.pt`) checkpoint is pretrained on the 80-class **MS COCO** benchmark.

---

## 4. ALGORITHM
1. Start the program in the `vision_ai` Jupyter kernel.
2. Import OpenCV, PyTorch, Ultralytics `YOLO`, NumPy, Pandas, Matplotlib, `pathlib`, `time`, and optional `ipywidgets`.
3. Initialize centralized configuration parameters (`CAMERA_INDEX=0`, `CAPTURE_DELAY=5`, `CAMERA_WIDTH=1280`, `CAMERA_HEIGHT=720`, `MODEL_NAME="yolov8n.pt"`, `IMAGE_SIZE=640`, `CONFIDENCE_THRESHOLD=0.35`, `IOU_THRESHOLD=0.45`, `NUMBER_OF_SCENES=3`).
4. Create and validate project folders (`models/`, `captures/`, `outputs/`, `comparisons/`, `reports/`, `screenshots/`, `docs/`, `submission/`).
5. Run bounded camera diagnostics (`0`, `1`, `2`) and release every handle safely.
6. Load the pretrained `yolov8n.pt` model once and inspect `model.names`.
7. For Scene 01 (Study Desk): open camera, run 5-second live countdown, capture and save `captures/scene_01_original.jpg`, release camera, display original image.
8. Validate image shape/type, execute YOLOv8 inference (`detect_objects`), extract coordinates and confidence scores, render bounding boxes, display processed image, save `outputs/scene_01_detected.jpg` and `comparisons/scene_01_comparison.png`, and print the results table.
9. Repeat Steps 7–8 independently for Scene 02 (Indoor Room) and Scene 03 (Mixed Objects).
10. Aggregate detections and timings into CSVs (`detection_results.csv`, `scene_summary.csv`, `performance_metrics.csv`).
11. Generate 6 analytics charts and `reports/final_result_dashboard.png`.
12. Run automated validation (`reports/validation_report.json` / `docs/VALIDATION_REPORT.md`), capture live Jupyter screenshot, package deliverables into `submission/`, and stop.

---

## 5. PROGRAM
The complete, modular Python implementation is contained in [YOLOv8_Object_Detection.ipynb](../YOLOv8_Object_Detection.ipynb) (23 sequential executable code cells, including interactive `ipywidgets` image upload detection via `detect_uploaded_image()` and an optional static sample test on `samples/sample_vehicle.jpg`) covering environment diagnostics, camera probing, `capture_scene()`, `initialize_yolov8_model()`, `preprocess_and_validate_image()`, `detect_objects()`, `render_custom_detections()`, `create_before_after_comparison()`, `run_scene_experiment()`, analytics charts, final dashboard, interactive `ipywidgets` control panel, optional advanced experiments, validation, and packaging.

---

## 6. OUTPUT
* **Execution Status:** `IMPLEMENTED_NOT_EXECUTED` (awaiting student execution with physical scene arrangements in Jupyter Notebook).
* Upon execution, the notebook populates:
  * Original captures: `captures/scene_01_original.jpg` – `scene_03_original.jpg`
  * Detected images: `outputs/scene_01_detected.jpg` – `scene_03_detected.jpg`
  * Comparisons: `comparisons/scene_01_comparison.png` – `scene_03_comparison.png`
  * Tabular & visual reports: `reports/*.csv` and `reports/*.png`

---

## 7. RESULT
> **Pending Live Execution:** Per strict scientific integrity rules, the experimental outcome and observed detection counts/latencies will be recorded only after the student executes all three real-world scenes in `YOLOv8_Object_Detection.ipynb` and runs Section 20 validation (`SUBMISSION_READY`).

---

## 8. DISCUSSION

* **Effect of Camera Resolution:** Higher webcam resolution (`1280x720` vs `640x480`) preserves sharper edges and small object textures before Ultralytics scales to `imgsz=640`, improving detail in archived originals while slightly increasing preprocessing and rendering overhead.
* **Effect of Lighting Conditions:** Low light introduces sensor ISO noise and reduces contrast, lowering confidence scores or causing missed detections; harsh backlighting can clip highlights and obscure silhouettes. Balanced diffuse ambient light yields the most reliable bounding boxes.
* **Effect of Object Distance:** Distant small items occupy fewer pixels after letterbox resizing to `640x640`, making them harder to detect than well-framed foreground items. Very close objects may be cropped out of frame, removing contextual cues.
* **Effect of Camera Angle:** Extreme top-down or steep side angles alter object silhouettes relative to COCO training viewpoints, occasionally lowering confidence compared to eye-level or slightly elevated oblique views.
* **Effect of Partial Object Occlusion:** When objects overlap heavily, hidden features reduce confidence and IoU separation; NMS (`0.45`) also filters tightly overlapping boxes of the same class.
* **Effect of Confidence Thresholds:** Lower thresholds (e.g., `0.25`) surface marginal detections at a higher risk of false positives; higher thresholds (e.g., `0.75`) retain only high-certainty predictions and may drop partially visible valid objects.
* **Computational Limitations:** Nano weights (`yolov8n.pt`) trade top-end detection precision for fast low-memory execution suitable for standard laptops.
* **CPU vs. GPU Inference Considerations:** CPU inference requires zero specialized drivers and finishes single images in tens to hundreds of milliseconds; CUDA GPU execution accelerates batch/live loops via parallel tensor cores and requires explicit `torch.cuda.synchronize()` around wall-clock timers (plus cold-start warm-up separation).

---

## 9. VIVA QUESTIONS AND ANSWERS (22 Questions)

1. **What is YOLOv8 and why is it called a single-stage detector?**  
   YOLOv8 (*You Only Look Once* version 8) predicts bounding boxes and class probabilities across the entire image in a single forward pass without a separate region-proposal stage, enabling fast inference.
2. **Why did you use `yolov8n.pt` instead of larger variants like `yolov8x.pt`?**  
   `yolov8n` (Nano) has the smallest parameter footprint and lowest latency, making it ideal for real-time or CPU-based laptop demonstrations without mandatory GPU hardware.
3. **What dataset was `yolov8n.pt` pretrained on, and how many classes does it detect?**  
   It is pretrained on the MS COCO dataset and detects **80** common object categories (e.g., `person`, `laptop`, `bottle`, `chair`, `cell phone`).
4. **Why does OpenCV return images in BGR format while Matplotlib expects RGB?**  
   OpenCV uses BGR due to legacy Windows camera/bitmap conventions, whereas Matplotlib expects RGB. Converting with `cv2.cvtColor(img, cv2.COLOR_BGR2RGB)` prevents swapped red/blue hues in plots.
5. **Why do we pass the OpenCV BGR image directly to `model.predict()`?**  
   Ultralytics accepts OpenCV BGR NumPy arrays natively and handles internal channel ordering, letterboxing, and $[0, 1]$ normalization once—avoiding redundant or double color/scale conversions.
6. **What does a confidence score of 0.82 mean, and is it equal to accuracy?**  
   It indicates the model's certainty (`82%`) that the box contains an object of the predicted class. It is *not* accuracy or precision, which require ground-truth labels to compute.
7. **What is Intersection over Union (IoU)?**  
   IoU is the ratio $\frac{\text{Area}(B_1 \cap B_2)}{\text{Area}(B_1 \cup B_2)}$ measuring spatial overlap between two bounding boxes on a scale from `0` (disjoint) to `1` (identical).
8. **How does Non-Maximum Suppression (NMS) work?**  
   NMS filters boxes below `CONFIDENCE_THRESHOLD`, selects the highest-scoring box for each class, suppresses overlapping boxes whose IoU exceeds `IOU_THRESHOLD`, and repeats until all candidates are processed.
9. **What happens if `CONFIDENCE_THRESHOLD` is set too high (e.g., 0.90) vs. too low (e.g., 0.10)?**  
   Too high drops genuine detections that are slightly occluded or small; too low introduces cluttered false-positive bounding boxes.
10. **Why is `cap.release()` placed inside a `finally` block?**  
    To guarantee that the laptop webcam hardware handle is always freed even if an exception or `KeyboardInterrupt` occurs mid-countdown, preventing camera lockouts.
11. **Why do we draw countdown overlays on `frame.copy()` instead of `frame`?**  
    So the archived `captures/scene_XX_original.jpg` remains completely unmodified, ensuring clean input to YOLOv8 and valid academic evidence.
12. **Why does the webcam undergo a short warm-up read loop before the countdown?**  
    To flush stale buffer frames and let the camera ISP stabilize auto-exposure and white balance before capture.
13. **What is cold-start inference latency?**  
    The very first inference pass includes one-time PyTorch/CUDA kernel initialization and memory allocation, making it noticeably slower than subsequent warm-start predictions.
14. **Why must `torch.cuda.synchronize()` be called when timing GPU inference?**  
    CUDA kernels execute asynchronously relative to Python; synchronization ensures wall-clock timers wait until GPU computation actually completes.
15. **What is the difference between `Theoretical_Inference_Throughput_FPS` and live camera FPS?**  
    `1000 / inference_time_ms` measures only the neural network forward-pass capacity; live camera FPS is bounded additionally by hardware exposure, USB/driver transfer, preprocessing, and notebook display rendering.
16. **Why does Windows DirectShow (`CAP_DSHOW`) sometimes report `0.0` FPS?**  
    Certain DirectShow webcam drivers do not expose frame-rate metadata through `CAP_PROP_FPS`. Reporting `"Unavailable"` avoids fabricating metrics.
17. **What is the role of `C2f` and `PAN-FPN` in YOLOv8?**  
    `C2f` modules in the backbone enrich gradient flow and feature reuse; `PAN-FPN` in the neck fuses features across multiple spatial scales so both small and large objects can be detected.
18. **How is YOLOv8 different from earlier anchor-based YOLO versions?**  
    YOLOv8 uses an **anchor-free** decoupled head that predicts object centers and box distances directly without requiring predefined anchor-box priors.
19. **How does your notebook handle a scene with zero detected objects?**  
    It avoids crashes by returning an empty DataFrame with the exact 13-column schema, rendering a valid output image, logging a warning in `validation_report.json`, and prompting the user to review lighting or thresholds.
20. **Why can't Precision, Recall, or mAP be reported for live webcam captures?**  
    Those evaluation metrics require manually annotated ground-truth bounding boxes for every captured frame, which do not exist for ad-hoc live captures.
21. **How does `preprocess_and_validate_image` preserve aspect ratio?**  
    It retains the full original camera resolution without distortion and lets Ultralytics apply aspect-ratio-preserving letterbox padding internally to `imgsz=640`.
22. **Why should `models/yolov8n.pt` and `.ipynb_checkpoints/` be excluded from `submission/`?**  
    Model weights are large reproducible external binaries, and checkpoints/virtualenvs inflate archive size unnecessarily without adding student experimental results.
