# FinPath — Personal Financial Planning & Document AI Suite

FinPath is an end-to-end personal finance workspace built with **Streamlit**, **Flask**, **Plotly**, and **ReportLab**. It combines interactive debt and wealth calculators, a rule-based conversational financial assistant, a PDF policy/document auditor (**Document AI**), a readiness tracker (**Journey Twin**), and executive PDF report generation—running seamlessly either in **Standalone Engine** mode or synced with the **Flask REST API**.

---

## Screenshots

> **Preview pending capture:** Add your app screenshot(s) under `assets/` (for example `assets/dashboard.png` and `assets/wealth-debt-hub.png`) and uncomment the image tags below.

<!--
![FinPath Dashboard](assets/dashboard.png)
![FinPath Wealth and Debt Hub](assets/wealth-debt-hub.png)
-->

---

## Key Features

### 1. Dashboard (`Dashboard`)
- Displays executive KPIs (**Monthly Income**, **Monthly Savings**, and **Savings Rate**).
- One-click **Export Health Report (PDF)** generated via `reportlab`.
- Quick-launch **Financial Operations Hub** cards for all core modules and a *Plan → Check → Prepare → Act* workflow overview.

### 2. Wealth & Debt Hub (`Wealth & Debt Hub`)
- **Loan EMI & Amortization Schedule:** Reducing-balance EMI calculation, principal vs. interest split, and interactive Plotly amortization schedules.
- **Loan Prepayment & Repayment Strategies:** Simulates extra monthly/annual prepayments (such as the 13th EMI technique and annual EMI step-ups) to quantify interest saved and tenure reduction.
- **SIP & Compounding Simulator:** Projects long-term mutual fund SIP wealth with optional annual step-up percentages.
- **Fixed Deposit (FD) & Recurring Deposit (RD) Planner:** Models deposit maturity and interest payouts.
- **Financial Terms & Repayment Guide:** Built-in reference for common banking, loan, and investment terms.

### 3. Smart Document AI & Policy Auditor (`Document AI`)
- Extracts text from uploaded PDFs (using `pypdf`) or pasted text, plus built-in sample documents.
- Classifies document types and recommends the matching financial journey.
- Extracts financial entities (monetary amounts, interest rates/percentages, dates).
- Flags restrictive clauses and potential red flags (such as co-payments, waiting periods, room-rent sub-limits, or prepayment penalties).
- Automatically maps verified documents into **Journey Twin**.

### 4. Journey Twin & Document Checklist (`Journey Twin` / `Document Checklist`)
- Interactive readiness checklist and live progress gauge across 5 financial actions:
  - *Open a Bank Deposit*
  - *Apply for a Loan*
  - *Buy Health Insurance*
  - *Start a Regular Contribution*
  - *Make a Major Purchase*
- Syncs verified paperwork from Document AI directly into your goal checklist.

### 5. Decision Guide (`Decision Guide`)
- Breaks down each major financial action into **Purpose**, **Common Steps**, **Common Documents**, **Possible Payments**, and **Questions to Ask**.

### 6. Financial Assistant (`Financial Assistant`)
- Context-aware assistant (`aiengine.py`) with intent detection across insurance, loans, investments, savings, 50/30/20 budgeting, and financial journeys.
- Answers procedural questions (e.g., applying for a loan, buying health insurance, opening an FD/RD, starting a SIP) and computes inline EMI/SIP figures.

### 7. Profile, Multi-Currency & Executive Reports (`Profile`)
- Manage financial identity, income, savings capacity, and risk/goal preferences.
- Supports **INR (`₹`)**, **USD (`$`)**, **EUR (`€`)**, and **GBP (`£`)**.
- Persists state locally in `finpath_local_storage.json` and mirrors key items to browser `localStorage`.
- Exports full **Financial Report Card & Activity Audit** in **PDF** and **JSON** formats.

---

## Project Structure

```text
FINPATH/
├── appfe.py                      # Streamlit frontend application (all UI pages & charts)
├── app.PY                        # Optional Flask REST API backend (port 5000)
├── aiengine.py                   # Intent detection, financial calculators & advisory engine
├── documentai.PY                 # PDF text extraction, entity parsing & clause/red-flag auditor
├── journey.PY                    # FinancialJourney state machine & predefined journey steps
├── pdf_generator.py              # ReportLab executive PDF report & timeline generators
├── storage.py                    # Local JSON persistence & browser localStorage sync helper
├── REQUIREMENTS.TXT              # Python package dependencies
├── finpath_local_storage.json    # Local frontend workspace state & activity log
├── finpath_backend_storage.json  # Local Flask backend profile & journey storage
├── assets/                       # Screenshots and visual assets
└── uploads/                      # Uploaded PDF storage directory for Flask /document endpoint
```

---

## Getting Started

### Prerequisites
- Python 3.10+ (tested with Python 3.15)
- `pip`

### 1. Install Dependencies

```bash
pip install -r REQUIREMENTS.TXT
```

### 2. Run the Application

#### Option A: Standalone Frontend (Recommended for quick start)
The Streamlit UI runs with its built-in standalone calculation and Document AI engine even without the Flask server:

```bash
streamlit run appfe.py
```

#### Option B: Full Stack (Flask API + Streamlit Frontend)
Start the Flask backend in one terminal (`http://127.0.0.1:5000`):

```bash
python app.PY
```

Start the Streamlit frontend in a second terminal (`http://localhost:8501`):

```bash
streamlit run appfe.py
```

When the Flask server is reachable, the sidebar status badge automatically switches from **Standalone Engine** to **Flask API Synced**.

---

## Flask API Endpoints (`app.PY`)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Service metadata and endpoint list |
| `GET` | `/health` | Health check (`status: "online"`) |
| `GET`, `POST`, `PUT` | `/profile` | Load or update user profile |
| `POST` | `/chat` | Query the financial assistant (`aiengine.generate_response`) |
| `GET`, `POST` | `/journey/status` | Retrieve current journey status |
| `POST` | `/journey/start` | Start a journey (`Insurance Claim`, `Loan Planning`, `Savings`, `Investment`) |
| `POST` | `/journey/complete` | Mark a journey step complete |
| `POST` | `/journey/reset` | Reset the active journey |
| `POST` | `/document` | Analyze an uploaded PDF (max 15 MB) or raw text |
| `POST` | `/calculator/loan` | Calculate EMI and loan amortization schedule |
| `GET`, `POST` | `/calculator/budget` | Compute 50/30/20 monthly budget breakdown |
| `POST` | `/calculator/sip` | Project SIP wealth growth with optional step-up |

---

## Dependencies

- `streamlit>=1.30.0`
- `plotly>=5.18.0`
- `pandas>=2.0.0`
- `reportlab>=4.0.0`
- `pypdf>=4.0.0`
- `pdfplumber>=0.10.0`
- `requests>=2.31.0`
- `flask>=3.0.0`
- `flask-cors>=4.0.0`
