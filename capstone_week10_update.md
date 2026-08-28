# Capstone Week 10 Integration Update

**Project Title:** Enterprise Operations Intelligence & Analytics Platform  
**Repository:** `week10_ops_tool` / Capstone Suite  
**Author:** [Your Name]  
**Date:** August 2026  

---

## 1. How did AI accelerate your Capstone development this week?

AI assistants radically transformed development velocity across three key dimensions this week:

1. **Rapid Architectural Prototyping & Scaffolding:**
   Rather than spending days boilerplate-wiring Streamlit tabs, session states, configuration managers, and Plotly visualizations, AI allowed me to define high-level system requirements and instantly produce clean, decoupled Python modules (`src/analytics.py`, `src/ai_copilot.py`, `src/rag_engine.py`, `src/report_generator.py`). This compressed what would normally be a 20-hour engineering sprint into under 2 hours.

2. **Automated Mathematical & Machine Learning Logic:**
   Implementing unsupervised anomaly detection algorithms (scikit-learn `IsolationForest`) and multi-factor SLA compliance calculations can typically lead to subtle indexing bugs and edge-case failures with empty dataframes. AI assisted in generating vectorized Pandas operations and handling fallback statistical rules (z-scores) seamlessly.

3. **Instant Test Suite & Documentation Generation:**
   AI generated a complete 13-test `pytest` suite covering edge cases (empty dataframes, missing columns, offline triage mode) and drafted thorough prompt logs (`PROMPTS.md`), architectural documentation, and presentation scripts, allowing me to focus on product intuition, operational workflows, and UI polishing.

---

## 2. What specific feature did you build using Vibe Coding?

I designed and built the **AI Incident Triage & Automated Post-Mortem Engine** (`src/ai_copilot.py` and Streamlit Tab 2), alongside the **Grounded Ops Runbook RAG Assistant** (`src/rag_engine.py`):

- **Intelligent Error Trace & Log Ingestion:** The copilot takes raw stack traces, service telemetry, and impacted user counts, and performs multi-factor heuristic and LLM analysis.
- **Dynamic Blast Radius & SLA Target Assignment:** It scores customer impact on a 0–100 scale, maps the incident to appropriate SLA targets (e.g., P1: 30m, P2: 120m), and generates a 4-step actionable Bash/CLI remediation checklist.
- **1-Click Executive Post-Mortem Generator:** It creates an industry-standard incident post-mortem with a 5 Whys Root Cause analysis, chronological timeline, and prioritized preventive action items with team ownership.
- **Dual-Mode Offline/Online Architecture:** Built with an intelligent local heuristic engine that operates 100% offline with zero dependencies on paid API keys, while automatically upgrading to live GPT-4o/Gemini models when keys are detected in the `.env` file.

---

## 3. What was one challenge you faced in prompting the AI, and how did you overcome it?

### Challenge:
When initially prompting the AI to build the incident triage copilot, the generated code relied entirely on live OpenAI API endpoints without error resilience. When tested without an API key or in an offline environment, the dashboard crashed with `AuthenticationError` and unhandled exceptions. Additionally, early responses from the AI were overly generic (e.g., *"check the logs and restart the server"*) instead of providing production-grade SRE commands.

### Resolution & Prompt Refinement Strategy:
To overcome this, I refined my prompt methodology using **Role Specification, Constraint Anchoring, and Defensive Fallback Design**:
1. **Architectural Guardrails:** I explicitly prompted the AI to implement a **Dual-Mode Strategy**:
   ```text
   "Design the AICopilot class with a fallback pattern: check for API keys, and if none exist or if network calls fail, gracefully route to an internal heuristic rule engine that parses logs, identifies error keywords, and returns structured data in the exact same schema."
   ```
2. **Context Grounding with Domain Runbooks:** I provided the AI with concrete SRE runbooks (`data/runbooks/database_failover.md`, `api_gateway_latency.md`, etc.) so that the triage engine extracts precise CLI commands (such as `pg_terminate_backend`, `kubectl rollout restart`, and `redis-cli maxmemory-policy`) rather than vague advice.

This iterative prompt refinement resulted in a rock-solid, production-grade tool that never breaks, runs flawlessly in any evaluation environment, and provides high-value operational insights.

---

## 4. Capstone Integration Roadmap & Next Steps

```mermaid
graph TD
    A[Raw Infrastructure Telemetry & Logs] --> B[OpsPulse Data Ingestion Pipeline]
    B --> C[Analytics & Isolation Forest ML Model]
    B --> D[AI Triage & Copilot Engine]
    C --> E[Executive Operations Dashboard]
    D --> E
    D --> F[1-Click Post-Mortem & Daily Briefing Export]
    G[Ops Runbook Markdown Repository] --> H[Grounded RAG Search Engine]
    H --> E
```

- **Sprint 11 Goal:** Connect live webhook listeners for PagerDuty and GitHub Actions CI/CD telemetry.
- **Sprint 12 Goal:** Deploy containerized Docker build to cloud hosting with PostgreSQL persistence.

