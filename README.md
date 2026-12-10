# Going Concern Audit

A Streamlit web app that supports auditors in the **going concern procedure under ISA 570**
and the Swiss Code of Obligations (CO Art. 725–725b).

**Problem:** In every audit the auditor must conclude whether the company can continue as a
going concern. Annual reports look different in every company, and ratios, ISA 570
checklists, liquidity plans and documentation are usually spread over several spreadsheets.
**Solution:** one app that guides the auditor from the uploaded annual report to a documented
conclusion.


URL-Link to the streamlit app (public): https://goingconcern.streamlit.app

API-Key: The API Key is included in .streamlit/secrets.toml (only in this submission)

Python-Version used: Python 3.14

Group Members: Juled Jahiji, Franco Beggiato, Nicole Giger, Maiara Bucher, Zehra Neziri


---

## Folder structure 

```
going-concern-audit/
├── app.py                 Start of the app: navigation and sidebar
├── shared.py              Things all pages need (session state, traffic-light card)
│
├── pages/                 What the user sees (the seperate tabs of the app)
│   ├── 0_home.py
│   ├── 1_company_profile.py
│   ├── 2_financial_statements.py
│   ├── 3_ratio_analysis.py
│   ├── 4_questionnaire.py
│   ├── 5_liquidity_planner.py
│   ├── 6_bankruptcy_model.py
│   ├── 7_assessment_report.py
│   └── 8_audit_files.py
│
├── logic/                 The calculations and definitions (calculations of ratios, qualitative assessment, defined dataclasses,...)
│   ├── data_input.py      Standard format, company profile, sample companies, AI import
│   ├── analysis.py        Legal tests (CO), ratios, trends, liquidity plan
│   ├── assessment.py      ISA 570 questionnaire, overall risk, auditor's conclusion
│   ├── ml_model.py        Machine learning: training and prediction
│   └── documentation.py   PDF working paper and database (audit files)
│
├── data/                  Polish dataset, trained model and database are stored here
├── .streamlit/            Design (config.toml) and API key (secrets.toml)
├── requirements.txt       Python packages
└── README.md              This file
```

---

## Setup (Mac, Python 3.14)

Type these commands in the VS Code terminal (*Terminal → New Terminal*):

```bash
python3.14 -m venv .venv          # 1. create the environment (only once)
source .venv/bin/activate         # 2. activate it (every time)
pip install -r requirements.txt   # 3. install the packages (only once)
streamlit run app.py              # 4. start the app
```

## Setup (Windows, Python 3.14)
```powershell
py -3.14 -m venv .venv            # 1. create a virtual environment (only once)
.venv\Scripts\activate            # 2. activate it
pip install -r requirements.txt   # 3. install the packages (only once)
streamlit run app.py              # 4. start the app
```
If step 2 shows an error about "running scripts is disabled", run this once and repeat step 2:
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

The app opens in the browser at http://localhost:8501. Stop it with **Ctrl + C**.

**API key:** included in `.streamlit/secrets.toml` (only in this submission, not on GitHub).
Without a key, all features except "Upload with AI" still work.



### Machine learning model

Dataset: Tomczak, S. (2016). Polish Companies Bankruptcy [Dataset].
UCI Machine Learning Repository. https://doi.org/10.24432/C5F600 (licence CC BY 4.0)

## The audit procedure in the app

| Step | What happens |
|---|---|
| 1 Company profile | Engagement data, industry, size, group. The industry changes the ratio thresholds; the size check suggests the audit type (CO Art. 727). |
| 2 Financial statements | Upload PDF/Excel (3–5 years). The Claude API converts it into a standard format; the auditor reviews every figure. |
| 3 Ratio analysis | Capital loss, over-indebtedness, 11 ratios with traffic lights, trends over 3–5 years |
| 4 Questionnaire | 20 yes/no questions from ISA 570 for the next 12 months, with knock-out criteria |
| 5 Liquidity planner | 12-month plan with and without restructuring measures (CO Art. 725) |
| 6 Bankruptcy model | Own ML model (logistic regression) with explanation per ratio |
| 7 Assessment & report | Overall risk, auditor's conclusion → auditor's report, PDF download, save |
| Audit files | Saved assessments in a SQLite database |

## Contribution matrix

| Task | Franco | Juled | Maiara | Nicole | Zehra |
|---|---|---|---|---|---|
| Project management | – | Contributor | Supporting | – | **Main** |
| Concept & problem statement | **Main** | Supporting | – | – | Supporting |
| Design & branding | – | Supporting | Supporting | **Main** | – |
| Company profile | – | Contributor | – | – | **Main** |
| Financial statements & AI | **Main** | – | **Main** | – | **Main** |
| Ratios & legal tests | – | – | **Main** | Supporting | Supporting |
| ISA 570 questionnaire | Supporting | – | – | **Main** | Contributor |
| Liquidity planner | – | **Main** | **Main** | – | Supporting |
| Machine learning model | – | Supporting | **Main** | – | Contributor |
| Combined risk verdict | Supporting | – | **Main** | – | Supporting |
| Assessment, PDF & database | – | **Main** | – | Supporting | **Main** |
| Documentation & README | Contributor | Contributor | Contributor | Contributor | **Main** |
| Testing | Contributor | **Main** | – | Supporting | – |
| Video | **Main** | Supporting | – | **Main** | – |

**Main** = main contributor · Contributor = contributor · Supporting = supporting role · – = no contribution

**Use of generative AI** – answered in the video: Which tools did we use? For which parts?
What did we change or write ourselves? How did we check the AI output? What did we learn?

## Limitations

- Ratio thresholds (also per industry) are rules of thumb; the auditor decides.
- Over-indebtedness is tested at book values only (law: going concern and liquidation values).
- The ML model is trained on Polish companies (2000–2013); transfer to Swiss firms is limited.
- AI output can be wrong – every figure must be checked against the annual report.
