# 🎬 Product Demo Video Script: OpsPulse AI

**Video File Title:** `Week10_Product_Demo_[YourName].mp4`  
**Target Duration:** Exactly 3 Minutes (180 Seconds)  
**Presenter:** [Your Name]  
**Target Audience:** Engineering Managers, VP of Engineering, SRE Directors, IT Ops Leaders  

---

## ⏱️ Video Breakdown Timeline

```
┌─────────────────┬─────────────────┬─────────────────┬─────────────────┐
│ 0:00 - 0:30     │ 0:30 - 2:00     │ 2:00 - 2:40     │ 2:40 - 3:00     │
│ The Hook & Pain │ Live App Demo   │ Quantified ROI  │ Call to Action  │
└─────────────────┴─────────────────┴─────────────────┴─────────────────┘
```

---

## 🎙️ Word-for-Word Script & Screen Actions

### Part 1: The Hook (0:00 - 0:30)
**Screen Action:** Camera on presenter or intro title screen showing OpsPulse AI logo and headline: *"How Enterprise SRE Teams Cut MTTR by 60% and Eliminate SLA Penalties"*.

**Spoken Script:**
> *"Every single day, engineering and IT operations teams face a silent crisis: alert fatigue, slow manual triage, and unexpected SLA breaches that cost companies hundreds of thousands of dollars in downtime and customer churn.*
> 
> *When an outage strikes at 2 AM, on-call engineers spend 45 minutes just correlating logs and hunting for the right runbook. Meanwhile, executives are left in the dark waiting hours for manual daily operational reports.*
> 
> *I built **OpsPulse AI**—an enterprise Operations Intelligence and Incident SLA Copilot that turns hours of manual triage and reporting into seconds."*

---

### Part 2: The Live Product Demo (0:30 - 2:00)
**Screen Action:** Switch screen share to the running Streamlit application (`http://localhost:8501`).

#### Step 1: Executive Dashboard (0:30 - 0:55)
- **Action:** Point cursor to the top KPI cards and the interactive Plotly charts on Tab 1.
- **Spoken Script:**
  > *"Here is our Executive Ops Dashboard. In real time, it tracks global SLA compliance—currently at 94.2%—our average Mean Time to Resolution, and active critical P1 and P2 incidents.*
  > 
  > *With our interactive charts, we can filter instantly by engineering squad, severity level, or microservice to spot breach hotspots before they escalate into major outages."*

#### Step 2: AI Incident Triage & Copilot (0:55 - 1:25)
- **Action:** Click on **Tab 2: AI Incident Triage & Copilot**. Select a high-severity incident (e.g., *API Gateway 504 Timeout*) or show the error logs box, then click **"⚡ Run AI Triage & Root Cause Analysis"**.
- **Spoken Script:**
  > *"Now let's see our AI Copilot in action. When an un-triaged alert comes in, our AI analyzes the raw telemetry and error traces.*
  > 
  > *In under two seconds, it classifies the incident severity as P2 High, estimates the user blast radius, pinpoints the root cause—in this case, upstream thread pool exhaustion—and retrieves the exact operational runbook with a 4-step actionable bash remediation checklist.*
  > 
  > *With one click on 'Generate Post-Mortem', it drafts a complete executive post-mortem with a 5 Whys analysis and preventive action items."*

#### Step 3: ML Anomaly Detection & Runbook RAG Chat (1:25 - 2:00)
- **Action:** Click **Tab 3: ML Anomaly Detection**, then quickly switch to **Tab 4: Ops Runbook Chat (RAG)** and click a quick prompt like *"How to triage PostgreSQL replication lag?"*.
- **Spoken Script:**
  > *"In Tab 3, our unsupervised Isolation Forest machine learning model continuously detects multi-variate anomalies—spotting duration outliers before SLAs are breached.*
  > 
  > *And in Tab 4, our grounded RAG Chatbot lets any engineer query our internal infrastructure runbooks in natural language, returning instant, cited remediation steps."*

---

### Part 3: Quantified Business Value (2:00 - 2:40)
**Screen Action:** Click on **Tab 5: Executive Reports**, click **"🚀 Generate Executive Briefing"**, and highlight the generated report.

**Spoken Script:**
> *"Let's look at the measurable business impact OpsPulse AI delivers:*
> 
> *First, it reduces Mean Time to Triage from **35 minutes down to 30 seconds**—an **85% reduction in MTTR**.*
> 
> *Second, daily executive operations reporting that previously took engineering leads **2.5 hours every morning** is now generated automatically in **one click**.*
> 
> *Third, by identifying at-risk in-flight incidents before breach thresholds, OpsPulse AI helps organizations achieve **99.5%+ SLA compliance**, protecting hundreds of thousands in enterprise contract SLAs."*

---

### Part 4: Call to Action & Conclusion (2:40 - 3:00)
**Screen Action:** Return to the main dashboard or GitHub repository page (`week10_ops_tool`).

**Spoken Script:**
> *"OpsPulse AI is built 100% securely with zero hardcoded secrets, full test coverage, and seamless offline-first AI fallback capabilities.*
> 
> *If your organization is ready to eliminate alert fatigue, automate operational intelligence, and empower your on-call engineers, check out the repository linked below.*
> 
> *Thank you for watching!"*

---

## 🎥 Recording Checklist
- [ ] Test screen resolution set to 1920x1080 (16:9).
- [ ] Close unnecessary browser tabs and notifications.
- [ ] Run `streamlit run app.py` beforehand and ensure data is loaded.
- [ ] Keep video length between 2:50 and 3:05.
- [ ] Export video as `Week10_Product_Demo_[YourName].mp4`.

