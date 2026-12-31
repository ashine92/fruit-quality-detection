# Fruit Quality Detection with Computer Vision and Edge AI

A system that classifies **bananas** into four quality states from images of their surface. The model is trained on Azure Custom Vision, runs inference on a Qualcomm AI Box (QCS6490) at the edge, and reports results to a real-time web dashboard.

| Label | State |
|---|---|
| `unripe` | Green skin, not yet ripe |
| `ripe` | Ripe, evenly yellow skin |
| `overripe` | Past ripeness, with visible spots |
| `rotten` | Spoiled, with changes in structure or colour |

Predictions below the confidence threshold are recorded as `Unknown`.

## Contents

- [Features](#features)
- [Architecture](#architecture)
- [Hardware](#hardware)
- [Web Dashboard](#web-dashboard)
- [AI Model](#ai-model)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [API](#api)
- [Limitations and Future Work](#limitations-and-future-work)
- [Team](#team)

## Features

- On-device classification with TensorFlow Lite; no Internet connection needed for inference.
- Live camera stream to the dashboard over Socket.IO.
- Start and stop classification from the dashboard (**Start AI** / **Stop AI**).
- Counts per label, yield rate and daily trends.
- History with snapshots stored in SQLite, with manual relabelling and deletion.
- Classification of images uploaded from the browser (up to 10 at a time).

## Architecture

```mermaid
flowchart LR
    subgraph Cloud["Azure (training)"]
        CV[Custom Vision] -->|export| TFL[model.tflite]
    end
    subgraph Edge["Qualcomm AI Box (QCS6490)"]
        CAM[USB camera] --> RT["realtime.py (OpenCV)"]
        RT -->|HTTP POST JPEG| API["Flask + TFLite (Docker)"]
        API -->|JSON label, probability| RT
    end
    subgraph Server["Monitoring station"]
        BE[Node.js + Express] --> DB[(SQLite)]
        FE[React dashboard]
    end
    TFL -.->|packaged in container| API
    RT -->|REST: results, telemetry| BE
    RT -->|Socket.IO: video| BE
    BE -->|Socket.IO: video, state| FE
    FE -->|REST /api/v1| BE
```

How it works:

1. `realtime.py` reads frames from the USB camera and streams them to the backend.
2. While classification is on, one frame every 5 seconds is sent to the inference API in the container.
3. The model returns a probability for each of the four labels. The highest one wins, or `Unknown` if it is below the threshold.
4. The result and its snapshot are sent to the backend and saved to SQLite.
5. The dashboard shows the video and statistics. An operator removes rejected fruit from the conveyor by hand.

| Layer | Technology |
|---|---|
| Training | Azure Custom Vision |
| Inference | Python 3.9, TensorFlow Lite Runtime, Flask, Docker |
| Image capture | Python, OpenCV, Socket.IO client |
| Edge deployment | Azure IoT Edge, Azure Container Registry |
| Backend | Node.js, Express, Socket.IO, better-sqlite3 |
| Frontend | React, Vite, Tailwind CSS, Recharts |

<details>
<summary><b>Design diagrams</b> (labels in Vietnamese)</summary>
<br>

| System layers | Training and edge deployment |
|:---:|:---:|
| <img src="docs/images/system-layers.jpg" alt="System layer diagram" width="100%"> | <img src="docs/images/edge-deployment.jpg" alt="Training and edge deployment diagram" width="100%"> |

</details>

## Hardware

| Qualcomm AI Box | Test setup |
|:---:|:---:|
| <img src="docs/images/qualcomm-ai-box.jpg" alt="Qualcomm AI Box" width="100%"> | <img src="docs/images/hardware-setup.jpg" alt="AI Box, USB camera and monitoring laptop" width="100%"> |
| **Conveyor 3D model** | **Conveyor prototype** |
| <img src="docs/images/conveyor-model-3d.jpg" alt="3D model of the conveyor" width="100%"> | <img src="docs/images/conveyor-prototype.jpg" alt="Hand-cranked conveyor prototype" width="100%"> |

- **Qualcomm AI Box (QCS6490):** Ubuntu 20.04, passive cooling, RJ45 Ethernet, USB 3.0.
- **USB camera:** fixed on a U-shaped mount, looking straight down at the belt.
- **Conveyor:** about 30 × 30 cm, driven by a hand crank.
- **Monitoring station:** a laptop or PC running the web dashboard.

The prototype has **no sensors or servos**: the camera scans continuously and sorting is done manually.

## Web Dashboard

<p align="center">
  <img src="docs/images/web-dashboard.png" alt="Real-time web dashboard" width="850">
</p>

## AI Model

- **Dataset:** "Banana Classification" from Kaggle, labelled by folder.
- **Images on Custom Vision:** 3522 `ripe`, 1902 `unripe`, 2349 `overripe`, 4020 `rotten`.
- **Task:** multiclass image classification (one label per image), Food (compact) domain.
- **Export:** TensorFlow Lite, stored in `firmware/app/model.tflite` with `labels.txt`.

Results on Azure Custom Vision (Iteration 2, 50% probability threshold):

| Precision | Recall | AP |
|:---:|:---:|:---:|
| 97.5% | 97.4% | 99.6% |

These are Azure's evaluation figures on the training dataset. Accuracy on a real conveyor, across different lighting conditions and camera angles, has not been fully verified.

<details>
<summary><b>Azure Custom Vision screenshots</b></summary>
<br>

| Tagged dataset | Evaluation |
|:---:|:---:|
| <img src="docs/images/training-dataset.png" alt="Tagged images on Azure Custom Vision" width="100%"> | <img src="docs/images/model-performance.png" alt="Iteration 2 evaluation results" width="100%"> |

</details>

## Project Structure

```
.
├── firmware/              # Code that runs on the edge device
│   ├── app/               # Inference API (app.py, predict.py, model.tflite, labels.txt)
│   ├── azureml/           # Scoring script exported by Custom Vision
│   ├── Dockerfile         # Container for the inference API
│   ├── deployment.json    # Azure IoT Edge deployment manifest
│   ├── realtime.py        # Reads the camera, calls the model, sends data to the backend
│   ├── mock_ai.py         # Mock model (random results) for testing
│   └── check_cam_index.py # Finds the camera index
├── web-app/
│   ├── backend/           # Express + Socket.IO API
│   ├── frontend/          # React dashboard
│   └── database/          # SQLite file (created on first run)
├── docs/images/           # Figures used in this README
├── ai/                    # (empty)
└── hardware/              # (empty)
```

## Getting Started

Requirements: Node.js 20 or later, Python 3.9 or later, and Docker (to run the real model).

### 1. Web dashboard

```bash
cd web-app
npm install
npm run dev
```

The dashboard runs at <http://localhost:3000> and the backend on port `5000`.

### 2. Inference API

To run the real model with Docker (on the AI Box or any machine with Docker), from the repository root:

```bash
docker build -t fruit-classifier firmware
```

```bash
docker run -d -p 8080:8080 fruit-classifier
```

Test it with the sample image:

```bash
curl -X POST http://localhost:8080/image -F imageData=@firmware/banana_test.jpg
```

To try the interface without a model, use the mock server instead (port `5001`):

```bash
pip install flask
```

```bash
python firmware/mock_ai.py
```

### 3. Camera capture

```bash
pip install opencv-python numpy requests "python-socketio[client]"
```

Before running it, edit the `CONFIG` section of `firmware/realtime.py` to match your network (see [Configuration](#configuration)).

On the AI Box with a USB camera:

```bash
python firmware/realtime.py
```

On a laptop with a webcam:

```bash
python firmware/realtime.py --laptop
```

Then open the **Dashboard** tab and click **Start AI**.

## Configuration

In `firmware/realtime.py`:

| Variable | Current value | Notes |
|---|---|---|
| `BACKEND_API_URL` | `http://10.42.0.1:5000/api/v1/inferences` | Use the monitoring station's IP, or `localhost` if on the same machine |
| `BACKEND_SOCKET_URL` | `http://10.42.0.1:5000` | Same as above |
| `MODEL_URL` | `http://localhost:8080/image` | Use `http://127.0.0.1:5001/image` for the mock server |
| `INFERENCE_INTERVAL` | `5.0` | Seconds between classifications |
| `CONFIDENCE_THRESHOLD` | `0.50` | Threshold for the camera stream |

Backend environment variables (can be set in `web-app/backend/.env.development`):

| Variable | Default | Notes |
|---|---|---|
| `PORT` | `5000` | The frontend expects this port |
| `AI_MODEL_URL` | `http://10.42.0.10:8080/image` | Model used by the **Classify** tab |
| `CONFIDENCE_THRESHOLD` | `0.70` | Threshold for the **Classify** tab |

## API

All routes are prefixed with `/api/v1`:

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/stats` | Totals, yield rate, counts per label |
| `GET`, `POST` | `/telemetry` | Device status and FPS |
| `GET`, `POST` | `/inferences` | Read history, record a new result |
| `PATCH`, `DELETE` | `/inferences/:id/label` | Set or clear a manual label |
| `DELETE` | `/inferences/:id`, `/inferences`, `/inferences/all` | Delete one, several or all records |
| `POST` | `/inferences/cleanup` | Remove records whose image is missing |
| `POST` | `/snapshots` | Save a snapshot from the dashboard |
| `POST` | `/classify` | Classify uploaded images |

## Limitations and Future Work

**Limitations**

- The training data does not cover enough lighting conditions and camera angles.
- The conveyor and sorting mechanism are manual.
- The system has only been tested in a controlled environment, not in real production.
- Only the surface of the banana is assessed, not its internal quality.

**Future work**

- Expand the dataset and support more kinds of produce.
- Add more cameras and sensors to remove blind spots.
- Sync data to the cloud for quality trend analysis.
- Automate the actuators, communicating over PLC or Modbus.

## Team

Class D22CQCI01-N. Supervisor: **Nguyễn Văn Hiền**.

| Member | Role |
|---|---|
| Nguyễn Ngọc Hồng Ánh (team lead) | Edge AI & Firmware |
| Phan Ngọc Ngân | Frontend |
| Nguyễn Thiện Hưng | Backend |
| Võ Thị Kim Thoa | Hardware |

## License

This project is for academic and research use.
