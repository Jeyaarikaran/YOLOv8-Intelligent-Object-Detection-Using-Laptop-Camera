# Algorithm Specification — VISION AI V1.0

**Project:** Intelligent Object Detection Using YOLOv8 and Laptop Camera  
**Developer:** JEYAARIKARAN P (Department of AI & ML, Saveetha Engineering College)

---

## 1. High-Level End-to-End Algorithm

1. **Start** the Jupyter Notebook execution session in the `vision_ai` Python 3.11 Conda kernel.
2. **Import** OpenCV, PyTorch, Ultralytics `YOLO`, NumPy, Pandas, Matplotlib, `pathlib`, `time`, and optional `ipywidgets`.
3. **Initialize** centralized configuration constants (`CAMERA_INDEX = 0`, `CAPTURE_DELAY = 5`, `CAMERA_WIDTH = 1280`, `CAMERA_HEIGHT = 720`, `MODEL_NAME = "yolov8n.pt"`, `IMAGE_SIZE = 640`, `CONFIDENCE_THRESHOLD = 0.35`, `IOU_THRESHOLD = 0.45`, `NUMBER_OF_SCENES = 3`) and auto-select `DEVICE` (`"cuda"` if available else `"cpu"`).
4. **Create and verify** project directories (`models/`, `captures/`, `outputs/`, `comparisons/`, `reports/`, `screenshots/`, `docs/`, `submission/`).
5. **Probe** camera indices `0`, `1`, and `2` across supported backends (`CAP_DSHOW`, `CAP_MSMF`, `CAP_ANY` on Windows), releasing every handle in a `finally` block.
6. **Load** the pretrained `yolov8n.pt` model once into memory (storing weights locally in `models/yolov8n.pt`) and inspect `model.names`.
7. **For each scene** $s \in \{1, 2, 3\}$ (executed independently):
   1. Display scene instructions and camera readiness.
   2. Open `cv2.VideoCapture(CAMERA_INDEX, backend)`, request $1280 \times 720$, and perform sensor warm-up reads.
   3. Start a five-second real-time countdown (`5 -> 4 -> 3 -> 2 -> 1 -> CAPTURE`), streaming throttled previews via `IPython.display` onto temporary frame copies while polling fresh frames continuously.
   4. Capture and clone an unmodified original frame (`uint8` BGR) and save it to `captures/scene_XX_original.jpg`.
   5. Release the webcam handle in `finally`.
   6. Validate frame integrity (`ndim == 3`, 3 channels, `uint8`, non-empty) and convert a copy to RGB for Matplotlib display.
   7. Pass the raw BGR frame to `model.predict(source=image, conf=0.35, iou=0.45, imgsz=640, device=DEVICE, verbose=False)` with CUDA synchronization when running on GPU.
   8. Extract `boxes.xyxy`, `boxes.conf`, and `boxes.cls` on CPU, compute bounding-box widths/heights/areas, sort descending by confidence, and handle zero-detection scenes cleanly.
   9. Render bounding boxes, class labels, and confidence percentages using `result.plot()` (or optional custom renderer), preserving original dimensions, and save to `outputs/scene_XX_detected.jpg`.
   10. Display the original image, processed output image, side-by-side comparison figure (`comparisons/scene_XX_comparison.png`), and Pandas results table.
8. **Aggregate** all scene results into `reports/detection_results.csv`, `reports/scene_summary.csv`, and `reports/performance_metrics.csv`.
9. **Generate** six analytical charts (`object_distribution.png`, `confidence_analysis.png`, `performance_comparison.png`) and the three-scene summary dashboard (`reports/final_result_dashboard.png`).
10. **Validate** all outputs against structural, coordinate, confidence, and decodability checks (`reports/validation_report.json` and `docs/VALIDATION_REPORT.md`).
11. **Package** verified submission artifacts into `submission/`.
12. **Stop** execution cleanly.

---

## 2. Sub-Algorithm: `capture_scene` (Safe 5-Second Webcam Acquisition)

```text
INPUT : scene_id, camera_index, countdown=5, width=1280, height=720
OUTPUT: metadata dict containing unmodified BGR frame and saved file path

1. Validate scene_id >= 1, camera_index >= 0, countdown >= 0, width > 0, height > 0.
2. Try opening camera_index with preferred backend, falling back through backend candidates.
3. Set CAP_PROP_FRAME_WIDTH = width and CAP_PROP_FRAME_HEIGHT = height.
4. Perform 12 warm-up reads; verify at least one non-empty frame is received.
5. Create notebook display_id handle with encoded JPEG preview.
6. Set t_start = perf_counter().
7. While (perf_counter() - t_start) < countdown:
     a. Read frame from camera; track consecutive failures (raise if >= 15).
     b. Every >= 0.10 s, draw countdown text on a temporary COPY and update display_id.
8. Draw "CAPTURE" banner on temporary copy, read freshest post-countdown frame.
9. Clone final_frame -> original_image (unmodified).
10. Write original_image to captures/scene_XX_original.jpg and verify file exists.
11. Update display_id with clean original_image and print acquisition telemetry.
12. FINALLY: Always call cap.release().
```

---

## 3. Sub-Algorithm: `detect_objects` (Inference & Post-Processing)

```text
INPUT : image (BGR uint8), model, confidence, iou_threshold, image_size, device
OUTPUT: dict with detections_df, result, annotated_bgr, timings

1. Validate non-empty 3-channel uint8 image via preprocess_and_validate_image().
2. Increment global inference counter to identify cold-start vs warm-start run.
3. If CUDA active, call torch.cuda.synchronize().
4. Start perf_counter(), execute model.predict(...), synchronize CUDA again, stop timer.
   (If CUDA fails, log warning and retry on device="cpu".)
5. Extract Ultralytics preprocess, inference, and postprocess latencies.
6. If result.boxes is non-empty:
     a. Move xyxy, conf, cls tensors to CPU NumPy arrays.
     b. Clamp coordinates strictly within [0, image_width] x [0, image_height].
     c. Map class IDs via model.names and compute width, height, area, confidence %.
     d. Sort rows descending by Confidence and assign Detection_ID = 1..N.
   Else:
     a. Create empty DataFrame preserving exact 13-column DETECTION_COLUMNS schema.
7. Render annotated output via result.plot() and time rendering latency.
8. Return structured detection dictionary.
```
