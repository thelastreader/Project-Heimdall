# 🛡️ Heimdall — Multimodal Tuberculosis Screening System

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Inference%20API-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-TypeScript-61DAFB?style=for-the-badge&logo=react&logoColor=black)

**Heimdall** is an end-to-end, full-stack **<u>multimodal AI screening platform</u>** engineered to assist early tuberculosis (TB) risk stratification by combining *chest radiograph feature analysis* with *structured clinical symptom intake*.

Built with a modular **Python & PyTorch** inference engine, a synchronous **FastAPI** backend, and a responsive **React + TypeScript** clinical interface, the system demonstrates production-ready ML software engineering—from automated image preprocessing and multi-branch neural fusion to type-safe REST APIs and unit-tested inference pipelines.

## ✨ Key Engineering Highlights

* 🧠 **<u>Multimodal Feature Fusion</u>:** Integrates dual convolutional visual encoders with a tabular clinical neural network in **PyTorch** to jointly evaluate radiographic patterns and *WHO-aligned* patient symptom indicators.
* 🖼️ **<u>Automated Radiograph Preprocessing</u>:** Implements deterministic **OpenCV / NumPy** pipelines featuring *luminance-channel contrast enhancement (CLAHE)*, spatial standardization, and channel normalization.
* ⚡ **<u>Low-Latency Synchronous Inference API</u>:** Powered by **FastAPI** with clean separation between routing, preprocessing, and model execution (`@torch.inference_mode()`), supporting both *CPU* and *CUDA* runtimes.
* 🔌 **<u>Resilient Weight-Optional Execution</u>:** Designed with graceful checkpoint loading so the REST API, CLI demo, and automated tests run seamlessly out-of-the-box even when proprietary model weights are withheld.
* 🗂️ **<u>Longitudinal Encounter Tracking</u>:** Links point-in-time clinical intake records and probability outputs to individual scan encounters for structured patient follow-up.
* 🧪 **<u>Automated Verification Suite</u>:** Includes **pytest** unit tests validating tensor shapes, probability calibration bounds, preprocessing invariants, and deterministic evaluation behavior.

## 🏗️ System Architecture

```text
+-------------------------------------------------------------------------+
|                     Clinical Web Interface (React + TS)                 |
|        Patient Intake  |  Chest X-Ray Upload  |  Screening Results      |
+------------------------------------+------------------------------------+
                                     | REST / JSON
                                     v
+-------------------------------------------------------------------------+
|                       FastAPI Inference Service                         |
|         Request Validation  |  Auth & Persistence  |  Orchestration     |
+------------------------------------+------------------------------------+
                                     |
                 +-------------------+-------------------+
                 |                                       |
                 v                                       v
+---------------------------------+     +---------------------------------+
|   Radiograph Preprocessing      |     |   Clinical Feature Encoder      |
|  RGB -> 224x224 -> LAB CLAHE    |     |  WHO-Aligned Symptom Vector     |
|  -> ImageNet Normalization      |     |  -> Normalization & Formatting  |
+----------------+----------------+     +----------------+----------------+
                 |                                       |
                 +-------------------+-------------------+
                                     |
                                     v
+-------------------------------------------------------------------------+
|                 Heimdall Multimodal Engine (PyTorch)                    |
|     Dual-CNN Visual Encoders  +  Tabular MLP  ->  Joint Fusion Head     |
+------------------------------------+------------------------------------+
                                     |
                                     v
+-------------------------------------------------------------------------+
|                          Screening Output                               |
|        Class Probabilities  |  Predicted Label  |  Latency (ms)         |
+-------------------------------------------------------------------------+
```

## 🛠️ Technology Stack

| Layer | Technologies | Core Role |
| :--- | :--- | :--- |
| 🤖 **Deep Learning & CV** | **Python**, **PyTorch**, *Torchvision*, *OpenCV*, *NumPy*, *Pillow* | <u>Multimodal neural architecture</u>, radiograph enhancement, and tensor inference |
| ⚙️ **Backend & API** | **FastAPI**, *Uvicorn*, *Pydantic*, *SQLAlchemy / MySQL* | <u>Synchronous REST inference</u>, schema validation, and encounter persistence |
| 💻 **Frontend Client** | **React**, **TypeScript**, *Vite*, *Tailwind CSS* | <u>Interactive screening workflow</u>, intake forms, and longitudinal scan views |
| ✅ **Quality & Tooling** | **Pytest**, *Git*, *Linux* | <u>Automated unit testing</u>, deterministic inference checks, and CI hygiene |

## 📁 Repository Structure

```text
.
├── backend
│   ├── app
│   │   ├── models
│   │   ├── routes
│   │   ├── services
│   │   └── utils
│   ├── Dockerfile
│   └── requirements.txt
├── frontend
│   ├── public
│   ├── src
│   ├── Dockerfile
│   └── package.json
├── scripts
│   └── demo_inference.py
├── tests
│   └── test_model.py
├── docker-compose.yml
├── requirements.txt
└── README.md
```

## 🚀 Quick Start & Verification

### 1. Clone & Install Python Dependencies
```bash
git clone <repository-url>
cd <repository-folder>

python -m venv .venv
source .venv/bin/activate        # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Run the Standalone PyTorch Inference Demo
```bash
python scripts/demo_inference.py
```

### 3. Execute the Automated Test Suite
```bash
pytest -v
```

### 4. Start the FastAPI Backend Server
```bash
uvicorn backend.app.main:app --reload
```
Interactive API documentation is available at `http://127.0.0.1:8000/docs`.

## 📡 Sample Inference Response (`/api/predict/single`)

```json
{
  "scan_id": 104,
  "prediction": "Active TB",
  "confidence": 0.9412,
  "probabilities": {
    "Non-TB": 0.0588,
    "Active TB": 0.9412
  },
  "inference_time_ms": 38.4,
  "disclaimer": "Academic screening prototype only. Not for clinical diagnosis."
}
```

## 🔒 Note on Model Weights & Research Artifacts

To protect intellectual property ahead of peer-reviewed publication, **<u>pretrained `.pt` model checkpoints, training pipelines, and curated datasets are intentionally excluded</u>** from this public repository. All inference modules, preprocessing pipelines, API endpoints, and unit tests initialize cleanly in *demo mode* so reviewers and engineers can inspect and execute the codebase without external weight files.

## ⚠️ Disclaimer
OUR FINAL YEAR PROJECT

> **<u>IMPORTANT MEDICAL & ACADEMIC NOTICE:</u>**  
> **Heimdall** is developed strictly as an **academic research and software engineering prototype** for computer-aided tuberculosis screening workflows. It is **<u>NOT a certified or regulatory-approved medical device</u>** and must **<u>NOT</u>** be used to make autonomous clinical diagnoses, treatment decisions, or patient triage determinations. All probabilistic outputs are intended solely for *research demonstration and decision-support evaluation* and must be confirmed through standard microbiological and clinical diagnostic protocols by qualified healthcare professionals.


---


<p align="center">
  <b>❤️ Made with love by Jatin, Kyati & Arjun ❤️</b>
</p>
