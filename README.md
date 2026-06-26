# ChurnIQ — Subscription Retention Intelligence Dashboard

A full-stack web application for analyzing customer churn patterns, cohort retention, and lifetime value trends for subscription-based businesses. Includes a trained machine learning model for real-time churn risk prediction.

---

## Features

| Module | Capability |
|---|---|
| **Overview** | KPI strip (churn rate, MRR, LTV, tenure), plan-level churn bar chart, churn reason doughnut, LTV distribution, ML feature importances |
| **Cohort Analysis** | Monthly cohort retention heatmap table + average retention curve |
| **Monthly Trends** | Signup vs churn bar chart, net growth line chart (18-month window) |
| **Churn Predictor** | Real-time ML inference — enter customer attributes, get churn probability + risk level + action advice |
| **Customers** | Paginated, filterable customer records table |
| **Recommendations** | Data-driven, hardcoded action items derived from ML insights |

---

## Tech Stack

### Frontend
- Pure HTML5 / CSS3 / Vanilla JS (no framework, no build step)
- Chart.js 4.4 (via CDN) for all visualisations

### Backend
- Python 3.10+
- Flask 3 + Flask-CORS
- scikit-learn Random Forest classifier
- NumPy

### ML Model
- Algorithm: `RandomForestClassifier` (100 estimators)
- Features: plan, industry, monthly revenue, tenure, login frequency, support tickets, NPS score, feature usage %
- Metric: AUC ≈ 0.66 on 500-customer synthetic dataset

---

## Project Structure

```
churn-analytics/
├── frontend/
│   ├── index.html          # Single-page dashboard shell
│   ├── css/
│   │   └── style.css       # Dark analytics theme, fully responsive
│   └── js/
│       ├── api.js          # Fetch wrapper for Flask endpoints
│       ├── charts.js       # All Chart.js renderers
│       └── app.js          # Page router + data orchestration
│
├── backend/
│   ├── app.py              # Flask API server (9 endpoints)
│   └── requirements.txt
│
├── ml_model/
│   ├── generate_data.py    # Generates 500-customer synthetic dataset
│   ├── train_model.py      # Trains Random Forest, saves model.pkl
│   ├── customers.json      # Auto-generated customer data
│   ├── model.pkl           # Trained model (auto-generated)
│   ├── encoders.pkl        # Label encoders (auto-generated)
│   └── model_metrics.json  # AUC, precision, recall, feature importances
│
└── README.md
```

---

## Setup & Running

### 1. Install Python dependencies

```bash
cd backend
pip install -r requirements.txt
```

### 2. Generate data & train model (first-time only)

```bash
cd ml_model
python generate_data.py    # creates customers.json
python train_model.py      # creates model.pkl, encoders.pkl, model_metrics.json
```

### 3. Start the Flask backend

```bash
cd backend
python app.py
# Server running on http://localhost:5000
```

### 4. Open the frontend

Open `frontend/index.html` directly in your browser — no build step required.

> **Tip**: If you see CORS errors, ensure Flask is running before opening the page.

---

## API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/api/health` | Health check |
| GET | `/api/summary` | Overall KPIs |
| GET | `/api/churn-by-plan` | Churn stats per plan tier |
| GET | `/api/churn-reasons` | Churn reason frequency |
| GET | `/api/retention-cohorts` | Monthly cohort retention data |
| GET | `/api/monthly-trends` | Signups & churn per month |
| GET | `/api/feature-importances` | ML model feature weights |
| GET | `/api/ltv-distribution` | Customer LTV histogram buckets |
| POST | `/api/predict-churn` | Churn probability for a customer |
| GET | `/api/customers` | Paginated + filtered customer list |

### Predict-churn request body

```json
{
  "plan": "Pro",
  "industry": "SaaS",
  "monthly_revenue": 99,
  "tenure_days": 180,
  "login_frequency_monthly": 8,
  "support_tickets_total": 2,
  "nps_score": 7,
  "feature_usage_pct": 60
}
```

### Response

```json
{
  "churn_probability": 0.32,
  "risk_level": "Medium"
}
```

---

## ML Model Details

The churn prediction model uses a **Random Forest Classifier** trained on synthetic subscription data. Key findings from feature importances:

1. **Tenure days** (19.2%) — longer-tenured customers are less likely to churn
2. **Feature usage %** (17.5%) — low product adoption is a leading churn signal
3. **Login frequency** (16.7%) — declining logins predict disengagement
4. **Support tickets** (12.5%) — high ticket volume correlates with frustration
5. **NPS score** (12.5%) — detractors churn at 3× the rate of promoters

### Retraining with real data

Replace `ml_model/customers.json` with your own customer export (same schema) and re-run `train_model.py`. The backend will pick up the new `model.pkl` on next restart.

---

## Replacing Synthetic Data with Real Data

The `customers.json` schema:

```json
{
  "customer_id": "C0001",
  "signup_date": "2023-08-15",
  "plan": "Pro",
  "industry": "SaaS",
  "monthly_revenue": 99,
  "churned": false,
  "churn_date": null,
  "churn_reason": null,
  "tenure_days": 310,
  "login_frequency_monthly": 12,
  "support_tickets_total": 3,
  "nps_score": 8,
  "feature_usage_pct": 74,
  "ltv": 2970
}
```

Export from your CRM/database in this format, drop the file into `ml_model/`, and retrain.

---

## Actionable Recommendations (from analysis)

1. **Basic plan** has ~45% churn rate — introduce annual billing incentives and a 30-day onboarding call.
2. **Low-NPS customers** (score ≤ 6) should trigger an automated check-in workflow.
3. **Feature usage below 30%** doubles churn risk — deploy guided in-app tours.
4. **5+ support tickets/month** is an early churn signal — assign to a dedicated CSM.

---

## License

MIT — free to use, modify, and distribute.
