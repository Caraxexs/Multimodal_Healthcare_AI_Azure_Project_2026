# Explainable Multimodal Cloud AI for Early Disease Risk Prediction

> An explainable, cloud-deployed AI system that fuses clinical (tabular) data and medical imaging to predict early disease risk — with SHAP and Grad-CAM based interpretability built into every prediction.

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![AWS](https://img.shields.io/badge/Cloud-AWS-orange?logo=amazon-aws&logoColor=white)](https://aws.amazon.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Kaggle](https://img.shields.io/badge/Trained%20on-Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/)
[![Status](https://img.shields.io/badge/Status-Active%20Development-yellow.svg)]()

---

## 📋 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Tech Stack](#tech-stack)
- [Model Pipeline](#model-pipeline)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [API Reference](#api-reference)
- [Results](#results)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgements](#acknowledgements)
- [Author](#author)

---

## Overview

Most disease-risk prediction systems rely on a single data source — either imaging **or** structured clinical data — and rarely explain *why* a prediction was made. This project addresses both gaps.

The system fuses **two independently trained ML models** — a CNN-based imaging model and a clinical/tabular ML model — into a single explainable pipeline. Predictions are accompanied by **SHAP** (for clinical feature attribution) and **Grad-CAM** (for image region attribution), and the combined risk score is served through a cloud-hosted inference API that any web or mobile client can call.

**Why this matters:**
- Clinical decisions need *evidence*, not just a probability score.
- Imaging and structured data alone each miss context the other provides.
- A cloud-native pipeline means the model can scale from a research notebook to a real clinical tool without a re-architecture.

---

## Key Features

- 🧠 **Dual-model architecture** — a CNN (e.g. EfficientNet/ResNet) for imaging risk, and a gradient-boosted model (XGBoost/LightGBM) for clinical/tabular risk, trained and validated independently.
- 🔗 **Late-fusion risk scoring** — both model outputs are combined into a single, calibrated 0–1 risk score.
- 🔍 **Built-in explainability** — SHAP value plots for clinical features and Grad-CAM heatmaps for imaging, generated per prediction, not as an afterthought.
- ☁️ **Cloud-native deployment** — trained artifacts are packaged and deployed via AWS (SageMaker, S3, API Gateway, Cognito, DynamoDB, SNS, CloudWatch) — see [Architecture](#system-architecture).
- 📓 **Reproducible training** — full training/validation/testing pipeline runs end-to-end in a Kaggle notebook, so results can be reproduced without local GPU setup.
- 🌐 **End-user application** — a simple web/mobile interface for uploading an image + clinical form and receiving a risk score with explanation.
- 📊 **Monitoring by design** — logging, metrics, and alarms are part of the architecture from day one, not bolted on later.

---

## System Architecture

Two architecture diagrams define this project:

### 1. AWS Cloud Architecture
Shows how AWS services interact — authentication, storage, model inference, results storage, notifications, and monitoring.

```
User → API Gateway (+ Cognito auth) → S3 (raw data)
     → SageMaker (Model 1: CNN, Model 2: Clinical ML)
     → Fusion + Explainability (SHAP + Grad-CAM) → Combined Risk Score
     → DynamoDB / RDS (results) → SNS/SES (notifications)
     → CloudWatch + CloudTrail (monitoring, logging, audit)
```

📎 *See `/docs/architecture-aws.png`*

### 2. Complete System Workflow
Shows the full project lifecycle — from local development to a live user-facing prediction.

```
Local dataset + code → Kaggle (train/test Model 1 & Model 2)
     → Export trained artifacts → AWS S3 / GCP Cloud Storage
     → Deployment & Inference Pipeline (two models + fusion)
     → Web / Mobile Application (upload → predict → explain)
```

📎 *See `/docs/architecture-system.png`*

> Both diagrams are included under `/docs`. Replace the placeholder paths above with your actual exported PNG/SVG files once added to the repo.

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Modeling** | Python, PyTorch/TensorFlow, XGBoost/LightGBM, scikit-learn |
| **Explainability** | SHAP, Grad-CAM (`pytorch-grad-cam` / `tf-keras-vis`) |
| **Training environment** | Kaggle Notebooks (GPU) |
| **Cloud (primary)** | AWS — SageMaker, S3, API Gateway, Cognito, DynamoDB, RDS, SNS, SES, CloudWatch, CloudTrail |
| **Cloud (alternate)** | GCP — Vertex AI, Cloud Run, Cloud Storage, Cloud Monitoring |
| **Backend/API** | FastAPI / Flask (REST inference endpoint) |
| **Frontend** | React / Streamlit (upload UI) |
| **CI/CD** | GitHub Actions |
| **Containerization** | Docker |

---

## Model Pipeline

| Stage | Component | Description |
|---|---|---|
| 1 | **Data ingestion** | Medical images (e.g. X-rays) + clinical/tabular data (vitals, labs, demographics) |
| 2 | **Model 1 — Imaging** | CNN (EfficientNet/ResNet) trained on image data → outputs imaging risk score (0–1) |
| 3 | **Model 2 — Clinical** | XGBoost/LightGBM trained on structured data → outputs clinical risk score (0–1) |
| 4 | **Fusion layer** | Combines both scores (weighted average / meta-learner) into one final risk score |
| 5 | **Explainability layer** | SHAP explains the clinical model's feature contributions; Grad-CAM highlights the image regions driving the imaging model's prediction |
| 6 | **Serving** | Combined score + explanations returned via REST API to the client application |

---

## Dataset

> Update this section with your actual dataset details before publishing.

- **Source:** _[e.g. Kaggle dataset name/link]_
- **Modalities:** Medical images (format: `.png`/`.dcm`) + structured clinical records (`.csv`)
- **Size:** _[number of samples]_
- **Preprocessing:** Image resizing/normalization, missing-value imputation, categorical encoding, train/val/test split (e.g. 70/15/15)
- **License/usage terms:** _[cite the dataset's license]_

---

## Project Structure

```
├── docs/
│   ├── architecture-aws.png          # Diagram 1
│   └── architecture-system.png       # Diagram 2
├── data/
│   ├── raw/                          # Local raw dataset (not committed)
│   └── processed/                    # Preprocessed data
├── notebooks/
│   └── kaggle_train_test.ipynb       # End-to-end training/testing notebook
├── src/
│   ├── models/
│   │   ├── image_model.py            # Model 1: CNN
│   │   └── clinical_model.py         # Model 2: XGBoost/LightGBM
│   ├── fusion/
│   │   └── fusion_layer.py           # Combines both model outputs
│   ├── explainability/
│   │   ├── shap_explainer.py
│   │   └── gradcam_explainer.py
│   ├── api/
│   │   └── main.py                   # FastAPI/Flask inference endpoint
│   └── preprocessing/
│       └── pipeline.py
├── deployment/
│   ├── aws/                          # SageMaker/Lambda deployment scripts
│   └── docker/
│       └── Dockerfile
├── app/                              # Frontend (web/mobile client)
├── tests/
├── requirements.txt
├── config.json
└── README.md
```

---

## Getting Started

### Prerequisites
- Python 3.10+
- pip / conda
- Docker (optional, for containerized deployment)
- AWS CLI configured with appropriate IAM permissions (for cloud deployment)

### Installation

```bash
# Clone the repository
git clone https://github.com/Caraxexs/Multimodal_Healthcare_AI_Azure_Project_2026.git
cd Multimodal_Healthcare_AI_Azure_Project_2026

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Training the models (Kaggle)

1. Upload `notebooks/kaggle_train_test.ipynb` and your dataset to Kaggle.
2. Run all cells to train, validate, and test both models.
3. Download the exported artifacts (`model1/`, `model2/`, `preprocessing/`) from the notebook output.

### Local inference (development)

```bash
python src/api/main.py
```

The API will be available at `http://localhost:8000`.

---

## Usage

```bash
# Example: sending an image + clinical data to the local API
curl -X POST http://localhost:8000/predict \
  -F "image=@sample_xray.png" \
  -F "clinical_data=@sample_patient.json"
```

**Example response:**

```json
{
  "imaging_risk_score": 0.72,
  "clinical_risk_score": 0.65,
  "combined_risk_score": 0.69,
  "explanations": {
    "shap_top_features": ["age", "blood_pressure", "glucose_level"],
    "gradcam_heatmap_url": "https://.../heatmap.png"
  }
}
```

---

## API Reference

| Endpoint | Method | Description |
|---|---|---|
| `/predict` | `POST` | Accepts image + clinical data, returns combined risk score + explanations |
| `/health` | `GET` | Health check for the inference service |
| `/model-info` | `GET` | Returns current deployed model versions |

> Full OpenAPI/Swagger docs available at `/docs` once the API is running (FastAPI auto-generates this).

---

## Results

> Populate with your actual evaluation metrics once available.

| Model | Accuracy | AUC-ROC | Precision | Recall | F1-score |
|---|---|---|---|---|---|
| Model 1 (Imaging) | – | – | – | – | – |
| Model 2 (Clinical) | – | – | – | – | – |
| **Fused model** | – | – | – | – | – |

---

## Roadmap

- [ ] Add federated/incremental retraining support
- [ ] Extend to additional disease categories
- [ ] Add a clinician-facing dashboard with historical trend tracking
- [ ] Benchmark GCP (Vertex AI) deployment against AWS
- [ ] Add CI/CD pipeline for automated model retraining and redeployment
- [ ] Conduct clinician evaluation of SHAP/Grad-CAM explanation quality

---

## Contributing

Contributions, issues, and feature requests are welcome.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add some feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## License

This project is licensed under the [MIT License](LICENSE).

---

## Acknowledgements

- Kaggle for providing free GPU compute for model training
- AWS for cloud infrastructure
- Open-source libraries: PyTorch, scikit-learn, SHAP, Grad-CAM implementations
- Referenced architecture pattern: [Azure IoT industrial solution architecture](https://learn.microsoft.com/en-my/azure/architecture/solution-ideas/articles/iot-industrial-solution-architecture)

---

## Author

**Pranav**  
Final-year B.Tech Information Technology, VIT Vellore  
📧 _[your email]_ | 🔗 _[LinkedIn]_ | 🔗 _[Portfolio]_

---

<p align="center">Built as part of BITE412L — Cloud Computing, Project Phase-I</p>
