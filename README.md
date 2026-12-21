# Travel Style Segmentation & Drift Monitoring (End-to-End MLOps)

![Python 3.13](https://img.shields.io/badge/Python-3.13.11-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-Inference%20API-009688)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED)
![DVC & MLflow](https://img.shields.io/badge/MLOps-DVC%20%7C%20MLflow%20%7C%20Azure-5C2D91)
![CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF)

An end-to-end MLOps service that segments travel preference profiles from 24 numeric category ratings and returns a K-Means cluster assignment, distance to cluster centroid, an uncertainty flag, and the verified model version. Built to demonstrate reproducible ML delivery: versioned data, experiment tracking, model integrity checks at startup, containerized FastAPI serving, CI/CD deployment gates, monitoring & alerting, and deliberate semantic-failure recovery.

> **Cloud Status:** Azure Container Apps, Azure ML, ACR, and Monitor resources were cleanly retired after the live cloud demonstration to avoid idle costs (verified in [reports/cleanup.json](reports/cleanup.json)). **No Azure account is required to run or evaluate this repository** — the verified CC BY 4.0 dataset, canonical model artifact, Docker setup, test suite, and saved cloud evidence are all included here.

---

## My Role & Contribution

- **Author:** **Perawis Buranasing (Dew)** — Faculty of ICT, Mahidol University
- **End-to-End Implementation:** Implemented the complete MLOps workflow end-to-end across data preparation & DVC versioning, preprocessing & K-Means vs. Gaussian Mixture Model (GMM) comparison, MLflow tracking & model bundling, FastAPI inference & runtime artifact verification, Docker packaging, GitHub Actions CI/CD gates, Azure Container Apps deployment, monitoring/alerting, and deliberate semantic-failure recovery testing.
- **Academic Context:** Originally developed for *ITCS355 — Machine Learning Operation and Deployment* at Mahidol University (with project teammates Supitsara Tanasarnsukstid and Atichat Kangsamut). The original untouched course submission archive remains at [ITCS355-Final-PJ-6688012-6688121-6688193](https://github.com/DewPerawis/ITCS355-Final-PJ-6688012-6688121-6688193).

---

## System Architecture

```mermaid
flowchart TB
    subgraph BUILD["Build: Data & Model"]
        direction LR
        DATA["UCI Travel Ratings CSV<br/>(CC BY 4.0)"] --> VERSION["Versioned Data & Code<br/>Git / DVC"]
        VERSION --> TRAIN["Preprocessing & Study<br/>K-Means vs. GMM"]
        TRAIN --> REGISTRY["Tracked & Bundled Model<br/>MLflow / SHA-256 Manifest"]
    end

    subgraph SHIP["Ship: Tested Delivery"]
        direction LR
        CI["GitHub Actions<br/>Portability + Unit/API Tests"] --> GATE{"Checks pass?"}
        GATE -->|Yes| IMAGE["Verified Bundle & Image<br/>Docker / ACR"]
        IMAGE --> API["Inference API<br/>FastAPI / Azure Container Apps"]
        GATE -->|No| STOP["Deployment Blocked"]
    end

    subgraph RUN["Operate: Monitoring & Recovery"]
        direction LR
        LOGS["Structured JSON Logs<br/>& Request IDs"] --> DASH["Monitoring Dashboard<br/>& Drift Checks"]
        LOGS --> ALERT["Azure Monitor<br/>Alert Rule"]
    end

    REGISTRY --> CI
    API --> LOGS
```

### Engineering Highlights
- **Tamper-evident model loading (`service/runtime.py`):** On startup, the API verifies the model bundle's SHA-256 hash, Python/package versions, feature order, distance thresholds, and golden-profile predictions before `/ready` returns `200`.
- **Provider portability (`scripts/portability_audit.py`):** Core ML (`src/`), API (`service/`), monitoring, and tests are strictly isolated from Azure-specific code (`cloudlayer/`), enforced automatically in CI.
- **Deliberate semantic failure & canary recovery:** Injecting a silent segment-mapping swap (`MLOP_FAILURE_MODE=wrong_mapping` in staging) leaves `/health` and `/predict` returning `200`, while `GET /canary` detects the semantic mismatch and fails with `503` — triggering alerting and regression protection:

```mermaid
flowchart LR
    FAULT["Staging Only<br/>Swap Segment Names"] --> DETECT["Semantic Canary<br/>GET /canary -> 503"]
    DETECT --> RESTORE["Restore Config<br/>& Restart Service"]
    RESTORE --> RECOVER["Confirm Recovery<br/>GET /canary -> 200"]
    DETECT -.-> ALERT["Saved Azure Monitor<br/>Alert Record"]
    RECOVER -.-> TEST["Automated API<br/>Regression Test"]
```

---

## Quickstart — Run Locally (No Azure Needed)

### Option A: Docker Compose (Recommended — 1 Command)

```bash
docker compose up --build
```

Then open interactive Swagger docs at **http://127.0.0.1:8000/docs**, or test the endpoints directly:

```bash
# 1. Liveness, readiness, and semantic canary checks
curl http://127.0.0.1:8000/health
curl http://127.0.0.1:8000/ready
curl http://127.0.0.1:8000/canary

# 2. Sample prediction (expects 1-100 profiles with 24 ratings in [0, 5])
curl -X POST http://127.0.0.1:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"profiles":[{"Category 1":1.2,"Category 2":1.5,"Category 3":2.1,"Category 4":2.8,"Category 5":3.4,"Category 6":2.9,"Category 7":4.1,"Category 8":3.2,"Category 9":2.5,"Category 10":2.0,"Category 11":1.8,"Category 12":1.4,"Category 13":1.1,"Category 14":1.0,"Category 15":1.3,"Category 16":1.6,"Category 17":2.2,"Category 18":2.4,"Category 19":1.9,"Category 20":1.7,"Category 21":1.5,"Category 22":2.0,"Category 23":1.8,"Category 24":1.6}]}'
```

**Optional — Trigger the deliberate semantic-failure demo locally:**

```bash
docker compose --profile failure-demo up --build
# http://127.0.0.1:8001/health -> 200 OK
# http://127.0.0.1:8001/canary -> 503 Semantic canary failed
```

### Option B: Local Python Environment (`Python 3.13.11`)

```bash
python3 -m venv .venv-review
source .venv-review/bin/activate   # Windows PowerShell: .\.venv-review\Scripts\Activate.ps1
python -m pip install -r requirements-service.lock.txt httpx==0.28.1

# Verify portability, artifact integrity, and full test suite
python scripts/portability_audit.py
python -m unittest tests.test_contract_ci tests.test_api tests.test_runtime

# Start local API
python -m uvicorn service.app:app --host 127.0.0.1 --port 8000
```

| API Endpoint | Purpose |
|---|---|
| `GET /health` | Process liveness check |
| `GET /ready` | Confirms SHA-256-verified model bundle & golden fixtures are loaded |
| `POST /predict` | Scores 1–100 profiles (24 named finite ratings in `[0, 5]`); returns `422` on invalid input, `200` with `segment: null` when uncertain |
| `GET /canary` | Validates live semantic segment mapping against golden reference profiles |

---

## Verified Results & Honest Limitations

All metrics below come directly from saved evaluation artifacts in [reports/](reports/) (no fabricated or cherry-picked numbers):

| Aspect | Verified Result & Interpretation |
|---|---|
| **Dataset** | UCI Travel Review Ratings (CC BY 4.0): 5,456 raw rows → 5,454 accepted, 2 malformed rows quarantined. Duplicate profiles kept within a single split: **3,817 train / 817 validation / 820 test**. User IDs excluded. |
| **Clustering** | **K-Means (`k=5`)**: validation silhouette **0.1448**, test silhouette **0.1445** (Davies-Bouldin 1.9914). **GMM** baseline: validation silhouette **0.0957**. *Silhouette measures cluster separation, not supervised accuracy; segment labels are provisional.* |
| **Uncertainty Flag** | Per-cluster 95th-percentile training distance threshold (`5.88%` flagged uncertain on validation). Distance is geometric, not a calibrated probability. |
| **Latency** | Local warm p95: **274.54 ms** ([local-load.json](reports/serving-recheck/local-load.json)). Historical Azure Container Apps warm p95: **813.77 ms** initial / **624.83 ms** pooled client (200 requests, concurrency 10) — included network overhead and did not meet the 300 ms proposal target. Cold activation from 0 replicas: **3,819.60 ms** (single observation). |
| **Drift Check** | Offline controlled input-shift experiment ([input-drift.json](reports/input-drift.json)); input drift alone does not prove concept drift. |
| **Cloud Cost** | Historical demo spend: **USD 1.45** across 2,707 scored profiles (USD 0.53 / 1,000 profiles including idle time; [COST_REPORT.md](docs/COST_REPORT.md)). |

### Saved Benchmark & Monitoring Visuals

| Warm Latency (Local vs. Azure Container Apps) | Application Request & Latency Logs |
|---|---|
| ![Warm latency benchmark](output/presentation/figures/warm-latency.png) | ![Monitoring logs](output/presentation/figures/monitor-logs.png) |

---

## Saved Cloud & CI/CD Evidence

Although live Azure resources have been deleted ([reports/cleanup.json](reports/cleanup.json)), full delivery artifacts are preserved in this repository:
- **Verified CI/CD Gate Runs (Historical Course Archive):**
  - [Passing tests + Azure deployment run](https://github.com/DewPerawis/ITCS355-Final-PJ-6688012-6688121-6688193/actions/runs/38173375457)
  - [Intentional failing test -> deployment blocked](https://github.com/DewPerawis/ITCS355-Final-PJ-6688012-6688121-6688193/actions/runs/38173380800)
- **Model Card & Presentation:** [One-Page Model Card (PDF)](output/pdf/MODEL_CARD.pdf) · [Model Card (Markdown)](docs/MODEL_CARD.md) · [Final Presentation (PDF)](output/presentation/6688012_6688121_6688193_Presentation.pdf)
- **Cloud Monitoring, Alert & Recovery Records:** [finish-ci-evidence.json](reports/finish-ci-evidence.json) · [finish-alert.json](reports/finish-alert.json) · [finish-failure.json](reports/finish-failure.json) · [finish-recovery.json](reports/finish-recovery.json) *(Azure Subscription IDs redacted for public portfolio hygiene).*

---

## Repository Structure

| Path | Description |
|---|---|
| [src/](src/) | Data validation/splitting (`data.py`), K-Means/GMM study (`train.py`), bundle export & inference (`bundle.py`) |
| [service/](service/) | FastAPI routes (`app.py`) and startup integrity/golden-fixture checks (`runtime.py`) |
| [tests/](tests/) | Unit, API contract, runtime integrity, semantic regression, and mocked cloud tests |
| [scripts/](scripts/) | Reproducible pipeline runner (`reproduce.py`), portability audit, HTTP/Docker/load checks |
| [monitoring/](monitoring/) | Offline input-drift simulation and telemetry queries |
| [tracking/](tracking/) | Local MLflow tracking and model registry helpers |
| [cloudlayer/](cloudlayer/) | Isolated Azure Blob, Azure ML, ACR, Container Apps, Monitor, and cleanup adapters |
| [infra/](infra/) | Azure deployment and recovery templates |
| [data/raw/](data/raw/) | Verified UCI Travel Review Ratings CSV (`CC BY 4.0`) + [data/raw.dvc](data/raw.dvc) pointer |
| [models/artifacts/](models/artifacts/) | Canonical SHA-256-verified model bundle (`abfd88e893ca/bundle.joblib`) |
| [reports/](reports/) | Manifests, golden fixtures, evaluation metrics, latency checks, and saved cloud evidence |
| [docs/](docs/) | [LOCAL_REVIEW.md](docs/LOCAL_REVIEW.md), [MODEL_CARD.md](docs/MODEL_CARD.md), [COST_REPORT.md](docs/COST_REPORT.md), [DATA_LICENSE.md](docs/DATA_LICENSE.md) |

---

## Dataset Attribution

Renjith, S. (2018). *Travel Review Ratings*. UCI Machine Learning Repository. DOI: [10.24432/C5C31Q](https://doi.org/10.24432/C5C31Q). Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (see [docs/DATA_LICENSE.md](docs/DATA_LICENSE.md)).
