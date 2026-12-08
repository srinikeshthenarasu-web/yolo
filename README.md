# YOLOv8 COCO Object Detection – CPU Streamlit App

A local image object-detection project using **Ultralytics YOLOv8n**, **PyTorch**, and **Streamlit**. Upload an image, detect supported COCO objects, and inspect bounding boxes, class labels, and confidence scores.

> This is a general COCO object detector, not a custom cat/dog/panda model. The standard COCO model has no separate panda class.

## 1. Project Title

**YOLOv8n-Based Image Object Detection Using Streamlit (CPU)**

## 2. Abstract / Introduction

Object detection identifies objects in an image and predicts their locations. This project uses the lightweight YOLOv8n model pretrained on COCO. A Streamlit web interface allows users to upload images, adjust the confidence threshold, run detection locally on a CPU, and view the annotated image and detection summary. This project uses pretrained weights and does not train or fine-tune a model.

## 3. Dataset & YOLO Model Details (COCO)

- **Dataset:** COCO (Common Objects in Context).
- **Model:** Ultralytics YOLOv8n pretrained weights (`yolov8n.pt`).
- **Task:** Object detection (class label, bounding box, confidence score).
- **Classes:** The standard COCO detection model recognizes 80 categories, including person, bicycle, car, dog, cat, chair, and bottle.
- **Weights:** Ultralytics downloads `yolov8n.pt` automatically on the first run. An internet connection is needed for this download.
- **Input:** JPG, JPEG, PNG, BMP, or WEBP image.

The project uses pretrained COCO weights, not a local copy of the full COCO dataset.

## 4. Environment Setup

Required software:
- Windows 10/11
- Anaconda or Miniconda
- Visual Studio Code
- Python 3.10
- Internet connection for package and model downloads

Download or clone this repository, extract it if needed, then open the project folder in VS Code using **File → Open Folder**. Open **Terminal → New Terminal**.

## 5. CPU Installation Steps

In Anaconda Prompt or a VS Code terminal where Conda is available:

```bash
conda create -n yolo_cpu python=3.10 -y
conda activate yolo_cpu
```

Install CPU-only PyTorch and TorchVision:

```bash
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
```

Install the remaining project dependencies:

```bash
pip install -r requirements.txt
```

Verify PyTorch:

```bash
python -c "import torch; print('PyTorch:', torch.__version__); print('CUDA available:', torch.cuda.is_available())"
```

For this CPU setup, `CUDA available` should normally be `False`.

If Conda is not recognized in the VS Code terminal, open **Anaconda Prompt**, activate the environment there, and launch VS Code with `code .`.

## 6. VS Code + Conda Run Instructions

1. Open the project folder in VS Code.
2. Open **Terminal → New Terminal**.
3. Activate the environment:

```bash
conda activate yolo_cpu
```

4. If prompted, select the `yolo_cpu` interpreter using **Ctrl+Shift+P → Python: Select Interpreter**.
5. Confirm that `(yolo_cpu)` appears at the start of the terminal prompt.

## 7. Streamlit Deployment

From the project root, run:

```bash
streamlit run app.py
```

The browser should open automatically. Otherwise, open the local URL printed in the terminal, usually `http://localhost:8501`.

Usage:
1. Upload an image.
2. Set the confidence threshold in the sidebar.
3. Click **Run object detection**.
4. View the annotated image and detection summary.
5. Download the annotated PNG if required.

Inference explicitly uses `device="cpu"`. The first run downloads `yolov8n.pt`; subsequent runs reuse the model.

## 8. Output Screenshots

Capture these screenshots on your own computer after running the project, and save them in the `Screenshots/` folder:

| Required evidence | Filename |
|---|---|
| Conda environment active in VS Code terminal | `conda_environment.png` |
| Terminal showing `streamlit run app.py` | `streamlit_terminal.png` |
| Streamlit app open in browser | `streamlit_ui.png` |
| Detection result with bounding boxes | `detection_result.png` |

On Windows, press **Win + Shift + S**, capture the relevant screen, save as PNG, and place it in `Screenshots/`. Do not submit fabricated or example screenshots.

## 9. Enhancements / Innovations

- Browser-based user interface using Streamlit.
- Adjustable confidence threshold.
- CPU inference; no dedicated NVIDIA GPU required.
- Annotated image with bounding boxes and labels.
- Detection summary with class names, confidence scores, and bounding-box coordinates.
- Lightweight YOLOv8n model variant.

## 10. Results & Conclusion

The app runs pretrained YOLOv8n inference on uploaded images and displays the objects recognized from the COCO categories. Each detection includes a class label, confidence score, and bounding box. Results depend on image quality, object size, lighting, and the confidence threshold.

This project demonstrates a local computer-vision workflow using Conda, VS Code, PyTorch, Ultralytics, and Streamlit. Categories not included in the pretrained COCO model require a separately annotated dataset and custom training.

## Project Structure

```text
YOLO-COCO-Streamlit-CPU/
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
├── models/
│   └── (yolov8n.pt downloads automatically; not committed)
├── sample_images/
│   └── (optional test images)
└── Screenshots/
    └── README.md
```

## GitHub Submission

1. Create a **Public** repository on GitHub, for example `YOLO-COCO-Streamlit-CPU`.
2. Upload the project files and folders. Do not upload your Conda environment or `.pt` model weights.
3. Add your four genuine screenshots to `Screenshots/`.
4. Confirm that `app.py`, `requirements.txt`, `README.md`, `.gitignore`, and `Screenshots/` are present.
5. Copy the public repository URL and submit **only that URL** in your LMS, as instructed.

## Troubleshooting

- **`conda` is not recognized:** Use Anaconda Prompt, activate `yolo_cpu`, then run `code .`.
- **Wrong Python interpreter:** Press `Ctrl+Shift+P`, select **Python: Select Interpreter**, then choose `yolo_cpu`.
- **`streamlit` is not recognized:** Activate `yolo_cpu` and run `pip install -r requirements.txt` again.
- **Model download fails:** Check the internet connection and retry.
- **CPU detection is slow:** Try a smaller image; CPU inference can be slower than GPU inference.
- **Port is busy:** Run `streamlit run app.py --server.port 8502`.

## References

- Ultralytics: https://docs.ultralytics.com/
- Streamlit: https://docs.streamlit.io/
- PyTorch installation: https://pytorch.org/get-started/locally/
- COCO dataset: https://cocodataset.org/
