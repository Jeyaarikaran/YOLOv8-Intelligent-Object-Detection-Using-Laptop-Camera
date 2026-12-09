# Troubleshooting Guide — VISION AI V1.0

Use this reference to diagnose and resolve common environment, camera, Ultralytics, and Jupyter Notebook issues on Windows 10 / Windows 11.

---

## 1. Camera Issues

### Problem: `Unable to access camera index 0` / Camera Not Detected
* **Check Windows Privacy Settings:** Open *Settings → Privacy & security → Camera* and ensure **Camera access** and **Let desktop apps access your camera** are turned **ON**.
* **Close Conflicting Applications:** Close Zoom, Microsoft Teams, OBS Studio, Google Meet browser tabs, or the Windows Camera app—only one desktop process can hold exclusive webcam access at a time.
* **Verify Camera Index:** If you have a secondary USB webcam or virtual camera software installed, run **Section 07 (Camera Diagnostics)** to see whether your active camera is on index `0`, `1`, or `2`, then update `CAMERA_INDEX` in **Section 05**.

### Problem: OpenCV Prints `[WARN] VIDEOIO(DSHOW)` or `[ERROR] obsensor_uvc_stream_channel` During Diagnostics
* **Cause:** Section 07 intentionally probes indices `0`, `1`, and `2` to discover all attached cameras. When indices `1` or `2` have no hardware attached, OpenCV C++ logs low-level probe warnings to stderr.
* **Action:** As long as index `0` reports `Connected & Ready` and `Frame_Acquisition_OK = True`, these warnings for absent indices `1`/`2` are completely harmless.

### Problem: Reported FPS Shows `Unavailable (driver reported 0)`
* **Cause:** On Windows, `cv2.CAP_DSHOW` frequently returns `0.0` for `cv2.CAP_PROP_FPS` even while streaming live frames cleanly (whereas `cv2.CAP_MSMF` often reports `30.0`).
* **Action:** This is normal driver behavior. Capture works normally regardless of whether `CAP_PROP_FPS` reports `0.0`.

### Problem: Webcam Light Remains On After An Error
* **Action:** `capture_scene()` wraps `cap.release()` inside a `finally` block. If you forcefully interrupt or crash a notebook cell mid-execution and the LED stays active, run `Kernel -> Restart` in Jupyter Notebook to release all native handles.

---

## 2. Environment & Dependency Issues

### Problem: `ModuleNotFoundError: No module named 'ultralytics'` or `'torch'`
* **Cause:** Your notebook is running in Anaconda `base` or an environment where PyTorch/Ultralytics are not yet installed, or the `vision_ai` kernel was not selected.
* **Action:**
  1. Verify the top-right kernel indicator in Jupyter displays **`Python (Vision AI)`** (not `Python 3 (ipykernel)`).
  2. If `vision_ai` is missing from the Kernel menu, run in Anaconda Prompt:
     ```bash
     conda activate vision_ai
     python -m ipykernel install --user --name vision_ai --display-name "Python (Vision AI)"
     ```
  3. Restart Jupyter Notebook and re-select the kernel.

### Problem: `conda` or `powershell` Commands Fail in Terminal
* **Action:** Always use **Anaconda Prompt** (which pre-configures Conda PATH variables) instead of bare Command Prompt or misconfigured terminals.

---

## 3. Model & Detection Issues

### Problem: `yolov8n.pt` Download Fails or File Corrupted
* **Cause:** Interrupted initial download or offline environment without `models/yolov8n.pt`.
* **Action:** Delete any partial `models/yolov8n.pt` or `./yolov8n.pt` file, verify internet connectivity, and re-run **Section 09** so Ultralytics downloads a fresh verified checkpoint into `models/yolov8n.pt`.

### Problem: CUDA GPU Inference Raises Out-of-Memory or Driver Error
* **Action:** `detect_objects()` automatically catches CUDA inference failures, logs a warning, and retries on `cpu`. You can also force CPU execution explicitly in Section 05 by setting `DEVICE = "cpu"`.

### Problem: Zero Objects Detected in a Scene
* **Check Lighting & Framing:** Ensure objects are well-lit, unblurred, in focus, and not heavily cropped.
* **Check COCO Class Scope:** `yolov8n.pt` detects the **80 COCO classes** (`person`, `laptop`, `keyboard`, `mouse`, `book`, `bottle`, `cup`, `cell phone`, `chair`, `backpack`, `tv`, `potted plant`, `clock`, `handbag`, `scissors`, `umbrella`, etc.). Items outside COCO (e.g., pens, chargers, specific tools) may not be detected.
* **Adjust Threshold:** Lower `CONFIDENCE_THRESHOLD` carefully (e.g., from `0.35` to `0.25`) and recapture that scene.

---

## 4. Jupyter Notebook & `ipywidgets` Issues

### Problem: Interactive Control Panel Does Not Display Widgets
* **Action:** Ensure `ipywidgets>=8.0.0` is installed in `vision_ai` and refresh the browser tab after restarting Jupyter. Remember that **Sections 13–21** work completely without `ipywidgets`.

### Problem: Validation Reports `WARNING` for Missing `screenshots/final_result.png`
* **Action:** `reports/final_result_dashboard.png` is a generated Matplotlib figure, not a UI screenshot. Capture an actual screenshot of your executed Jupyter Notebook window using `Win + Shift + S` and save it as `screenshots/final_result.png`.
