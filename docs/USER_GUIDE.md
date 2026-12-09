# User Guide — VISION AI V1.0

This step-by-step guide walks you through setting up the isolated Anaconda environment, running the three-scene laptop camera experiment in Jupyter Notebook, capturing your required UI screenshot, and preparing your final academic submission.

---

## Step 1: Create the Isolated Anaconda Environment

Open **Anaconda Prompt** from the Windows Start Menu and run:

```bash
conda create -n vision_ai python=3.11 -y
conda activate vision_ai
python -m pip install ultralytics opencv-python numpy pandas matplotlib ipywidgets notebook ipykernel
python -m ipykernel install --user --name vision_ai --display-name "Python (Vision AI)"
```

---

## Step 2: Launch Jupyter Notebook in the Project Folder

In **Anaconda Prompt** (with `vision_ai` active), navigate to your project folder and launch Jupyter Notebook:

```bash
cd "c:\Users\admin\Downloads\YOLOv8 Intelligent Object Detection Using Laptop Camera"
jupyter notebook
```

1. In the browser tab that opens, click **`YOLOv8_Object_Detection.ipynb`**.
2. In the menu bar, click **Kernel → Change Kernel → Python (Vision AI)** (verify `"Python (Vision AI)"` appears in the top-right corner).

---

## Step 3: Execute Setup & Diagnostic Cells (Sections 03 – 12)

Run cells sequentially from **Section 03** through **Section 12**:
* **Section 03:** Confirms Python 3.11, Conda environment `vision_ai`, OpenCV, PyTorch, Ultralytics, and CUDA/CPU status.
* **Section 04–06:** Imports packages, loads configuration (`1280x720`, `conf=0.35`, `iou=0.45`, `5s` countdown), and creates all workspace directories.
* **Section 07:** Probes camera indices `0, 1, 2` and identifies the working laptop camera backend.
* **Section 08–12:** Downloads/loads `models/yolov8n.pt` once and defines acquisition, detection, rendering, and comparison utilities.
* **Upload Image & Sample Test (Optional):** Use the **Upload Image** `ipywidgets.FileUpload` widget (or run `detect_uploaded_image("path/to/image.jpg")`) to test YOLOv8 detection on any JPG/PNG image saved cleanly to `uploads/`, plus the sample test on `samples/sample_vehicle.jpg`.

---

## Step 4: Execute the Three-Scene Experiment (Section 13)

Execute each scene cell **one at a time**:

1. **Scene 01 — Study Desk Environment:** Arrange items such as your laptop, mouse, keyboard, book, bottle, or cup in front of the webcam. Run the Scene 01 cell, watch the `5 -> 4 -> 3 -> 2 -> 1 -> CAPTURE` preview, and inspect the original image, annotated image, comparison plot, and table.
2. **Scene 02 — Indoor Room Environment:** Point the webcam toward a room view (chair, backpack, monitor/TV, potted plant, clock, etc.) and run the Scene 02 cell.
3. **Scene 03 — Mixed Object Environment:** Arrange mixed household objects (bottle, handbag, scissors, cell phone, umbrella, etc.) and run the Scene 03 cell.

*To redo any individual scene without repeating the others, simply re-run that scene's cell (or use the Section 17 interactive control panel's **Recapture Scene** button).*

---

## Step 5: Generate Analytics, Dashboard & Validation (Sections 14 – 20)

1. Run **Section 14** to export `reports/detection_results.csv`, `reports/scene_summary.csv`, and `reports/performance_metrics.csv`.
2. Run **Section 15** to generate the 6 analytical charts (`object_distribution.png`, `confidence_analysis.png`, `performance_comparison.png`).
3. Run **Section 16** to generate `reports/final_result_dashboard.png`.
4. *(Optional)* Use **Section 17** for interactive threshold tuning or **Section 18** for confidence/resolution/lighting/live experiments.
5. **Capture Your Real Notebook Screenshot:** Take an actual screenshot (`Win + Shift + S`) of the executed Jupyter Notebook showing your results and save it as `screenshots/final_result.png`.
6. Run **Section 20** to execute automated validation (`reports/validation_report.json` and `docs/VALIDATION_REPORT.md`) and verify status reaches `SUBMISSION_READY`.

---

## Step 6: Save & Package Final Submission (Section 21)

1. Press **Ctrl + S** in Jupyter Notebook so all executed images, tables, and charts are saved inside `YOLOv8_Object_Detection.ipynb`.
2. Run **Section 21** to copy all approved deliverables into `submission/`.
3. Inspect the printed manifest to confirm zero missing files.
