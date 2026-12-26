# 🏥 HEALTHGRID – AI-Powered Healthcare Operations & Resource Management Platform

<p align="center">
  <strong>Intelligent Healthcare. Predictive Insights. Better Resource Management.</strong>
</p>

<p align="center">
  An AI-powered healthcare operations platform designed to improve medicine inventory management, forecast resource demand, identify potential shortages, and support data-driven healthcare decisions.
</p>

<p align="center">
  <a href="https://med-chain-ai-two.vercel.app/">Live Demo</a> •
  <a href="https://github.com/KhushalGhanekar/HEALTHGRID-Hospital-Operations-Platform">GitHub Repository</a>
</p>

---

## 📌 Overview

**HEALTHGRID** is an AI-powered healthcare operations and resource management platform developed to address supply-chain inefficiencies and resource-utilisation challenges in India's public healthcare ecosystem.

Healthcare facilities frequently face challenges such as medicine stock-outs, unpredictable patient demand, limited resource visibility, and inefficient resource allocation.

HEALTHGRID aims to address these challenges by combining Machine Learning, Generative AI, and data-driven decision support into a unified platform.

The system analyses healthcare operational data, forecasts future resource requirements, identifies potential risks, and generates actionable recommendations to support better healthcare management.

The project was developed under **Google Cloud's Build with AI: Code for Communities Hackathon**, focused on building AI-powered solutions for challenges faced by Indian communities.

## 🎯 Problem Statement

Public healthcare systems across India face persistent supply-chain vulnerabilities.

Limited real-time visibility into medicine stocks, patient footfall, bed availability, and medical personnel creates difficulties in anticipating demand and managing healthcare resources.

These challenges become particularly critical during disease outbreaks and public health emergencies.

HEALTHGRID explores how AI-powered forecasting and intelligent decision support can improve healthcare resource management and strengthen operational preparedness.

## ✨ Key Features

### 1. Healthcare Operations Dashboard
- Centralised overview of healthcare operations.
- Key performance indicators and operational metrics.
- Visual representation of resource utilisation.
- Quick visibility into important operational information.

### 2. Medicine Inventory Management
- Medicine stock monitoring.
- Inventory-level visibility.
- Stock movement and supply-chain insights.
- Identification of potential inventory shortages.

### 3. AI-Powered Demand Forecasting
- Predictive medicine demand analysis.
- Historical consumption pattern analysis.
- Time-based feature engineering.
- Forecasting using Machine Learning models.

### 4. Stock-out Risk Prediction
- Identification of potential medicine shortages.
- Machine Learning-based risk classification.
- Estimated days remaining before stock-out.
- Early-warning insights for proactive inventory management.

### 5. Bed Capacity Management
- Bed occupancy monitoring.
- Resource utilisation insights.
- Predictive bed occupancy analysis.

### 6. Staff and Patient Management
- Staff information and operational visibility.
- Patient data analysis.
- Healthcare workforce and utilisation insights.

### 7. AI Intelligence Engine
- Integration with Google Gemini.
- Context-aware healthcare data analysis.
- Identification of key operational risks.
- AI-generated summaries and recommended actions.
- Priority-based decision support.

### 8. Intelligent Recommendation Engine
- Inventory-related recommendations.
- Resource utilisation recommendations.
- Operational decision support.
- Recommendations based on available healthcare data.

### 9. Analytics and Financial Insights
- Healthcare operational analytics.
- Financial data visualisation.
- Historical trend analysis.
- Data-driven operational insights.

---

## 🧠 AI & Machine Learning Architecture

HEALTHGRID combines traditional Machine Learning with Generative AI.

Instead of relying entirely on generative AI, the platform uses dedicated predictive models for numerical forecasting and classification.

### Machine Learning Models

| Model | Algorithm | Purpose |
|---|---|---|
| Medicine Demand Forecasting | Gradient Boosting Regressor | Predict future medicine demand |
| Stock-out Risk Prediction | Gradient Boosting Classifier | Identify potential stock-out risks |
| Days to Stock-out | Gradient Boosting Regressor | Estimate remaining stock duration |
| Bed Occupancy Forecasting | Gradient Boosting Regressor | Predict bed occupancy |

### Feature Engineering

The medicine demand forecasting pipeline incorporates:

- Historical demand patterns.
- One-month lag features.
- Two-month lag features.
- Three-month lag features.
- Three-month rolling averages.
- Time-dependent features.

The models use a time-aware training and testing split to evaluate their performance on unseen observations.

### Generative AI – Google Gemini

Google Gemini is integrated as the platform's AI intelligence layer.

It analyses structured prediction and recommendation data to generate:

- Healthcare operational summaries.
- Key risk identification.
- Recommended actions.
- Priority classifications: LOW, MEDIUM, HIGH, and CRITICAL.

The architecture separates numerical prediction from contextual AI analysis, allowing each component to perform its intended role.

---

## 🏗️ System Architecture

```text
                 HEALTHGRID PLATFORM
                         |
             +-----------+-----------+
             |                       |
       React Frontend          FastAPI Backend
             |                       |
       Operational UI          API Layer
             |                       |
             |          +------------+------------+
             |          |            |            |
             |      Database     ML Engine    Gemini AI
             |          |            |            |
             |       SQLite    Predictions   AI Analysis
             |                       |
             |              Decision Engine
             |                       |
             +-------------+---------+
                           |
                 Healthcare Insights
                 & Recommendations
```

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, Vite |
| Styling | CSS |
| Backend | Python, FastAPI |
| Database | SQLite, SQLAlchemy |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas |
| Model Persistence | Joblib |
| Generative AI | Google Gemini API |
| API Communication | REST APIs |
| Deployment | Vercel, Docker-compatible backend |

---

## 📂 Project Structure

```text
HEALTHGRID/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── database.py
│   │   ├── db_setup.py
│   │   ├── ai_engine.py
│   │   ├── decision_engine.py
│   │   ├── feature_engineering.py
│   │   ├── prediction_engine.py
│   │   ├── prediction_api.py
│   │   └── schemas/
│   │
│   ├── models/
│   │   ├── medicine_demand_model.joblib
│   │   ├── stockout_model.joblib
│   │   ├── days_to_stockout_model.joblib
│   │   └── bed_occupancy_model.joblib
│   │
│   ├── data/
│   │   ├── raw/
│   │   ├── processed/
│   │   └── recommendations/
│   │
│   ├── notebooks/
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .env.example
│
└── frontend/
    ├── public/
    ├── src/
    │   ├── api/
    │   ├── assets/
    │   ├── components/
    │   ├── views/
    │   ├── App.jsx
    │   └── App.css
    │
    ├── package.json
    └── vite.config.js
```

## ⚙️ Installation & Setup

### Prerequisites

Ensure that the following are installed:

- Python 3.11 or later
- Node.js and npm
- Git
- Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/KhushalGhanekar/HEALTHGRID-Hospital-Operations-Platform.git

cd HEALTHGRID-Hospital-Operations-Platform
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the backend directory.

```env
GEMINI_API_KEY=your_gemini_api_key

DATABASE_PATH=healthgrid.db

APP_ENV=development

GEMINI_MODEL=gemini-3.6-flash

CORS_ORIGINS=http://localhost:5173
```

Replace the API key with your own Google Gemini API key.

**Important:** Never commit your actual API key or other secrets to GitHub.

### 4. Start the Backend

From the backend directory:

```bash
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Backend:

```text
http://127.0.0.1:8000
```

Interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

### 5. Frontend Setup

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file:

```env
VITE_API_URL=http://127.0.0.1:8000
```

Start the development server:

```bash
npm run dev
```

Frontend:

```text
http://localhost:5173
```

---

## 🔌 API Endpoints

The FastAPI backend exposes endpoints for different healthcare operations.

| Endpoint | Description |
|---|---|
| `/health` | Backend health check |
| `/ready` | Database readiness check |
| `/dashboard` | Dashboard information |
| `/data/inventory` | Inventory data |
| `/data/staff` | Staff data |
| `/data/patients` | Patient data |
| `/data/vendors` | Vendor data |
| `/data/financial` | Financial data |
| `/data/timeseries` | Historical time-series data |
| `/predictions/status` | Prediction model status |
| `/predictions/medicine-demand` | Medicine demand prediction |
| `/predictions/stockout-risk` | Stock-out risk prediction |
| `/predictions/days-to-stockout` | Days-to-stock-out prediction |
| `/predictions/bed-occupancy` | Bed occupancy prediction |
| `/recommendations` | Operational recommendations |
| `/ai/status` | Gemini integration status |
| `/ai/analyze` | AI-powered healthcare analysis |

For complete request and response schemas, visit the interactive Swagger documentation at `/docs`.

---

## 🇮🇳 Relevance to India's Healthcare Ecosystem

HEALTHGRID is designed around challenges faced by India's public healthcare infrastructure.

Its long-term vision includes:

- Better medicine availability across healthcare facilities.
- Improved demand forecasting during health emergencies.
- Proactive identification of potential resource shortages.
- More efficient healthcare resource utilisation.
- Data-driven decision-making across districts and states.
- A foundation for collaborative predictive intelligence.

### Future Development Roadmap

The following capabilities represent planned extensions and are not claimed as fully implemented in the current version.

- **Federated Learning:** Enable healthcare facilities and state-level nodes to collaboratively improve predictive models without centrally pooling their raw datasets.
- **Cross-District Redistribution:** Develop intelligent resource-matching and redistribution algorithms to identify surplus and shortage locations.
- **PHC/CHC Integration:** Expand operational integration with Primary Health Centres and Community Health Centres.
- **Real-Time Data Integration:** Connect live healthcare inventory, personnel attendance, patient footfall, and bed availability systems.
- **Scalable Infrastructure:** Explore cloud-native deployment for multi-state healthcare operations.

---

## 🚀 Hackathon Context

**Build with AI: Code for Communities – Google Cloud Hackathon**

HEALTHGRID was developed in response to the challenge of strengthening India's healthcare supply chains through AI-powered resource management.

The project explores how predictive analytics, machine learning, and generative AI can help healthcare administrators anticipate shortages and make more informed operational decisions.

**Theme:** Solving for India.

---

## 🔮 Vision

Our vision is to move healthcare resource management from reactive decision-making towards predictive and intelligent operations.

By bringing together healthcare data, machine learning, and AI-powered insights, HEALTHGRID aims to contribute towards a more responsive, efficient, and resilient healthcare ecosystem.

---


<p align="center">
  <strong>HEALTHGRID – Building a smarter, more predictive healthcare ecosystem for India.</strong>
</p>
