# PROMPTS.md - Vibe Coding Workflow & Prompt Engineering Log

This document records the exact prompt engineering lifecycle, iterative refinements, and AI assistant interactions used to architect, code, secure, test, and document **OpsPulse AI** (`week10_ops_tool`).

---

## 🏗️ Phase 1: Architecture & Technical Planning

### Prompt 1.1: System Architecture & Requirements Breakdown
```markdown
You are an expert Principal Site Reliability Engineer (SRE) and AI System Architect.
I need to build an enterprise-grade Operations Intelligence & Incident SLA Copilot tool ("OpsPulse AI") in Python and Streamlit for my Week 10 Operational Tooling assignment.

Requirements:
1. Interactive Executive Dashboard with real-time Ops KPIs (SLA compliance rate, MTTR, ticket volume, active incident severity matrix).
2. AI-assisted Incident Triage Copilot that classifies severity, predicts blast radius, detects root causes from logs, and provides step-by-step remediation runbooks.
3. ML-based Anomaly Detection (using Isolation Forest / statistical methods) to flag abnormal MTTR spikes and in-flight SLA breach risks.
4. Grounded RAG Chatbot allowing on-call engineers to query operational runbooks (e.g., PostgreSQL failover, API gateway latency, SSO outage, Stripe webhooks).
5. Automated 1-Click Executive Daily Briefing Generator (exporting formatted Markdown and CSV metrics).
6. Security: 100% secret-safe (.env.example, no hardcoded API keys, graceful offline heuristic fallback if no LLM key is provided).
7. Automated unit testing with pytest.

Design a clean, modular project directory structure separating config, data generation, analytics, AI copilot, RAG knowledge base, report generation, and tests.
```

**Outcome & AI Reasoning:**
- Designed modular architecture with `src/config.py`, `src/data_generator.py`, `src/analytics.py`, `src/ai_copilot.py`, `src/rag_engine.py`, `src/report_generator.py`, and `app.py`.
- Established a dual-mode AI engine (Live LLM with fallback to smart local heuristic AI) to guarantee 100% offline functionality without breaking when keys are missing.

---

## 📊 Phase 2: Data Modeling, Analytics & ML Anomaly Detection

### Prompt 2.1: Enterprise Synthetic Incident Data Generation
```markdown
Write a Python module `src/data_generator.py` that generates a realistic historical operational incident dataset with:
- Incident IDs (INC-1001, etc.), realistic outage titles, microservices (API Gateway, Auth & SSO, PostgreSQL DB, Redis, etc.), severities (P1-Critical to P4-Low).
- Timestamps spanning 30 days, resolution durations, SLA target thresholds, SLA breach statuses, affected user counts, root cause summaries, and assigned engineers.
- Realistic probabilistic distributions (P3/P4 more frequent than P1; 15-20% breach rate for realistic operations).
- Include utility `ensure_sample_data_file()` to generate and cache `data/sample_incidents.csv`.
```

### Prompt 2.2: SRE Analytics & Scikit-Learn Isolation Forest Anomaly Detection
```markdown
Write `src/analytics.py` implementing:
1. `calculate_kpis(df)`: Total incidents, open backlog, critical P1/P2 count, global SLA compliance %, overall MTTR, affected users.
2. `calculate_mttr_by_severity(df)` and `calculate_service_breakdown(df)` for executive reporting.
3. `detect_operational_anomalies(df, contamination)`: Unsupervised Isolation Forest model on duration_minutes and affected_users to flag statistical and operational outliers with human-readable explanations.
4. `get_at_risk_active_incidents(df)`: Calculates live elapsed time against SLA budget and flags imminent breach risks.
```

---

## 🤖 Phase 3: AI Copilot & Grounded Runbook RAG Engine

### Prompt 3.1: Dual-Mode AI Triage & Post-Mortem Generator
```markdown
Write `src/ai_copilot.py` implementing the `AICopilot` class:
- Inputs: Incident title, impacted service, raw error logs / stack trace, affected user count.
- Outputs: Recommended severity, target SLA budget, blast radius score (0-100), root cause hypothesis, matching runbook path, and a 4-step actionable bash/CLI remediation checklist.
- Support both live OpenAI/Gemini API calls AND a robust, rule-based heuristic inference engine when no API key is provided in `.env`.
- Implement `generate_post_mortem(...)` producing an executive post-mortem with 5 Whys Root Cause, Chronological Timeline, and 4 Preventive Action Items with owners.
```

### Prompt 3.2: Operational Runbook Knowledge Base & RAG Chatbot
```markdown
Create operational runbooks in `data/runbooks/` for:
1. `database_failover.md` (PostgreSQL replication lag, connection pool exhaustion, failover procedures)
2. `api_gateway_latency.md` (504 gateway timeout, microservice thread saturation, circuit breaking)
3. `auth_service_outage.md` (JWKS certificate rotation, SSO SAML failures, pod restarts)
4. `payment_gateway_timeout.md` (Stripe rate limits, dead-letter queue replays, gateway fallback)

Then write `src/rag_engine.py` with `RunbookRAGEngine` to index markdown files, perform keyword/semantic ranking, and synthesize grounded operational answers with source citations.
```

---

## 💻 Phase 4: Streamlit UI/UX & Interactive Dashboard

### Prompt 4.1: Streamlit Frontend Assembly
```markdown
Write `app.py` for Streamlit with a modern UI:
- Custom CSS styling for metric cards, status badges, and clean typography.
- Sidebar with data source switcher (Default Dataset, Fresh Synthetic Generator, or CSV Upload), global filters (Team, Severity, Status), and AI Engine Status badge.
- 5 Organized Tabs:
  1. Executive Dashboard: Top KPI cards, Plotly trend bar chart, severity donut chart, service breach heatmap, MTTR vs Target chart, and CSV export.
  2. AI Incident Triage & Copilot: Incident selector or manual log entry, 1-click AI triage, blast radius gauge, remediation checklist, and post-mortem generator.
  3. ML Anomaly Detection: Sensitivity slider, Isolation Forest scatter plot, detected anomalies log, and live at-risk SLA predictor.
  4. Ops Runbook Chat (RAG): Interactive chat message UI with quick prompt shortcuts and grounded document citations.
  5. Executive Reports: 1-Click Executive Daily Ops Briefing with Markdown preview and downloadable .md / .csv files.
```

---

## 🔒 Phase 5: Security Hardening & Unit Testing

### Prompt 5.1: Secrets Management & Environment Security
```markdown
Audit the codebase for secrets and best practices:
1. Create `.env.example` with clear placeholders and documentation for `APP_ENV`, `SLA_*_MINUTES`, `OPENAI_API_KEY`, and `DEFAULT_AI_MODEL`.
2. Create `.gitignore` ignoring `.env`, `__pycache__`, `.pytest_cache/`, `*.mp4`, and virtual environments.
3. Ensure all environment variables in `src/config.py` have safe fallbacks and never log or leak sensitive credentials.
```

### Prompt 5.2: Comprehensive Unit Test Suite
```markdown
Write complete unit tests using `pytest` in `tests/`:
- `test_analytics.py`: Test KPI calculation, empty dataframe edge cases, MTTR grouping, service breakdown, Isolation Forest anomaly detection, and at-risk SLA tracking.
- `test_data_generator.py`: Verify generated dataframe columns, data types, and file creation.
- `test_ai_copilot.py`: Test triage heuristics and post-mortem generation.
- `test_rag_and_reports.py`: Test document retrieval, query answering, and executive report markdown generation.
```

---

## 📈 Vibe Coding Reflection & Prompt Insights

| Workflow Stage | Initial Challenge | Prompt Refinement Strategy | Key Lesson Learned |
| :--- | :--- | :--- | :--- |
| **Architecture** | Risk of app failing if grader has no paid OpenAI API key | Prompted for dual-mode architecture: live LLM + intelligent offline heuristic fallback | Always design AI tools to be resilient against missing keys and network failures. |
| **Data & ML** | Static dummy data didn't capture realistic operational complexity | Prompted for multi-factor synthetic generator with realistic SLA breaches and blast radii | Rich, realistic synthetic data dramatically elevates demo impact and test robustness. |
| **UI/UX** | Cluttered dashboard tabs | Prompted for tabbed layout with executive KPI cards and Plotly chart maps | Separating executive metrics from deep triage keeps the UX intuitive and presentation-ready. |

