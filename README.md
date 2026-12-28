# NeuroShield AI — Intelligent Insider Threat Prediction System

**NeuroShield AI** is a privacy-preserving, explainable, and human-in-the-loop insider threat prediction platform designed for enterprise Security Operations Centers (SOC).

## Repository Structure

```text
neuroshield-ai/
├── docs/
│   ├── architecture.md              # System architecture, Mermaid diagrams & dataflows
│   ├── data-schema.md               # Multi-source telemetry, feature store & governance schemas
│   └── threat-model-and-ethics.md   # Threat model, false-positive controls & surveillance boundaries
├── backend/
│   ├── requirements.txt
│   ├── neuroshield/
│   │   ├── config.py                # Risk tiers, privacy salts, governance policy settings
│   │   ├── governance/
│   │   │   ├── pseudonymizer.py     # Keyed HMAC-SHA256 PII pseudonymization & minimization
│   │   │   ├── rbac.py              # Role-based access control & dual-approval guardrails
│   │   │   ├── audit.py             # Tamper-evident hash-chained audit logger
│   │   │   └── fairness.py          # Cohort false-positive rate (FPR) & bias monitor
│   │   ├── ingestion/
│   │   │   ├── schemas.py           # Pydantic telemetry & alert schemas
│   │   │   └── cert_generator.py    # CERT-like synthetic multi-source telemetry generator
│   │   ├── features/
│   │   │   ├── temporal.py          # Rolling baselines, peer-group z-scores, off-hours ratios
│   │   │   ├── graph_features.py    # User-resource bipartite graph & structural drift features
│   │   │   └── feature_store.py     # Point-in-time feature assembly & normalization
│   │   ├── models/
│   │   │   ├── anomaly.py           # Isolation Forest + Autoencoder zero-day detectors
│   │   │   ├── sequence_graph.py    # Temporal Transformer/LSTM + Graph drift encoder
│   │   │   ├── calibration.py       # Composite 0–100 score calibration & risk tier mapping
│   │   │   ├── explainability.py    # Feature attribution (SHAP-style) & MITRE ATT&CK mapper
│   │   │   └── pipeline.py          # End-to-end training & evaluation (Precision@k, Recall, PR-AUC)
│   │   └── containment/
│   │       └── playbooks.py         # Guardrailed containment actions & approval workflow
│   ├── app/
│   │   └── main.py                  # FastAPI scoring, alert feedback, graph & containment API
│   └── scripts/
│       └── run_pipeline.py          # CLI runner for synthetic generation, training & evaluation
└── frontend/
    ├── package.json
    ├── tsconfig.json
    ├── next.config.mjs
    ├── tailwind.config.ts
    └── src/
        ├── types/neuroshield.ts     # Shared TypeScript contracts
        ├── data/mockData.ts         # Realistic demo telemetry & alerts for standalone preview
        ├── components/
        │   ├── ThreatNetworkGraph.tsx   # Interactive SVG user-resource risk & drift graph
        │   ├── RiskHeatmapTimeline.tsx  # 14-day risk heatmap + anomaly score overlay
        │   ├── AlertFeedPanel.tsx       # Live alert feed, SHAP attributions, MITRE & feedback
        │   ├── ContainmentModal.tsx     # Guardrailed containment actions with approval gate
        │   └── GovernanceBanner.tsx     # Privacy, RBAC, audit & fairness telemetry bar
        └── app/
            ├── layout.tsx
            ├── globals.css
            └── page.tsx             # Main NeuroShield AI SOC Analyst Workbench
```

## Quickstart

### 1. Python ML Pipeline & FastAPI Service
```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate  |  Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt

# Generate CERT-like synthetic data, build features, train hybrid models & print Precision@k / Recall
python -m scripts.run_pipeline

# Start the FastAPI scoring & SOC API
uvicorn app.main:app --reload --port 8000
```

### 2. Next.js SOC Analyst Dashboard
```bash
cd frontend
npm install
npm run dev
# Open http://localhost:3000
```
