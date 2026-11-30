# Real-Time Banking Fraud Detection & AI Investigation Lakehouse

An end-to-end, event-driven **Medallion Lakehouse** and **Generative AI** platform built on **Microsoft Azure** and **Azure Databricks**. The system ingests live credit card swipe events, scores transaction risk in real time, routes high-risk anomalies to operational alerting workflows, aggregates customer risk profiles in Delta Lake, and generates automated **Suspicious Activity Reports (SARs)** using Llama 3.3 70B.

---

## System Architecture

```text
[Python Event Producer]
         │  (JSON Card Swipes)
         ▼
[Azure Event Hubs]  ──►  [Azure Functions: ProcessCardSwipes]
                                ├──► ADLS Gen2 /bronze (Raw Immutable Events)
                                ├──► ADLS Gen2 /silver (Validated & Risk-Scored)
                                └──► ADLS Gen2 /alerts/high-risk (Score >= 60)
                                           │
                    ┌──────────────────────┴──────────────────────┐
                    ▼                                             ▼
      [Azure Logic Apps Workflow]                   [Azure Databricks Workflow]
      (Operational Alert Dispatch)                  (Serverless Orchestrated DAG)
                    │                                   ├──► Task 1: Silver → Gold Delta Tables
                    ▼                                   │    • gold_customer_risk_profiles
       ADLS Gen2 /alerts/dispatched                     │    • gold_daily_fraud_kpis
                                                        └──► Task 2: AI Fraud Copilot (Llama 3.3 70B)
                                                             • gold_ai_fraud_reports (SARs)
                                                                       │
                                                                       ▼
                                                        [Databricks AI/BI SQL Dashboard]
```

---

## Key Engineering Highlights

1. **High-Throughput Streaming Ingestion (`Azure Event Hubs`):**
   - Decouples real-time card transaction producers (`stream_swipes.py`) from downstream consumers using partitioned event streaming (`credit-card-swipes`).
2. **Sub-Second Stream Processing & Multi-Sink Routing (`Azure Functions`):**
   - Serverless Node.js Event Hub trigger stamps UTC ingestion metadata into an immutable **Bronze** layer, enforces schema standardization + real-time risk scoring (cross-border + high-value anomaly detection) in **Silver**, and isolates flagged transactions (`risk_score >= 60`) into **Alerts**.
3. **Medallion Gold Lakehouse Aggregations (`Azure Databricks & Delta Lake`):**
   - PySpark pipeline running on **Databricks Serverless Compute** transforms Silver JSON streams into ACID-compliant **Delta Lake** tables (`default.gold_customer_risk_profiles` and `default.gold_daily_fraud_kpis`) to track customer spend baselines, average ticket sizes, and daily fraud exposure.
4. **Decoupled Operational Incident Dispatch (`Azure Logic Apps`):**
   - Event-driven workflow monitors high-risk alert partitions and dispatches audit records to `/alerts/dispatched/`, isolating operational notifications from core ingestion latency.
5. **Generative AI Fraud Investigation Copilot (`Databricks Foundation Model APIs`):**
   - Combines real-time flagged alert payloads with historical customer Gold spend profiles and invokes **`databricks-meta-llama-3-3-70b-instruct`** to produce structured 4-bullet **Suspicious Activity Reports (SARs)** stored in `default.gold_ai_fraud_reports`.
6. **Production Orchestration & BI (`Databricks Jobs & AI/BI Dashboards`):**
   - Multi-task DAG (`bank-gold-and-ai-pipeline`) enforces dependency execution (`silver_to_gold` → `ai_fraud_copilot`) feeding an executive SQL command center dashboard.

---

## Tech Stack
- **Streaming & Serverless:** Azure Event Hubs, Azure Functions (Node.js), Azure Logic Apps
- **Storage & Lakehouse:** Azure Data Lake Storage Gen2 (ADLS), Delta Lake, Unity Catalog
- **Compute & Orchestration:** Azure Databricks (Serverless Compute, PySpark, Databricks Workflows)
- **Generative AI & BI:** Databricks Foundation Model APIs (Llama 3.3 70B), Databricks AI/BI SQL Dashboards
- **Languages & SDKs:** Python (`azure-eventhub`, `azure-storage-blob`, PySpark), JavaScript (`@azure/storage-blob`), SQL

---

## Security & Production Best Practices
- **Medallion Data Isolation:** Raw Bronze records remain immutable for auditability while Silver and Gold enforce typed schemas.
- **Fault-Tolerant Alerting:** Operational dispatch runs asynchronously via Logic Apps so downstream notification delays never impact stream ingestion throughput.
- **Credential Management:** Access keys and connection strings are stored in Function App environment variables and rotated post-deployment (recommended migration to Azure Key Vault / Databricks Secrets for multi-team production).

