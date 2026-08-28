# ⚡ OpsPulse AI: Enterprise Operations Intelligence & SLA Copilot

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.35%2B-FF4B4B.svg)](https://streamlit.io/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.3%2B-orange.svg)](https://scikit-learn.org/)
[![Plotly](https://img.shields.io/badge/Plotly-Interactive-brightgreen.svg)](https://plotly.com/)
[![Tests](https://img.shields.io/badge/Pytest-13%20Passing-success.svg)](https://pytest.org/)
[![Security](https://img.shields.io/badge/Security-No%20Secrets%20Exposed-green.svg)](#-security--best-practices)

**OpsPulse AI** is an AI-powered Site Reliability Engineering (SRE) and Operations Intelligence dashboard designed to eliminate alert fatigue, automate incident triage, detect operational anomalies, and generate executive daily briefings in seconds.

Built using an end-to-end **Vibe Coding** methodology for the **Week 10 Operational Tooling Assignment**.

---

## 🌟 Key Features

### 1. 📊 Executive Operations Dashboard
- **Real-Time KPI Cards:** Tracks Global SLA Compliance Rate, Mean Time to Resolution (MTTR), Total Incidents, In-flight Critical P1/P2 tickets, and Customer Blast Radius.
- **Interactive Plotly Visualizations:**
  - Daily Incident Volume & SLA Compliance Trends.
  - Incident Severity Breakdown (Donut Chart).
  - Microservice Frequency & SLA Breach Heatmap.
  - MTTR vs Target SLA Benchmarking.
- **Dynamic Filtering:** Instant slice-and-dice by Engineering Team, Severity Level, and Status.
- **Export Capabilities:** 1-click export of filtered records to CSV.

### 2. 🤖 AI Incident Triage & Automated Post-Mortem Copilot
- **Log & Stack Trace Ingestion:** Analyzes raw error logs and alert telemetry.
- **Automated Severity & SLA Mapping:** Classifies incidents (P1 to P4) and assigns target SLA resolution budgets.
- **Blast Radius Scoring:** Calculates impact scores on a 0–100 scale.
- **Remediation Action Plan:** Produces step-by-step CLI/Bash troubleshooting commands and links relevant runbooks.
- **1-Click Executive Post-Mortem:** Generates a formatted markdown incident post-mortem with a 5 Whys Root Cause analysis and preventive action items.

### 3. 🔍 ML Operational Anomaly Detection & SLA Predictor
- **Isolation Forest Model:** Unsupervised machine learning identifies multivariate outliers across incident duration and affected users.
- **Sensitivity Controls:** Dynamic contamination slider to adjust anomaly thresholds.
- **Live SLA Breach Predictor:** Real-time monitoring of in-flight active tickets showing SLA budget consumption % and flagging imminent breach risks.

### 4. 💬 Grounded Ops Runbook Assistant (RAG Chatbot)
- **Document Indexing:** Indexes internal markdown operational runbooks (PostgreSQL failover, API gateway latency, SSO/Auth outages, Stripe webhook retries).
- **Grounded Q&A:** Delivers accurate answers with direct source citations, eliminating hallucination risks.

### 5. 📑 1-Click Executive Daily Ops Briefing Generator
- Automatically compiles daily operational metrics, breach hotspots, severity MTTR benchmarks, and C-level action recommendations into downloadable `.md` and `.csv` reports.

---

## 🏗️ Architecture & Project Structure

```
week10_ops_tool/
├── .env.example               # Secure template for environment variables
├── .gitignore                  # Git ignore rules for Python, caches, secrets
├── README.md                   # Complete system documentation
├── PROMPTS.md                  # Comprehensive Vibe Coding prompt history
├── DEMO_SCRIPT.md              # Timed 3-minute video presentation script
├── VIDEO_RECORDING_GUIDE.md    # Instructions for recording Week10_Product_Demo_[YourName].mp4
├── LINKEDIN_POST.md            # Text draft for LinkedIn announcement
├── capstone_week10_update.md   # Part C Capstone integration submission
├── requirements.txt            # Python dependencies
├── app.py                      # Main Streamlit application
├── src/
│   ├── __init__.py
│   ├── config.py              # Configuration manager & SLA constants
│   ├── data_generator.py      # Enterprise synthetic incident generator
│   ├── analytics.py           # SRE KPIs, MTTR logic, ML Isolation Forest
│   ├── ai_copilot.py          # AI Triage & Post-Mortem engine (Dual-Mode)
│   ├── rag_engine.py          # Grounded operational runbook RAG search
│   └── report_generator.py    # Automated executive briefing compiler
├── data/
│   ├── sample_incidents.csv   # Pre-populated enterprise ops dataset
│   └── runbooks/              # SRE markdown knowledge base
│       ├── database_failover.md
│       ├── api_gateway_latency.md
│       ├── auth_service_outage.md
│       └── payment_gateway_timeout.md
└── tests/
    ├── __init__.py
    ├── test_analytics.py      # KPI, SLA, and anomaly detection tests
    ├── test_data_generator.py # Synthetic data validation tests
    ├── test_ai_copilot.py     # AI triage and post-mortem tests
    └── test_rag_and_reports.py# RAG search and report generator tests
```

---

## 🚀 Quickstart Guide

### 1. Clone the Repository
```bash
git clone https://github.com/CarsonSila/week10_ops_tool.git
cd week10_ops_tool
```

### 2. Set Up Virtual Environment & Dependencies
```bash
python -m venv venv
# On Windows:
.\venv\Scripts\activate
# On macOS/Linux:
# source venv/bin/activate

pip install -r requirements.txt
```

### 3. Configure Environment Variables
Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```
*(Optional: Add your `OPENAI_API_KEY` to enable live GPT-4o LLM responses. If omitted, OpsPulse AI automatically runs in its intelligent offline heuristic mode!)*

### 4. Launch the Streamlit Application
```bash
streamlit run app.py
```
Open your browser at `http://localhost:8501`.

### 5. Run Automated Tests
```bash
python -m pytest -v
```

---

## 🔒 Security & Best Practices

- **Zero Hardcoded Secrets:** All configurations, API keys, and thresholds are loaded via `src/config.py` using `python-dotenv`.
- **Offline-First Resilience:** The tool does NOT require a paid API key to function. If no LLM key is provided, the built-in intelligent heuristic engine takes over seamlessly with zero crashes.
- **Version Control Safety:** `.env` and all temporary files are protected under `.gitignore`.
- **Modular SRE Architecture:** Decoupled business logic, data modeling, ML pipelines, and UI presentation layers.

---

## 📋 Assignment Deliverables Checklist

| Requirement | Artifact / File | Status |
| :--- | :--- | :--- |
| **Part A: Functional Tool** | [`app.py`](file:///c:/Users/user/Desktop/Data%20analystics/week10_ops_tool/app.py) & [`src/`](file:///c:/Users/user/Desktop/Data%20analystics/week10_ops_tool/src) | ✅ Complete & Tested |
| **Part A: Prompt Documentation** | [`PROMPTS.md`](file:///c:/Users/user/Desktop/Data%20analystics/week10_ops_tool/PROMPTS.md) | ✅ Complete |
| **Part A: Security & .env** | [`.env.example`](file:///c:/Users/user/Desktop/Data%20analystics/week10_ops_tool/.env.example) & [`.gitignore`](file:///c:/Users/user/Desktop/Data%20analystics/week10_ops_tool/.gitignore) | ✅ Complete |
| **Part B: Video Demo Script** | [`DEMO_SCRIPT.md`](file:///c:/Users/user/Desktop/Data%20analystics/week10_ops_tool/DEMO_SCRIPT.md) | ✅ Complete (3-min timed) |
| **Part B: Video Recording Guide** | [`VIDEO_RECORDING_GUIDE.md`](file:///c:/Users/user/Desktop/Data%20analystics/week10_ops_tool/VIDEO_RECORDING_GUIDE.md) | ✅ Complete |
| **Part B: LinkedIn Draft Post** | [`LINKEDIN_POST.md`](file:///c:/Users/user/Desktop/Data%20analystics/week10_ops_tool/LINKEDIN_POST.md) | ✅ Complete |
| **Part C: Capstone Update** | [`capstone_week10_update.md`](file:///c:/Users/user/Desktop/Data%20analystics/week10_ops_tool/capstone_week10_update.md) | ✅ Complete (All 3 Qs) |
| **Automated Test Suite** | [`tests/`](file:///c:/Users/user/Desktop/Data%20analystics/week10_ops_tool/tests) | ✅ 13/13 Passing |

---

## 👥 Author & License
- **Author:** Carson Sila
- **License:** MIT License

