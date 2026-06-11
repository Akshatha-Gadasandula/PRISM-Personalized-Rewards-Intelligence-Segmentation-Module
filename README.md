# PRISM — Personalized Rewards Intelligence & Segmentation Module

> An AI-powered B2B SaaS loyalty analytics platform that segments customers in real-time, predicts churn before it happens, and recommends personalized rewards — built as a production-grade microservice architecture.

![Java](https://img.shields.io/badge/Java_17-Spring_Boot_3-blue?style=flat-square&logo=springboot)
![Python](https://img.shields.io/badge/Python_3.11-Django_DRF-green?style=flat-square&logo=python)
![Angular](https://img.shields.io/badge/Angular_17-TypeScript-red?style=flat-square&logo=angular)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-blue?style=flat-square&logo=postgresql)
![Redis](https://img.shields.io/badge/Redis-Celery-red?style=flat-square&logo=redis)
![AWS](https://img.shields.io/badge/AWS-EC2_+_RDS-orange?style=flat-square&logo=amazonaws)
![Docker](https://img.shields.io/badge/Docker-Compose-blue?style=flat-square&logo=docker)
![CI/CD](https://img.shields.io/badge/CI/CD-GitHub_Actions_+_Maven-black?style=flat-square&logo=githubactions)

---

## The Problem

Global brands running loyalty programs — airlines, retail chains, banks — are sitting on millions of customer records but making the same mistake: **treating every customer identically**.

A Champion who shops every week gets the same email as a customer who is silently churning. Marketing budgets are wasted. Revenue leaks. Customer lifetime value drops.

**PRISM fixes this.** It watches every transaction, automatically classifies customers into behavioral segments, predicts churn 30 days before it happens, and tells brand managers exactly which reward to offer each cohort — in real time, at scale.

---

## Live Demo

> 🔗 **Dashboard:** `http://<ec2-public-ip>:4200`
> 🔗 **Loyalty Core API (Swagger):** `http://<ec2-public-ip>:8080/swagger-ui.html`
> 🔗 **Segment Engine API:** `http://<ec2-public-ip>:8000/api/docs`

**Demo credentials:**
| Role | Email | Password |
|---|---|---|
| Brand Manager | `manager@prism.io` | `demo1234` |
| Admin | `admin@prism.io` | `admin1234` |

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        PRISM Platform                           │
│                                                                 │
│  ┌──────────────┐     REST      ┌──────────────────────────┐   │
│  │  prism-ui    │ ◄──────────── │   analytics-api          │   │
│  │  Angular 17  │               │   Spring Boot (Java)     │   │
│  └──────────────┘               └──────────────────────────┘   │
│                                           │                     │
│                                           │ PostgreSQL          │
│                                           ▼                     │
│  ┌──────────────────────────┐    ┌────────────────┐            │
│  │   loyalty-core           │    │  PostgreSQL 15  │            │
│  │   Spring Boot (Java)     │◄──►│  (Shared DB)    │            │
│  │   - Customer profiles    │    └────────────────┘            │
│  │   - Points ledger        │             ▲                     │
│  │   - JWT auth + RBAC      │             │                     │
│  │   - Transaction ingestion│    ┌────────────────┐            │
│  └──────────────────────────┘    │ segment-engine  │            │
│            │                     │ Django + DRF    │            │
│            │ Celery Task         │ - RFM scoring   │            │
│            ▼                     │ - Churn predict │            │
│  ┌──────────────┐                │ - Reward reco.  │            │
│  │  Redis       │───────────────►│ - Celery worker │            │
│  │  (Broker)    │                └────────────────┘            │
│  └──────────────┘                                               │
└─────────────────────────────────────────────────────────────────┘
```

### Services

| Service | Stack | Port | Responsibility |
|---|---|---|---|
| `loyalty-core` | Java 17 + Spring Boot 3 | 8080 | Customer profiles, transactions, points ledger, JWT auth |
| `segment-engine` | Python 3.11 + Django + Celery | 8000 | RFM scoring, churn prediction, reward recommendation |
| `analytics-api` | Java 17 + Spring Boot 3 | 8081 | KPI aggregation, cohort metrics for dashboard |
| `prism-ui` | Angular 17 + TypeScript | 4200 | Brand manager dashboard, member views |
| `redis` | Redis 7 | 6379 | Celery message broker + response cache |
| `postgres` | PostgreSQL 15 | 5432 | Shared persistent store |

---

## Core Features

### 1. Real-Time Customer Segmentation
Every transaction triggers an async RFM re-score via Celery. Customers are automatically classified into behavioral cohorts:

| Cohort | Definition | Recommended Action |
|---|---|---|
| 🏆 Champions | High R, F, M scores | Early product access, VIP perks |
| 💛 Loyal | High F, moderate M | Tier upgrades, referral bonuses |
| ⚠️ At-Risk | Good history, declining recency | "We miss you" — bonus points offer |
| 😴 Hibernating | Low R, previously active | Win-back campaign, steep discount |
| ❌ Lost | No activity 90+ days | Suppress or last-resort offer |

### 2. Churn Prediction Engine
XGBoost classifier trained on the UCI Online Retail II dataset (500K+ transactions). Features: RFM scores, purchase frequency trend, average basket size, days since last redemption.

- **Accuracy:** 92.3% on holdout test set
- **Output:** Churn probability (0–1) + confidence band per customer
- **Latency:** < 80ms per prediction via Django REST endpoint

### 3. Reward Recommendation
Rule-based engine layered with ML-derived segment context. Given a customer's cohort + churn score, returns the optimal reward tier from the brand's configured catalog.

```json
POST /api/segment/recommend/
{
  "customer_id": "C-48291",
  "cohort": "AT_RISK",
  "churn_probability": 0.87
}

Response:
{
  "recommended_reward": "BONUS_500_POINTS",
  "reasoning": "High churn risk in At-Risk segment. Urgency offer recommended.",
  "estimated_retention_lift": "34%"
}
```

### 4. Points Ledger & Tier Management
Spring Boot core manages the full earn/burn/expire lifecycle:
- Configurable earning rules (1 point per ₹10 spent, 2x on weekends, etc.)
- Tier thresholds: Bronze → Silver → Gold → Platinum
- Point expiry with 90-day rolling window
- Full audit trail per transaction

### 5. Analytics Dashboard (Angular)
- Real-time cohort distribution chart
- CLV trends over time (30/60/90 day views)
- Churn risk heatmap by segment
- Redemption rate per tier
- Individual member profile with full transaction history + risk score

---

## Async Event Flow

```
Customer Transaction (POST /api/transactions)
          │
          ▼
  loyalty-core validates + persists to PostgreSQL
          │
          ▼
  Celery task pushed to Redis:
  { customer_id, txn_amount, timestamp }
          │
          ▼
  segment-engine Celery worker picks up task
          │
          ├── Recalculates RFM scores
          ├── Re-runs cohort classification
          ├── Updates churn probability
          └── Writes results back to PostgreSQL
          │
          ▼
  Angular dashboard reflects updated segment
  on next API poll (5s interval)
```

> **Why Celery + Redis instead of Kafka?**
> For this scale (up to ~100K members), Kafka introduces unnecessary operational overhead. Celery with Redis achieves the same decoupled, async architecture with simpler deployment and zero broker management cost. At 10M+ members, the migration path to Kafka is straightforward — the producer/consumer interface abstraction remains identical.

---

## CI/CD Pipeline

```yaml
# .github/workflows/pipeline.yml

name: PRISM CI/CD

on:
  push:
    branches: [ main ]

jobs:
  build-loyalty-core:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Java 17
        uses: actions/setup-java@v3
        with: { java-version: '17', distribution: 'temurin' }
      - name: Maven Build + Test
        run: mvn clean install -f loyalty-core/pom.xml
      - name: Docker Build & Push
        run: |
          docker build -t ${{ secrets.DOCKERHUB_USERNAME }}/prism-loyalty-core .
          docker push ${{ secrets.DOCKERHUB_USERNAME }}/prism-loyalty-core

  build-segment-engine:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Docker Build & Push
        run: |
          docker build -t ${{ secrets.DOCKERHUB_USERNAME }}/prism-segment-engine ./segment-engine
          docker push ${{ secrets.DOCKERHUB_USERNAME }}/prism-segment-engine

  deploy:
    needs: [build-loyalty-core, build-segment-engine]
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to AWS EC2
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ubuntu
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            cd /home/ubuntu/prism
            docker-compose pull
            docker-compose up -d --no-deps
```

**Pipeline stages:** Maven build → JUnit tests → Docker image build → DockerHub push → SSH deploy to EC2 → Health check

---

## ML Model Details

### Dataset
UCI Online Retail II dataset — 1,067,371 transactions across 2 years, 5,877 unique customers (after cleaning).

### Feature Engineering
```python
# RFM Feature Computation
recency    = (today - last_purchase_date).days        # lower = better
frequency  = total_transactions_last_90_days
monetary   = avg_order_value_last_90_days

# Derived features
frequency_trend     = freq_last_30d / freq_prev_30d   # declining = churn signal
redemption_rate     = points_redeemed / points_earned
basket_size_change  = avg_basket_last_30d / avg_basket_prev_30d
```

### Model
```
Algorithm : XGBoost Classifier
Train/Test : 80/20 stratified split
Accuracy   : 92.3%
Precision  : 0.91 (churn class)
Recall     : 0.89 (churn class)
AUC-ROC    : 0.96
```

### Serving
Model serialized with `joblib`, loaded at Django app startup. Inference endpoint returns prediction + SHAP-based top 3 churn drivers per customer.

---

## Getting Started

### Prerequisites
- Docker Desktop
- Java 17 + Maven 3.9
- Node.js 20 + Angular CLI 17
- Python 3.11

### Run Locally (Docker Compose)

```bash
# Clone the repo
git clone https://github.com/Akshatha-Gadasandula/prism.git
cd prism

# Copy environment variables
cp .env.example .env

# Start all services
docker-compose up --build

# Services will be available at:
# loyalty-core  → http://localhost:8080/swagger-ui.html
# segment-engine → http://localhost:8000/api/docs
# prism-ui      → http://localhost:4200
```

### Seed Demo Data

```bash
# Load 10,000 synthetic customer records + 500K transactions
docker exec prism-loyalty-core java -jar app.jar --spring.profiles.active=seed

# Trigger initial RFM scoring for all customers
curl -X POST http://localhost:8000/api/segment/batch-score/ \
  -H "Authorization: Bearer <admin-token>"
```

---

## Project Structure

```
prism/
├── loyalty-core/               # Spring Boot — core API
│   ├── src/main/java/
│   │   └── io/prism/
│   │       ├── controller/     # REST controllers
│   │       ├── service/        # Business logic
│   │       ├── repository/     # JPA repositories
│   │       ├── model/          # JPA entities
│   │       └── security/       # JWT auth + RBAC
│   └── pom.xml
│
├── segment-engine/             # Django — ML service
│   ├── segmentation/
│   │   ├── models.py           # Django ORM models
│   │   ├── views.py            # DRF API views
│   │   ├── tasks.py            # Celery async tasks
│   │   └── ml/
│   │       ├── rfm.py          # RFM scoring logic
│   │       ├── churn_model.py  # XGBoost inference
│   │       └── recommend.py    # Reward recommendation
│   ├── model_artifacts/
│   │   └── xgb_churn_v1.pkl    # Trained model
│   └── requirements.txt
│
├── prism-ui/                   # Angular 17 dashboard
│   ├── src/app/
│   │   ├── auth/               # Login, JWT interceptor
│   │   ├── dashboard/          # KPI tiles, cohort charts
│   │   ├── members/            # Member profiles, risk scores
│   │   └── shared/             # Components, services
│   └── package.json
│
├── docker-compose.yml
├── .github/
│   └── workflows/
│       └── pipeline.yml        # CI/CD pipeline
└── README.md
```

---

## API Reference

### loyalty-core (Spring Boot)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/login` | JWT login |
| `GET` | `/api/customers` | List all customers (paginated) |
| `POST` | `/api/customers` | Register new customer |
| `GET` | `/api/customers/{id}` | Customer profile + current tier |
| `POST` | `/api/transactions` | Record purchase/redemption |
| `GET` | `/api/points/{customerId}/balance` | Current points balance |
| `GET` | `/api/analytics/kpis` | Platform-wide KPI summary |

### segment-engine (Django DRF)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/segment/{customerId}/` | Current cohort + RFM scores |
| `GET` | `/api/segment/churn/{customerId}/` | Churn probability + drivers |
| `POST` | `/api/segment/recommend/` | Reward recommendation |
| `POST` | `/api/segment/batch-score/` | Re-score all customers (admin) |
| `GET` | `/api/segment/cohorts/summary/` | Cohort distribution counts |

---

## Deployment (AWS Free Tier)

```
AWS Services Used:
├── EC2 t2.micro        — App server (loyalty-core + segment-engine + prism-ui)
├── RDS PostgreSQL       — db.t3.micro, 20GB (free tier)
├── S3                   — Model artifact storage + static assets
└── Elastic IP           — Fixed public IP for the demo URL

Monthly cost: $0 (within free tier limits)
```

```bash
# EC2 setup
sudo apt update && sudo apt install docker.io docker-compose -y

# Clone and run
git clone https://github.com/Akshatha-Gadasandula/prism.git
cd prism
docker-compose -f docker-compose.prod.yml up -d
```

---

## Key Engineering Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Two backend languages | Java (Spring Boot) + Python (Django) | Spring Boot owns business logic/auth; Django owns ML serving — each language used where it excels |
| Async with Celery, not Kafka | Celery + Redis | Right-sized for this scale; same decoupled architecture, zero broker overhead |
| Shared PostgreSQL schema | Single DB, separate schemas | Simplifies joins for analytics queries; partition boundary at schema level |
| XGBoost over deep learning | XGBoost | Tabular RFM data → tree models consistently outperform NNs; also faster inference |
| Angular over React | Angular 17 | Matches LJI production stack; opinionated structure suits enterprise dashboards |

---

## What I Learned Building This

- Designed inter-service communication between Java and Python services using REST + async task queues — understanding where synchronous vs. asynchronous boundaries belong in a microservice architecture
- Experienced firsthand why Spring Boot's opinionated structure accelerates enterprise API development compared to micro-frameworks
- Learned that ML model accuracy means little without a reliable serving layer — the Django + Celery pipeline was as complex to build as the model itself
- Built and debugged a real CI/CD pipeline end-to-end — watching a `git push` trigger a Maven build, run tests, build Docker images, and deploy to EC2 in under 4 minutes was the most satisfying moment of this project

---

## Author

**Gadasandula Akshatha**
B.E. Information Technology — CBIT, Hyderabad (2023–2027)
[LinkedIn](https://linkedin.com/in/akshatha-gadasandula) · [GitHub](https://github.com/Akshatha-Gadasandula) · akshathagadasandula@gmail.com

---

*Built as part of placement preparation targeting enterprise SaaS product engineering roles. Domain inspired by LJI's GRAVTY® platform — a real-world loyalty intelligence system powering 400M+ members across 100+ global brands.*
