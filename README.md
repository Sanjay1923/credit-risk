# Credit Ledger — Loan Risk Assessment

An end-to-end credit risk prediction web application that evaluates consumer loan applications and returns default probability, risk classification (**Low Risk** / **High Risk**), and threshold-calibrated decisions.

---

## System Architecture

```mermaid
flowchart LR
    U["User Browser"] -->|"GET / (HTML, CSS, JS)"| FE["Static Frontend\n(static/index.html, style.css, script.js)"]
    FE -->|"GET /openapi.json\n(Service Health Check)"| API["FastAPI Backend\n(main.py)"]
    FE -->|"POST /predict\n(LoanApplication JSON)"| API
    API -->|"Pydantic Validation"| DF["Pandas DataFrame\n(11 Features)"]
    DF -->|"predict_proba()"| MODEL["XGBoost Pipeline\n(credit_risk_model.pkl)"]
    MODEL -->|"Probability + Threshold\n(best_threshold.pkl)"| API
    API -->|"JSON Verdict\n(probability, prediction, Result)"| FE
```

### Components
- **Frontend (`static/`)**:
  - `index.html`: Loan application form capturing applicant and loan features, plus the risk verdict gauge and ledger readout.
  - `style.css`: Responsive UI styling.
  - `script.js`: Auto-calculates `loan_percent_income`, checks backend health via `/openapi.json`, submits `POST /predict`, and animates the risk gauge and verdict stamp.
- **Backend (`main.py`)**:
  - FastAPI application with `lifespan` context manager loading `credit_risk_model.pkl` and `best_threshold.pkl` at startup.
  - Validates incoming payloads with Pydantic (`LoanApplication`).
  - Serves the static frontend at `/` and exposes `/predict` and `/docs`.
- **Model Artifacts**:
  - `credit_risk_model.pkl`: `scikit-learn` `Pipeline` containing preprocessing (`ColumnTransformer`) and `XGBClassifier`.
  - `best_threshold.pkl`: F1-optimized classification threshold (`0.43`).

---

## Data & ML Workflow

```mermaid
flowchart TD
    A["Raw Dataset\n(credit_risk_dataset.csv)"] --> B["Deduplication\n(drop_duplicates)"]
    B --> C["Train / Test Split\n(80% / 20%, Stratified)"]
    C --> D["Preprocessing Pipeline\n(ColumnTransformer)"]
    D --> D1["Numeric Features\nMedian Imputer -> StandardScaler"]
    D --> D2["Categorical Features\nMost-Frequent Imputer -> OneHotEncoder"]
    D1 --> E["XGBoost Classifier\n(n_estimators=200, max_depth=5, lr=0.1)"]
    D2 --> E
    E --> F["Threshold Optimization\n(Max F1 Score -> 0.43)"]
    F --> G["Serialized Artifacts\n(credit_risk_model.pkl, best_threshold.pkl)"]
    G --> H["Real-Time Inference\n(FastAPI /predict)"]
```

### Input Features (`LoanApplication`)
| Feature | Type | Description |
| --- | --- | --- |
| `person_age` | `int` | Applicant age |
| `person_income` | `float` | Annual income |
| `person_home_ownership` | `str` | `RENT`, `OWN`, `MORTGAGE`, `OTHER` |
| `person_emp_length` | `float` | Employment length (years) |
| `loan_intent` | `str` | `PERSONAL`, `EDUCATION`, `MEDICAL`, `VENTURE`, `HOMEIMPROVEMENT`, `DEBTCONSOLIDATION` |
| `loan_grade` | `str` | Loan grade (`A`–`G`) |
| `loan_amnt` | `float` | Requested loan amount |
| `loan_int_rate` | `float` | Interest rate (%) |
| `loan_percent_income` | `float` | Loan-to-income ratio |
| `cb_person_default_on_file` | `str` | Historical default (`Y` / `N`) |
| `cb_person_cred_hist_length` | `int` | Credit history length (years) |

---

## Project Structure

```text
credit score project/
├── credit_env/                # Python 3.12 virtual environment
├── static/
│   ├── index.html             # Frontend UI
│   ├── script.js              # Form logic, API calls, gauge animation
│   └── style.css              # Styling
├── main.py                    # FastAPI app & /predict endpoint
├── credit_risk_dataset.csv    # Training dataset
├── credit_risk.ipynb          # Exploratory analysis & experimentation
├── credit_risk_model.pkl      # Trained XGBoost pipeline
├── best_threshold.pkl         # Optimized decision threshold
└── README.md                  # Project documentation
```

---

## Running Locally

1. **Activate / use the virtual environment** (`credit_env`):
   ```powershell
   .\credit_env\Scripts\uvicorn.exe main:app --host 127.0.0.1 --port 8000
   ```
2. **Open in browser**:
   - Web App: http://localhost:8000
   - Interactive API Docs: http://localhost:8000/docs

---

## API Reference

### `POST /predict`
Returns the predicted default probability and risk classification.

**Example Response:**
```json
{
  "default_probability": 0.0364,
  "default_prediction": 0,
  "threshold": 0.43,
  "Result": "Low Risk"
}
```

# credit-risk