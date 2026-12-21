# JAIN (Deemed-to-be University)
**Distributed Computing (25MTCSEDE52), M.Tech Cybersecurity, Semester I**

## PROJECT REPORT

| Field | Details |
| :--- | :--- |
| **Project title** | Hybrid Cloud Cost and Placement Advisor |
| **Student name(s) and USN** | [Enter Student Name(s) and USN] |
| **Course Faculty** | Pallavi Pandey |
| **Code link (GitHub)** | [Enter GitHub Repository Link] |
| **Date** | 21 December 2026 |

---

### 1. Problem Statement and Objectives
*What problem does the project solve, and what did you set out to build?*

Organisations deploying distributed applications must choose among four cloud deployment models: Public, Private, Hybrid, and Community Cloud. Decisions based purely on hourly compute prices frequently cause cost overruns, compliance violations (PCI-DSS, HIPAA, SOX, GDPR), latency issues, or over-provisioned hardware. We set out to build the **Hybrid Cloud Cost and Placement Advisor** — an interactive Python and Streamlit tool that evaluates workload requirements, calculates costs from an editable `config/pricing.json`, enforces compliance and residency gates, compares all four cloud models, displays break-even and utilisation sensitivity charts, and exports downloadable Markdown/PDF reports.

---

### 2. Concepts and Tools Used
*Distributed Computing concepts, programming language and software used.*

- **Distributed Computing Concepts:** Public, Private, Hybrid, and Community cloud models; elasticity vs. peak+buffer provisioning; CAPEX amortisation and OPEX; hybrid cloud bursting; network egress; break-even utilisation analysis; data classification, residency, and regulatory compliance gates.
- **Language & Software:** Python 3.10, Streamlit 1.65, Pandas 2.3, Plotly 7.2, Matplotlib 3.10, fpdf2 2.8, JSON, and `unittest`.

---

### 3. System Design
*Architecture diagram with a short explanation.*

See `Figure 1` in `JAIN_Project_Report.pdf`. The system follows a four-layer pipeline:
1. **Input Layer:** `data/sample_workloads.csv`, manual workload form, CSV upload, and `config/pricing.json`.
2. **Validation Layer (`src/data_loader.py`):** Verifies required columns, value bounds (`peak >= avg`), allowed categories, and that weights total 100%.
3. **Core Engine Layer (`src/cost_calculator.py` -> `src/scoring_engine.py`):** Calculates real monthly/lifetime costs first, then feeds them into the weighted rule-based scoring and compliance gate engine.
4. **Presentation & Export Layer (`app.py`, `src/charts.py`, `src/report_generator.py`):** 6-section Streamlit dashboard, 5 interactive Plotly charts, and downloadable `.md` / `.pdf` reports.

---

### 4. Implementation
*Main modules and the steps to run the project.*

- `src/data_loader.py`: CSV and `pricing.json` loading & validation.
- `src/cost_calculator.py`: Public (On-Demand, 1-Yr/3-Yr Reserved), Private (CAPEX+OPEX), Hybrid (base + burst), Community (shared consortium), and break-even sweep.
- `src/scoring_engine.py`: Compliance eligibility gates, 6 weighted criteria, Top 3 factors, and justification.
- `src/charts.py`: 5 interactive Plotly visualisations.
- `src/report_generator.py`: Markdown and PDF report generator.
- `app.py`: 6-section Streamlit web application.

**Steps to Run:**
```powershell
cd hybrid-cloud-advisor
pip install -r requirements.txt
streamlit run app.py
python -m unittest discover -s tests -v
```

---

### 5. Testing and Results
*What you tested, including one failure case, with output screenshots.*

| ID | Workload Name | Recommended | Score | Cheapest / mo | Break-Even |
| :--- | :--- | :--- | ---: | ---: | :---: |
| WL-001 | E-Learning Video and Quiz Portal | Public Cloud | 91.1/100 | $325 | Never |
| WL-002 | Core Banking Ledger System | Private Cloud | 92.7/100 | $2,755 | 57.7% |
| WL-003 | Retail E-Commerce Flash Sales | Hybrid Cloud | 78.3/100 | $1,321 | 48.3% |
| WL-004 | Regional Hospital EHR Exchange | Community Cloud | 87.6/100 | $1,730 | 74.0% |
| WL-005 | Dev/Test and Web Log Analytics | Public Cloud | 90.1/100 | $613 | 90.5% |
| WL-006 | Healthcare Imaging AI Pipeline | Hybrid Cloud | 79.6/100 | $1,268 | 56.0% |

- **Real-World Case Studies:** Netflix (Hybrid 84.9 vs Public 84.1; Public 3-Yr Reserved cheapest at $23,340/mo) and Dropbox Magic Pocket (Private 94.0/100, cheapest at $22,675/mo vs Public On-Demand $50,065/mo).
- **Failure Cases Verified:**
  1. Invalid CSV (`avg_load=20, peak_load=5`) -> `is_valid = False`, `ERROR: WL-001: peak_load_vcpu must be >= avg_load_vcpu.`
  2. Invalid scoring weights (sum `125%`) -> `ValueError: Scoring weights must total 100%, got 125.00%.`
  3. Compliance gate on `WL-002` (Restricted `PCI-DSS;SOX`) -> Public Cloud and solo Community Cloud marked `Ineligible`.
- **Automated Test Suite:** `Ran 20 tests in 5.746s — OK`.

---

### 6. Conclusion
*What you learned, and the part each member completed.*

We learned how distributed cloud models trade off elasticity, fixed CAPEX, shared governance, and compliance, how real cost feedback improves placement scoring, and why rule-based advisors have limitations (static rates, monolithic workloads, subjective weights).

| Member Name / USN | Completed Modules / Responsibilities |
| :--- | :--- |
| [Enter Name & USN] | Modules 1–7 (Setup, Data, Scoring, Cost Engine, Streamlit UI, Charts, Reports, Testing & Documentation) |
