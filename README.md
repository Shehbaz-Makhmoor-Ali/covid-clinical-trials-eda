# 🧬 COVID-19 Clinical Trials: End-to-End Pipeline & EDA

A complete Extract, Transform, and Load (ETL) pipeline and exploratory data analysis project examining global COVID-19 clinical trial metrics using Python, PostgreSQL, and Supabase.

---

## ▻ Tech Stack & Architecture
* **Language:** Python 3
* **Data Manipulation:** `pandas`
* **Database:** PostgreSQL (Cloud-hosted via Supabase)
* **ORM & Integration:** `SQLAlchemy`
* **Environment Security:** `python-dotenv`

---

## ▻ Pipeline Workflow

### 1. Ingestion & Transformation (`etl_pipeline.py`)
* Processes raw COVID-19 clinical trial records.
* Normalizes column schemas and handles missing values.
* Pushes structured data directly to a cloud-hosted relational database.

### 2. Analytical SQL Queries (`queries.sql`)
Executes complex analytical queries against the PostgreSQL database, covering:
* Scale and phase aggregations (`GROUP BY`, `AVG`)
* Conditional metrics and risk assessment (`CASE WHEN`, failure/withdrawal percentages)
* Window functions (`RANK() OVER (PARTITION BY)`) to rank top sponsors across trial phases.

---

## ▻ Complete SQL Analytics Query Suite

### 1. Scale & Phase Aggregation
```sql
SELECT 
    phase,
    COUNT(nct_id) AS total_trials,
    ROUND(AVG(enrollment), 0) AS avg_participants
FROM 
    clinical_trials
WHERE 
    phase IS NOT NULL AND status != 'Withdrawn'
GROUP BY 
    phase
ORDER BY 
    total_trials DESC;
