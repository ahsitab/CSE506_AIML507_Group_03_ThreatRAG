# ThreatRAG: Evidence-Grounded Multi-Agent Cybersecurity Intelligence with Adaptive Hybrid Retrieval and Calibrated Flow Analysis

**Course:** AI506 / AIML-507 — Multi-Agent Retrieval-Augmented Generation Systems (MSc in AI & Machine Learning)  
**Department:** Department of Computer Science and Engineering, East West University, Dhaka, Bangladesh

---

## Project Links & Submission Deliverables

| Resource | Link / Path |
| :--- | :--- |
| **Live Web Application (Streamlit Cloud)** | [https://threatraga507.streamlit.app/](https://threatraga507.streamlit.app/) |
| **GitHub Repository** | [https://github.com/ahsitab/CSE506_AIML507_Group_03_ThreatRAG](https://github.com/ahsitab/CSE506_AIML507_Group_03_ThreatRAG) |
| **IEEE Technical Report (PDF)** | [report/Group3_Report.pdf](report/Group3_Report.pdf) ([LaTeX Source](report/source/main.tex)) |
| **Final Demonstration Slides (PDF & PPTX)** | [slides/Group3_Slides.pdf](slides/Group3_Slides.pdf) \| [slides/Group3_Slides.pptx](slides/Group3_Slides.pptx) |
| **50-Question Evaluation Benchmark** | [data/evaluation/ai506_test_questions.json](data/evaluation/ai506_test_questions.json) ([CSV](data/evaluation/ai506_test_questions.csv)) |
| **Sample Demonstration Inputs** | [data/evaluation/demo_queries.json](data/evaluation/demo_queries.json) |
| **Research & Evaluation Notebook** | [notebooks/ThreatRAG_Research_and_Evaluation.ipynb](notebooks/ThreatRAG_Research_and_Evaluation.ipynb) |

---

## Group Members & Contributions

| Student ID | Name | Primary Contributions |
| :--- | :--- | :--- |
| `2026-2-74-008` | **Asfar Hossain Sitab** | System architecture, multi-agent orchestration (`agents/`), hybrid RAG engine (`rag/`), LightGBM calibration (`models/`), FastAPI/Streamlit deployment, and experimental evaluation. |
| `2026-2-74-003` | **Sababa Hoque Saba** | Retrieval and calibration verification, cross-artifact consistency auditing, documentation, and evaluation review. |
| `2026-2-74-009` | **Parmita Hossain Simia** | 50-question AI506 benchmark validation, qualitative case & failure analysis, and final presentation slides. |
| `2026-2-74-018` | **Shayma Binte Hamid** | Literature review, MAIN-RAG base-paper mapping, dataset provenance analysis, and IEEE report authoring. |

---

## 1. Problem Definition & Objectives

Security Operations Center (SOC) analysts must correlate high-volume network telemetry with heterogeneous threat intelligence (MITRE ATT&CK techniques, CISA KEV advisories, historical incident reports). Existing workflows suffer from two limitations:
1. **Black-box ML intrusion classifiers** flag anomalous flows without semantic explanation, technique mapping, or mitigation context.
2. **Standard single-pass LLMs / RAG pipelines** miss exact alphanumeric identifiers (`CVE-2023-34362`, `T1498.001`), hallucinate unsupported claims, and lack probabilistic uncertainty calibration.

**ThreatRAG** addresses this for Tier-1/Tier-2 SOC analysts and security researchers through four core objectives:
1. **Multi-Agent Collaboration:** Coordinate four specialized agents (**Coordinator**, **Retrieval Specialist**, **Security Reasoning Specialist**, and **Evidence Verification Specialist**) with a bounded verification feedback loop (`max_retries = 2`).
2. **Tri-Modal Hybrid Retrieval:** Fuse dense semantic search (`all-MiniLM-L6-v2` in ChromaDB), sparse lexical search (`BM25Okapi` with security entity tokenization), and structured NetFlow matching via Reciprocal Rank Fusion ($k=60$) and cross-encoder reranking (`ms-marco-MiniLM-L-6-v2`).
3. **Calibrated Flow Analysis:** Compare Logistic Regression, Random Forest, and LightGBM with post-hoc Platt scaling and isotonic calibration on a balanced 30,000-flow CIC-IDS2017 subset.
4. **Evidence Grounding & Defensive Safety Gate:** Audit bracketed citations against retrieved chunk IDs, enforce abstention/qualification on insufficient evidence, and require mandatory human analyst approval before any mitigation action.

---

## 2. Base Research Paper & Adaptation (MAIN-RAG, ACL 2025)

- **Selected Base Paper:** C.-Y. Chang, C.-H. Lee, N.-H. Wang, and Y.-N. Chen, *"MAIN-RAG: Multi-Agent Filtering Retrieval-Augmented Generation,"* Proceedings of ACL 2025, pp. 2607–2622.
- **Adopted:** Decoupling passage assessment/verification from answer synthesis and using an iterative feedback loop when evidence is insufficient.
- **Adapted:** Tailored agent roles and evidence verification to cybersecurity taxonomies (**MITRE ATT&CK Enterprise v14.1** and **CISA KEV**), separating empirical observations from inferential hypotheses rather than replicating MAIN-RAG's token-log-probability judge-bar mechanism (`\tau_q`).
- **Extended:** Added tri-modal hybrid retrieval (dense + BM25 + structured network telemetry), post-hoc probability calibration (Platt / isotonic scaling), and a mandatory human-in-the-loop defensive approval gate.
- Detailed mapping: [research/selected_base_paper.md](research/selected_base_paper.md) and [research/paper_to_project_mapping.md](research/paper_to_project_mapping.md).

---

## 3. Multi-Agent Architecture & Workflow

```text
[User Query / Network Telemetry]
        |
        v
[1. Coordinator / Planner Agent]  (agents/coordinator.py)
  - Sanitizes input, builds plan, manages ThreatRAGState, caps retries (max_retries=2)
        |
        v
[2. Cybersecurity Retrieval Specialist]  (agents/retrieval_agent.py)
  - Queries ChromaDB (dense) + BM25Okapi (lexical) + Structured Flow Matcher -> RRF (k=60) + Cross-Encoder
        |
        v
[3. Security Reasoning Specialist]  (agents/reasoning_agent.py)
  - Runs calibrated LightGBM classifier, maps MITRE ATT&CK IDs, separates facts vs. hypotheses
        |
        v
[4. Evidence Verification Specialist]  (agents/verification_agent.py)
  - Audits bracketed citations against retrieved chunk IDs, checks similarity/support
  - If INSUFFICIENT_EVIDENCE & retries < 2 --> triggers feedback loop back to Retrieval
  - If unsupported after max_retries     --> emits qualified abstention warning
        |
        v
[Advisory Output + Citations + Human-in-the-Loop Approval Gate]
```

---

## 4. Repository Structure

```text
ThreatRAG/
├── agents/                  # 4 logical agents, task facades, and ThreatRAGOrchestrator
├── api/                     # FastAPI REST backend (/health, /api/threats/identify, /api/incidents/search, /api/recommend, /api/evaluation/*)
├── app/                     # Streamlit multi-page UI (app/dashboard.py + app/pages/0..8)
├── artifacts/               # Prebuilt ChromaDB index, BM25 index, LightGBM classifier, scaler, feature names
├── data/
│   ├── evaluation/          # 50-question AI506 benchmark suite & sample demo queries
│   ├── manifests/           # SHA-256 dataset provenance manifests
│   ├── processed/           # 1,074 knowledge chunks, ATT&CK techniques, KEV records, flow samples
│   ├── raw/                 # Public source JSONs (CISA KEV, historical incidents)
│   └── splits/              # Stratified train (18k), validation (6k), and test (6k) NetFlow CSVs
├── evaluation/              # Retrieval, generation, agent, and ablation evaluation modules
├── models/                  # Training, Platt/Isotonic calibration, and inference modules
├── notebooks/               # ThreatRAG_Research_and_Evaluation.ipynb
├── rag/                     # Conventional Single-Agent baseline + hybrid retrieval, reranker, validator, ingestion
├── report/
│   ├── Group3_Report.pdf    # Official IEEE Technical Report (PDF)
│   └── source/              # LaTeX source (main.tex, references.bib, figures/)
├── reports/                 # Evaluation CSVs, figures, and benchmark summaries used by the app & API
├── research/                # Base paper analysis, mapping, literature review, dataset docs, BibTeX
├── scripts/                 # Dataset download, preprocessing, indexing, and benchmark runners
├── slides/
│   ├── Group3_Slides.pdf    # 18-slide Final Demonstration Presentation (PDF)
│   └── Group3_Slides.pptx   # 18-slide Final Demonstration Presentation (PPTX)
├── tests/                   # Pytest unit and integration tests
├── Dockerfile               # Container build definition
├── docker-compose.yml       # FastAPI + Streamlit multi-service compose file
├── requirements.txt         # Python dependencies
├── streamlit_app.py         # Streamlit Cloud entrypoint
└── README.md
```

---

## 5. Corpus & Dataset Access Instructions

The processed knowledge base (**1,074 chunks** from **718 MITRE ATT&CK Enterprise techniques**, **1,790 CISA KEV entries**, and curated historical incidents) and stratified **30,000-flow CIC-IDS2017 subset** (`18,000 train / 6,000 validation / 6,000 test`, 78 features) are already included under `data/processed/`, `data/splits/`, and `artifacts/` so the application runs immediately without manual downloads.

To re-download raw public datasets and rebuild the indices and classifier from scratch:
```bash
python scripts/download_datasets.py
python scripts/prepare_data.py
python scripts/build_index.py
python models/train.py
```

---

## 6. Setup, Configuration & Execution Instructions

### A. Local Environment Setup
```bash
git clone https://github.com/ahsitab/CSE506_AIML507_Group_03_ThreatRAG.git
cd CSE506_AIML507_Group_03_ThreatRAG

python -m venv venv
# Windows:
.\venv\Scripts\activate
# Linux / macOS:
source venv/bin/activate

pip install --upgrade pip
pip install -r requirements.txt
```

### B. Configuration Example
Copy `.env.example` to `.env` (optional; ThreatRAG runs deterministically on CPU with local models when API keys are blank):
```env
FASTAPI_PORT=8000
STREAMLIT_PORT=8501
CHROMA_PERSIST_DIR=./artifacts/chroma_db
BM25_INDEX_PATH=./artifacts/bm25_index.pkl
MODEL_PATH=./artifacts/threat_classifier.joblib
SCALER_PATH=./artifacts/flow_scaler.joblib
EMBEDDING_MODEL_NAME=sentence-transformers/all-MiniLM-L6-v2
RERANKER_MODEL_NAME=cross-encoder/ms-marco-MiniLM-L-6-v2
ENFORCE_HUMAN_APPROVAL=true
```

### C. Run the Application
- **Live Hosted App:** [https://threatraga507.streamlit.app/](https://threatraga507.streamlit.app/)
- **Local Streamlit Dashboard:**
  ```bash
  streamlit run streamlit_app.py
  # Or: streamlit run app/dashboard.py
  # Opens at http://localhost:8501
  ```
- **Local FastAPI REST API:**
  ```bash
  uvicorn api.main:app --host 127.0.0.1 --port 8000 --reload
  # Swagger docs at http://127.0.0.1:8000/docs
  ```
- **Docker Compose (API + Dashboard):**
  ```bash
  docker compose up --build -d
  ```

---

## 7. Sample Inputs & Expected Outputs

Curated test inputs are provided in [data/evaluation/demo_queries.json](data/evaluation/demo_queries.json).

### Example 1 — Network Flow + Query (`POST /api/threats/identify`)
**Input:**
```json
{
  "query": "High-volume ingress packet spike detected targeting web gateway on port 80.",
  "telemetry": {
    "Destination_Port": 80.0,
    "Flow_Duration": 8500.0,
    "Total_Fwd_Packets": 240.0,
    "Total_Backward_Packets": 4.0,
    "Flow_Bytes_s": 950000.0,
    "Flow_Packets_s": 85000.0,
    "Packet_Length_Mean": 18.5
  }
}
```
**Expected Output Behavior:**
- Classifier predicts `DDoS / Denial of Service` with Platt-calibrated confidence and salient feature z-scores.
- Retrieval & Reasoning map behavior to `T1498` / `T1498.001` with bracketed chunk citations and separated empirical facts vs. hypotheses.
- Defensive recommendations remain advisory and require explicit human analyst approval.

### Example 2 — Insufficient-Evidence Abstention (`TID-014`)
**Input:** `"Anomalous quantum tachyon modulation detected across local Ethernet switch ports."`  
**Expected Output Behavior:** Retrieval returns low-similarity passages; the Evidence Verification Specialist flags `INSUFFICIENT_EVIDENCE`, triggers bounded re-retrieval, and emits a qualified uncertainty warning instead of fabricating exploits.

---

## 8. Evaluation Instructions & Measured Results

### How to Run Evaluations
```bash
# 50-question head-to-head comparison: Conventional Single-Agent RAG vs. Multi-Agent ThreatRAG
python scripts/run_ai506_experiments.py

# Component retrieval, generation, and ablation benchmarks
python scripts/run_experiments.py
```

### Summary of Measured Results
All detailed per-question and per-stream outputs are saved in [reports/ai506_baseline_comparison.csv](reports/ai506_baseline_comparison.csv), [reports/ai506_evaluation_results.md](reports/ai506_evaluation_results.md), [reports/tables/](reports/tables/), and critically analyzed in [report/Group3_Report.pdf](report/Group3_Report.pdf).

1. **50-Question AI506 Benchmark (`reports/ai506_baseline_comparison.csv`, $N = 50$):**

| Metric | Conventional Single-Agent RAG | Multi-Agent ThreatRAG |
| :--- | :---: | :---: |
| **Passing Answers ($\ge 0.70$)** | `0 / 50 (0.0%)` | **`6 / 50 (12.0%)`** |
| **Mean Correctness Score (0–1)** | `0.1108` | **`0.3424`** (`+209.0%` relative) |
| **Mean Faithfulness Score (0–1)** | `0.7958` | **`0.8000`** |
| **Citation Precision Field** | `50.0%` | `100.0%` *(constant exported field)* |
| **Mean Latency (seconds)** | `0.0281 s` | `3.5594 s` (`39/50` triggered feedback) |
| **Mean Tokens / Cost (`ai506_evaluation_results.md`)** | `1,519` tokens (`$0.000340`) | `2,255` tokens (`$0.000631`) |

2. **Retrieval Benchmark (`reports/tables/retrieval_benchmark.csv`, $N = 10$ queries):**
   - `E2` Dense Only: `Recall@5 = 1.00`, `Precision@5 = 0.30`, `nDCG@5 = 0.5933`
   - `E3` Dense + BM25: `Recall@5 = 1.00`, `Precision@5 = 0.34`, `nDCG@5 = 0.6484`
   - `E4` Hybrid + Cross-Encoder: `Recall@5 = 1.00`, `Precision@5 = 0.42`, **`nDCG@5 = 0.7243`** (`+22.1%` vs. `E2`)
   - `E5` Adaptive Hybrid: `Recall@5 = 1.00`, `Precision@5 = 0.38`, `nDCG@5 = 0.6774`

3. **Flow Classification & Calibration (`reports/tables/classification_results.csv`, $N = 6,000$ holdout):**
   - LightGBM (Raw): `Accuracy = 0.9997`, `FPR = 0.0000`, `ECE = 0.0037`
   - LightGBM (Platt Scaling): `Accuracy = 0.9998`, `FPR = 0.0000`, `ECE = 0.0005`
   - LightGBM (Isotonic): `Accuracy = 0.9998`, `FPR = 0.0000`, `ECE = 0.0003`

4. **5-Case Operational Agent Trace (`reports/tables/agent_performance.csv`):**
   - Mean latency `6.536 s`, mean tokens `3,120`, estimated mean cost `$0.000761` per call across 3 valid incidents, 1 injection input, and 1 insufficient-evidence input.

5. **Documented Limitations (see [report/Group3_Report.pdf](report/Group3_Report.pdf)):**
   - Only `6/50` (`12.0%`) multi-agent answers pass the strict `0.70` threshold; `E4` outperforms adaptive `E5` on the 10-query retrieval set.
   - An earlier saved notebook execution reported conflicting LightGBM results compared with the later `classification_results.csv` export, and constant per-question citation fields require independent claim-level entailment auditing.

---

## 9. Defensive Safety & Governance

ThreatRAG is strictly defensive and advisory. It contains no offensive payloads or automated firewall modification hooks, sanitizes prompt-injection directives at input, and requires explicit human analyst authorization before any remediation recommendation is enacted.
